# Change Log

All notable changes to **Molstar Lite** will be documented in this file.

---

## [1.4.2] - 2026-12-21

> Thumbnail correctness pass.

### 🐛 Bug Fixes

- **Thumbnails are no longer cropped, empty, or different on every open** — Mol\* animates automatic camera resets over 250ms, and while that animation is running an "instant" camera change only retargets it instead of applying. A thumbnail renders in far less than 250ms, so the screenshot was often taken mid-animation, still framed for the previous molecule: large structures came out cropped, small ones as a dot or a blank card. Thumbnail renderers now reset the camera instantly. Measured in a test harness on the bundled examples, **72 of 128 captures happened mid-transition before, 0 of 128 after**, and the same file now renders identically every time
- Thumbnail caches written by earlier releases are invalidated once — the cache key now carries a version, so possibly mis-framed thumbnails are re-rendered on the first open after updating. Old entries are evicted as the cache refills
- A thumbnail whose render timed out is no longer written to the disk cache — the render wait now reports whether a frame was really drawn. On a timeout or a lost WebGL context the image is still shown for the session but re-rendered next time, instead of a blank or half-built frame being served as a cache hit on every later open
- Fix a stale-thumbnail race when a file is rewritten while it is being rendered (common for MD and docking outputs) — the cache entry is now keyed by the mtime of the contents that were actually read, rather than a fresh `stat` at store time that could file the old image under the new mtime. Also one fewer `stat` per rendered thumbnail
- A thumbnail worker can no longer get stuck — an unexpected error while rendering one card left that worker busy forever, which also kept the pass from ever finishing and releasing the file contents it had loaded. The card is now marked **Failed** and the queue keeps draining
- The **Failed** label is removed once a card renders successfully — after a transient read failure it used to stay on top of the new image

### 🔧 Maintenance

- Smaller package — source maps and unbundled webview sources are no longer shipped (26 → 15 files, 1.45 → 1.38 MB)

---

## [1.4.1] - 2026-09-23

> Software-rendering support & maintenance.

### 🐛 Bug Fixes

- **Work on machines without a GPU** — Mol\* by default refuses a WebGL context that would be software-rendered, so on GPU-less compute servers and VMs (e.g. VS Code on a Windows server with Remote SSH) every viewer showed "WebGL does not seem to be available". The viewers now accept software rendering (SwiftShader): slower for large structures, but working. No change on machines with a GPU, integrated or discrete
- Thumbnail cache eviction is now least-recently-*used* — a cache hit refreshes the entry's timestamp, so frequently opened folders are no longer evicted before rarely opened ones just because they were rendered earlier. The cache is also pruned when an existing grid panel is reused, not only on panel creation

### 🔧 Maintenance

- Pin `@vscode/vsce` as a dev dependency (`^3.6`) so local packaging and CI publishing use the same locked version instead of floating to whatever `npx` resolves
- Move the release workflow to the Node 24 action runtime (`actions/checkout@v5`, `actions/setup-node@v5`, `softprops/action-gh-release@v3`) and build with Node 22

---

## [1.4.0] - 2026-08-28

> Thumbnail rendering speed pass.

### ⚡ Performance

- **Thumbnail disk cache** — Rendered thumbnails are now persisted to the extension's global storage and reused on later opens, keyed by source file (URI + mtime) and appearance settings. Reopening a folder no longer re-renders anything that hasn't changed, and switching a color theme / representation back to a previously rendered combination is a cache hit too. Measured **~1.5ms per thumbnail on a warm cache vs ~125ms before (80–100×)**, with the first thumbnail appearing in ~8ms instead of ~305ms. A cache hit skips reading the file contents entirely, so the parse and IPC cost disappear along with the render. The cache holds up to 1000 thumbnails, evicting the oldest first, and falls back to a normal render if a lookup takes longer than 3s
- **Event-driven render completion** — Thumbnail capture now waits for the canvas's real `didDraw` event instead of fixed `requestAnimationFrame` + delay guesses (50ms after the camera reset, 16ms after the render). For small molecules those fixed waits were longer than the actual render. Measured **~40ms per thumbnail vs ~117ms before (~3×)** on a cold cache, with no change to image quality, camera angle, or coloring

### ✨ Features

- New `molstarLite.benchmark.enabled` setting (off by default) — logs each thumbnail render pass (count / first / total) to a "Molstar Lite Benchmark" output channel, for measuring rendering changes against a fixed test set

---

## [1.3.0] - 2026-06-11

> Stability hardening pass.

### ✨ Features

- **Single reused grid panel** — Running an open command while a grid panel already exists now reveals it and appends the new files (deduplicated by URI) instead of creating another panel. Each panel holds up to 4 WebGL contexts (2 thumbnail workers + card viewer + full viewer) and Chromium caps contexts per page process, so multiple live panels could force-lose contexts and black out a viewer

### 🐛 Bug Fixes

- Add a 10s timeout to file-data requests — a lost extension-host reply no longer permanently stalls a thumbnail worker or leaves a card stuck on the loading animation; the card is marked **Failed** and can retry on the next render pass
- Invalidate the in-flight thumbnail queue when cards are deleted or restored — a render pass running during deletion could commit screenshots under the remapped indices (wrong image on the wrong card), and cards without a screenshot stayed on the loading animation forever
- Re-enable the appearance selects (Color / Repr. / Style) after deleting cards — exiting select mode via Delete left them permanently disabled until select mode was toggled again
- Sync webview-side deletions back to the extension host — re-adding a folder after deleting some of its molecules now restores the deleted ones instead of silently dropping them as duplicates
- Skip files larger than 50 MB with a warning instead of reading them whole into memory, which could freeze or OOM the extension host on MD trajectory outputs

### ⚡ Performance

- Thumbnail screenshots are now encoded as WebP (quality 0.8) instead of PNG — faster encoding and a fraction of the memory per cached thumbnail

---

## [1.2.4] - 2026-06-01

> Grid viewer experience & rendering speed pass.

### ⚡ Performance

- **Parallel thumbnail rendering** — Thumbnails now render across 2 offscreen viewers concurrently instead of a single serial queue, overlapping each molecule's idle waits (camera reset / render settle) with the next molecule's parsing. Measured ~1.9× faster on small-molecule grids, with no change to image quality. Tunable via the `THUMB_WORKER_COUNT` constant (2 is the sweet spot — the JS main thread is the bottleneck, so more workers give diminishing returns)

### 🐛 Bug Fixes

- Fix the interactive viewer flashing a blank white canvas when activating a card — the live canvas now stays hidden (showing the card's thumbnail) until the structure's first frame is rendered, then reveals in place
- Fix rapidly clicking between cards leaving the previous molecule rendered under the newly activated card — all loads on the shared viewer are now serialized so a previous in-flight load can't interleave with the next card's clear + load
- Fix an activated molecule inheriting the last drag angle instead of matching its thumbnail — the camera orientation is now reset to default on load (Mol\*'s camera reset only re-centers/zooms; it keeps the current rotation)
- Fix a card's thumbnail visibly jumping to a different angle when leaving it — stop overwriting the thumbnail with the (possibly rotated) live viewer frame on deactivation; thumbnails are owned solely by the thumbnail renderer

### 🎨 UI

- Remove the non-functional Fullscreen/Expand button from the in-panel full viewer — the browser Fullscreen API is blocked inside VS Code's sandboxed webview iframe, so the button did nothing

---

## [1.2.3] - 2026-04-20

### 🐛 Bug Fixes

- Fix clicking a card briefly showing the previously active molecule before the new structure loads — clear the viewer synchronously on activation instead of waiting for the new file data to arrive
- Surface file read failures: show a VS Code error notification with the filename and reason, mark the card as **Failed**, and close the viewer/full viewer instead of leaving them stuck on the loading animation

### 🔧 Code Quality

- Replace repeated `activeCardIndex !== index` stale-callback guards with per-call generation counters in both the active-card and full-viewer load pipelines, making out-of-order async callbacks easier to reason about

---

## [1.2.2] - 2026-03-31

### 🐛 Bug Fixes

- Fix clicking a card during thumbnail rendering showing the previous structure instead of the selected one — use closure-captured data instead of `file.data` which can be nulled by batch eviction
- Adjust `waitForRender` timeout from 2s to 3s to give large proteins enough time to render while still keeping the queue fast

---

## [1.2.1] - 2026-03-26

### 🎨 UI

- **Toolbar redesign** — Cleaner layout with primary Open button, transparent secondary buttons, pill-style S/M/L grid size toggle, SVG search and gear icons
- **Settings panel** — Color, Repr., Style, Sort, Format moved into a floating panel (gear icon), keeping the main toolbar minimal
- **Full viewer navigation** — Added prev/next buttons (and arrow key support) in full viewer to switch between files without returning to the grid
- **Theme compatibility** — Toolbar and buttons now render correctly in both light and dark VS Code themes
- **Card hover effect** — Subtle shadow and lift on hover for interactive feedback
- **Loading animation** — Pulse animation on card placeholders while thumbnails render
- **Empty state** — Added molecule icon to the empty state page
- **Custom scrollbar** — Thin VS Code-style scrollbar for the grid area
- **Tab title** — Renamed from "Molstar Viewer" to "Molstar Lite"

### ⚡ Performance

- **Render timeout 5s → 2s** — Complex structures no longer block the thumbnail queue for up to 5 seconds each; partial renders are captured instead of waiting
- **Batch data eviction** — File data is kept in memory during the entire render cycle and evicted only after all thumbnails complete, eliminating redundant disk reads when changing color/representation settings
- **Prefetch 3 → 6** — More files are prefetched during thumbnail rendering to hide IPC latency
- **Larger IntersectionObserver margin** — Cards within 400px of the viewport (up from 200px) begin rendering earlier for smoother scrolling

### 🐛 Bug Fixes

- Fix pLDDT coloring in grid view using wrong color scheme (`uncertainty` → `plddt-confidence`)
- Fix Shift+Click range selection clearing previously selected cards instead of appending
- Fix settings panel position not following toolbar on window resize
- Fix active card border radius mismatch with viewer overlay
- Fix full viewer prev/next navigation landing on filtered-out (hidden) files

### 🔧 Code Quality

- Extract duplicate snapshot-save logic into shared `saveCurrentSnapshot()` helper
- Extract `isFileVisible()` to deduplicate filter-matching logic in toolbar
- Add LRU eviction for full viewer snapshots (max 10) to cap memory usage
- Replace silent `catch` blocks with `console.warn` for easier debugging

---

## [1.2.0] - 2026-03-25

> Performance & scalability update — lazy loading, recursive folder support, and major speed improvements for large datasets.

### 📂 New Features

- **Recursive folder opening** — Right-click a folder → "Open Folder Recursively" to scan all subdirectories, with a confirmation dialog showing file/directory counts
- **Relative path labels** — Cards display relative paths (e.g. `subdir/protein.pdb`) in recursive mode to distinguish same-name files across subdirectories

### ⚡ Performance

- **Lazy file loading** — File contents are no longer read upfront; data is fetched on demand, making folder opening near-instant even for hundreds of files
- **Thumbnail prefetch** — While rendering one thumbnail, the next 3 files are prefetched in the background to hide I/O latency
- **Faster render cycle** — Reduced fixed delays in camera reset and render wait, saving ~70 seconds across 400 files
- **Batch DOM insertion** — Card creation uses `DocumentFragment` for a single DOM operation instead of one per card
- **Parallel directory scanning** — Sibling subdirectories are scanned concurrently
- **Debounced re-render** — Rapid toolbar changes coalesce into a single re-render
- **Render timeout** — 5-second timeout prevents a single malformed file from stalling the entire queue

### 🔬 Full Viewer

- **Complete Mol\* restored** — The full viewer now includes all Mol\* features: animation controls, measurements, unit cell, model export, volume streaming, and all previously disabled extensions

### 🐛 Bug Fixes

- Fix "No molecular files" empty state flashing briefly before files appear
- Fix promise chain bugs where null data would continue into structure loading
- Remove dead code and unused observer cleanup
- Deduplicate screenshot capture logic

---

## [1.1.1] - 2026-03-17

### Fixed
- Fix syntax highlighting not activating until viewer is opened — restore explicit `onLanguage` activation events

### Changed
- Update extension description

---

## [1.1.0] - 2026-03-17

> A major update that transforms Molstar Lite from a simple viewer into a full-featured molecular workbench.

### 🗂️ Grid View

Browse and manage multiple molecular structures in an interactive card grid.

- **Thumbnail previews** — Lazy-rendered 3D thumbnails, background queue for off-screen cards
- **Interactive overlay** — Click to activate a live 3D preview on any card
- **Toolbar controls** — Color scheme, representation mode, rendering style, and grid size
- **Search, sort & filter** — Real-time search by filename, sort by name/format, filter by file type with counts
- **Selection mode** — `Ctrl+Click` to toggle, `Shift+Click` for range select, batch delete with `Ctrl+Z` undo
- **Keyboard navigation** — Arrow keys, `Enter` to open, `Escape` to go back

### 🔬 Full Mol* Viewer

- **Complete Mol\* controls** — Double-click any card to open sequence panel, component management, and representation editor
- **State preservation** — Each card remembers its own viewer state independently

### 🌈 Syntax Highlighting

Built-in semantic coloring for all 15 supported file formats — no extra extension needed.

| Category | Details |
|----------|---------|
| Residues | Colored by biochemical property — hydrophobic, polar, positive, negative, special, water |
| Elements | CPK convention — C, N, O, S, H, P, metals |
| Structure | HELIX, SHEET, SSBOND, chain IDs, coordinates, occupancy, B-factors |
| Nucleotides | DNA (A/T/G/C) and RNA (A/U/G/C) with distinct colors |
| GROMACS | MDP keywords, topology sections, preprocessor directives, index groups, XVG directives |
| Config | Fully customizable via `Settings > Molstar Lite` |

### 🧬 New Formats

- **FASTA** (`.fasta` `.fa` `.fna` `.faa` `.ffn` `.fas`) — Auto-detection of protein vs. nucleotide sequences
- **MDP** (`.mdp`) — GROMACS parameter files with keyword and value highlighting
- **TOP / ITP** (`.top` `.itp`) — GROMACS topology with section headers, preprocessor directives, residue names
- **NDX** (`.ndx`) — GROMACS index files with group headers
- **XVG** (`.xvg`) — Grace/GROMACS data files with directives and comments

### 🚀 More

- **Open files or folders** — Right-click in Explorer, editor context menu, or Command Palette
- **Editor title bar icon** — One-click preview for molecular files
- **CI auto-publish** — Tag-based GitHub Actions workflow for marketplace releases

### 🔧 Under the Hood

- Completely rewritten webview architecture — modularized into `cards`, `toolbar`, `viewer`, `thumbnails`, `state`, `molstar-utils` modules
- Pluggable parser system for syntax highlighting — easy to add new formats
- Debounced highlighting updates (30ms scroll / 300ms edit) for smooth performance
- New extension icon

---

## [1.0.0] - 2026-03-11

🎉 Initial release — A lightweight Mol* 3D molecular structure viewer for VS Code.
