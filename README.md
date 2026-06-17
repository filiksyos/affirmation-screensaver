# 🌟 Affirmation Wallpaper (Electron)

An AI‑powered desktop wallpaper / screensaver app that periodically generates personalized affirmation images to boost your confidence and motivation. It runs in your system tray and automatically refreshes your desktop background based on your goals.

## ✨ Key Features

- **Personalized onboarding** – answer a few questions about areas you want to improve (career, relationships, health, etc.).
- **AI‑generated affirmations** – uses OpenRouter LLMs to create contextual, meaningful affirmations.
- **Beautiful image generation** – uses Gemini 2.5 Flash Image (via OpenRouter) to create 16:9 wallpapers with the affirmation text overlaid.
- **Auto‑rotation** – configurable schedule (cron‑style or presets) to generate fresh affirmations on a cadence you choose.
- **System tray integration** – minimal, non‑intrusive UI that lives in your tray.
- **Cross‑platform** – built with Electron; targets Windows, macOS, and Linux.

> NOTE: This repo is an MVP/prototype. Expect some rough edges and manual setup.

---

## 🚀 Getting Started

### Prerequisites

- **Node.js 18+**
- **pnpm** or **npm** installed globally
- **OpenRouter API key** – you can create one from your OpenRouter dashboard.

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/affirmation-wallpaper.git
cd affirmation-wallpaper

# Install dependencies (choose one)
pnpm install
# or
npm install

# Copy env template (if present)
cp .env.example .env  # optional but recommended

# Add your API key to .env
# OPENROUTER_API_KEY=your_openrouter_key
```

### Running in Development

```bash
# Start the Electron app in dev mode
pnpm dev
# or
npm run dev
```

The app should launch and minimize to your system tray.

### Production Build

Electron Builder is configured in `package.json`.

```bash
# Cross‑platform build
pnpm build
# or
npm run build

# Platform‑specific builds
npm run build:win    # Windows (NSIS installer)
npm run build:mac    # macOS (DMG)
npm run build:linux  # Linux (AppImage)
```

Artifacts will be output according to your local Electron Builder configuration (see the `build` section in `package.json`).

---

## 🧩 How It Works

High‑level flow:

1. **Onboarding / settings** – user fills in goals and preferences in the renderer UI.
2. **Affirmation generation** – the main process calls OpenRouter to generate affirmation text based on stored preferences.
3. **Image generation** – the app calls the Gemini 2.5 Flash Image model (via OpenRouter) to create a wallpaper image containing the text.
4. **Scheduling** – a cron‑like scheduler (using `node-cron`) triggers regeneration at configured intervals.
5. **Wallpaper application** – the generated image is written to disk and applied as the desktop wallpaper using the `wallpaper` package.

> The exact prompts, models, and directories may evolve as this MVP matures.

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root (or set env vars in your shell):

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

Depending on how you extend this project, you may also add:

- `OPENROUTER_BASE_URL` – override the default OpenRouter endpoint.
- `OPENROUTER_MODEL` – choose a specific text model.

(These are not strictly required out of the box, but are sensible extensions.)

### Scheduling

Scheduling is handled in the main process using `node-cron`.

Typical configuration options (exposed via settings UI or config file):

- **Frequency** – daily, every X hours, or a custom cron expression.
- **Time of day** – hour/minute for daily runs.
- **Batch size** – how many new wallpapers to generate per run.

---

## 📁 Project Structure

```text
src/
  main/
    main.js               # Electron main process entry
    tray.js               # System tray integration
    scheduler.js          # Cron scheduling logic
    affirmationGenerator.js  # OpenRouter text integration
    imageGenerator.js     # Image generation + wallpaper handling
  renderer/
    onboarding.html       # First‑run onboarding flow
    settings.html         # Preferences / scheduling UI
    screensaver.html      # Fullscreen affirmation display (optional)
    styles.css            # Shared renderer styles
assets/                   # Icons and static assets
README.md
package.json
```

(Some of these files may be stubs or placeholders depending on your current branch.)

---

## 🛠 Development Notes

- This project uses **Electron 28** and **electron‑builder**.
- Persistent user settings are stored using `electron-store`.
- Wallpapers are applied with the `wallpaper` npm package.
- HTTP calls to OpenRouter are handled via `axios`.

When contributing or extending:

- Keep the main process side‑effectful (file I/O, scheduling, wallpaper changes).
- Keep the renderer focused on UI, sending messages to the main process rather than doing I/O directly.

---

## 🤝 Contributing

Contributions are welcome! Helpful ways to contribute:

- File issues for bugs or platform‑specific quirks.
- Improve prompts and model configuration for better affirmations.
- Enhance onboarding and settings UX.
- Add tests or CI for builds.

Please keep PRs focused and small where possible.

---

## 📄 License

MIT – see `LICENSE` for full text.

---

## 🙏 Credits & Inspiration

- Inspired by classic screensavers and wellness apps.
- Uses **OpenRouter** for text and image generation (e.g., Gemini 2.5 Flash Image).
- Built with **Electron**, **node‑cron**, **electron‑store**, and **wallpaper**.

