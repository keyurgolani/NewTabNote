# NewTabNote

A Chrome extension that replaces the new tab page with a note editor. Write in blocks, type `/` for commands, and keep daily notes. Notes are stored in your browser, not on a server.

**Status:** released. **[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/new-tab-note/emildbpnneonfcanpfnafkphiflbddig)**

![NewTabNote on a new tab: folders and notes in the sidebar, a checklist open](assets/store/readme-hero.png)

## What it does

- **Editor:** headings, lists, tables, code, equations and images. Pasted Markdown becomes blocks.
- **Organization:** folders, tabs, daily notes and search that tolerates typos.
- **Optional AI:** summarize or expand notes with OpenAI, Anthropic, Gemini or a local Ollama model, using your own key.
- **Your data:** export to JSON or Markdown at any time.

**Privacy:** note text leaves your device only when you use an AI provider. Bookmark icons, web images, embedded videos and a one-time search model download also use the network. The [privacy policy](PRIVACY_POLICY.md) lists every request.

I designed and built this project, directing AI agents to deliver my design.

[See more screenshots](SHOWCASE.md)

## 🎨 Customization

<p align="center">
  <img src="docs/screenshots/04-editor-light.png" alt="Light theme" width="49%" />
  <img src="docs/screenshots/05-editor-dark.png" alt="Dark theme" width="49%" />
</p>

- **Themes**: Light, Dark, and System modes (plus a theme builder).
- **Typography**: Choose between System, Serif, or Monospace fonts.
- **Layout**: Adjustable editor width (Narrow to Full Width) and resizable sidebar.

---

## 📥 Installation

### From Chrome Web Store (Recommended)
**[Install NewTabNote on the Chrome Web Store](https://chromewebstore.google.com/detail/new-tab-note/emildbpnneonfcanpfnafkphiflbddig)**

### Manual Installation (Developer Mode)
1. Download the latest `new-tab-note-vX.X.X.zip` from [Releases](https://github.com/keyurgolani/NewTabNote/releases)
2. Extract the zip file to a permanent location
3. Open Chrome and navigate to `chrome://extensions/`
4. Enable **"Developer mode"** in the top right corner
5. Click **"Load unpacked"** and select the extracted folder
6. Open a new tab to start using NewTabNote

### From Source (Development)
1. Clone this repository
2. Install dependencies: `npm ci --ignore-scripts`
3. Build the extension: `npm run build`
4. Open Chrome and navigate to `chrome://extensions/`
5. Enable **"Developer mode"** in the top right corner
6. Click **"Load unpacked"** and select the `dist` folder
7. Open a new tab to start using NewTabNote

After a rebuild, click **Reload** on the extension in `chrome://extensions/`. Starting Chrome on changed files can leave a new service worker waiting until the next restart.

---

## 🛠 Development

### Scripts
The build runs only on the Node version in `.nvmrc` (24.18.0), with npm 11.16.0, which it bundles.

```bash
# Install the dependencies the lockfile pins, running none of their install scripts, as CI
# and the release do
npm ci --ignore-scripts

# Build for production. Vite bundles the five pages, their module workers, and the service
# worker (scripts/build/vite-config.js); terser minifies the JavaScript and lightningcss the
# CSS. Any problem (a bundler error or warning, a type, CSS, terser, or manifest error, a
# missing input, a file the package names but lacks, remote or inline code) fails it with a
# [code] per problem, and it leaves no dist/. dist-report/modules.json, which never ships,
# maps each source module to the files that hold it.
npm run build

# Build for development (JavaScript unminified, CSS still minified, the same checks)
npm run build:dev

# Create release package (.zip), the same bytes for the same build
npm run package

# The type gate: the kernel and the build code at zero diagnostics, the legacy files held to
# ci/baselines/typecheck.json
npm run typecheck:ratchet

# A build per failure rule (test/build-fixtures/), and two clean builds of HEAD that have to
# package the same zip
npm run verify:fixtures
npm run verify:reproducible

# Full release build (clean + build + package)
npm run release

# Extension tests in Playwright's Chromium. They test the build in dist/ (or NTN_DIST, with
# its dist-report/ beside it) and never build it, so run npm run build first. The browser
# runs in UTC, or in the zone NTN_E2E_TIME_ZONE names (an IANA name such as America/Los_Angeles).
node_modules/.bin/playwright install --no-shell chromium   # once
npm run test:extension

# Regenerate css/design-tokens.css and js/design/tokens.generated.js after editing
# design/quiet-atlas.tokens.json. npm test fails while they're stale.
npm run design-tokens

# npm test runs the design token scan, whose per-file counts only fall. Record a drop:
npm run design-token-scan -- --update

# Unit tests, the kernel's included; the kernel's tests alone; its strict type check
npm test
npm run test:kernel
npm run typecheck:kernel

# Kernel boundary rules against docs/architecture/kernel-ledger.json, and the build's own
# checks on the build in dist/: every path it names is in it and nothing is unnamed, each
# page preloads what its scripts import, and the service worker is one self-contained module
# (run npm run build first)
npm run check:boundaries
npm run check:dist
```

---

## 🔒 Privacy
- All notes are stored locally in your browser's IndexedDB.
- Your notes stay on your device. AI features, bookmark icons, web images, YouTube and Vimeo videos, and the semantic search model's one-time download from Hugging Face and jsDelivr use the network. Bookmark icons come from Google's favicon service, which sees the bookmarked site's domain. The [Privacy Policy](PRIVACY_POLICY.md) lists every request.
- AI requests go directly to your configured provider with your API key.
- API keys are stored locally and never transmitted elsewhere.

For complete details, see our [Privacy Policy](PRIVACY_POLICY.md).

---

## 📜 License
MIT
