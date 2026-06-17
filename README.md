# 🌟 Affirmation Wallpaper (AI-Powered Desktop Backgrounds)

An AI-powered desktop wallpaper app that generates personalized affirmation images to boost your confidence and motivation. Think rotating Windows/macOS wallpapers, but powered by AI and tailored to your personal growth goals.

## ✨ Features

- **Personalized Onboarding**: Answer questions about areas you want to improve
- **AI-Generated Affirmations**: Uses OpenRouter to create meaningful, contextual affirmations
- **Beautiful Image Generation**: Uses OpenRouter image models (e.g. Gemini 2.5 Flash) to create stunning visuals with text overlay
- **Auto-Rotation / Wallpaper Mode**: Configurable schedule to generate fresh affirmations and set them as your desktop wallpaper
- **System Tray Integration**: Minimal, non-intrusive interface that stays out of your way
- **Cross-Platform**: Works on Windows, macOS, and Linux

## 🚀 Quick Start (Local Development)

### Prerequisites

- Node.js 18+ installed
- OpenRouter API key ([Get one here](https://openrouter.ai/))

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/affirmation-screensaver.git
cd affirmation-screensaver

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Add your API key to .env
# OPENROUTER_API_KEY=your_openrouter_key

# Run the Electron app
npm start

# Or run in dev mode with extra logging
npm run dev
```

### First Run

1. The app will launch in your system tray (look for the ✨ icon)
2. Click the tray icon and select "Setup Preferences" / "Settings"
3. Answer questions about your confidence goals and how you want affirmations to feel (tone, style, areas of life)
4. Set your generation schedule (e.g., daily at 6 AM) and whether wallpapers should auto-apply or just be generated
5. Click "Generate First Affirmation" to create your first image and set it as your wallpaper
6. Let it run in the background; new affirmations will be generated on your schedule

## 🎨 How It Works

1. **Onboarding**: You answer questions about areas you want to improve (career, relationships, health, etc.)
2. **Prompt Generation**: OpenRouter generates multiple affirmation prompts based on your goals and current focus
3. **Image Creation**: OpenRouter image models (e.g. `google/gemini-2.5-flash-image`) create beautiful images with affirmation text overlays in a wallpaper-friendly 16:9 aspect ratio
4. **Auto-Rotation & Scheduling**: New affirmations are generated on your schedule via a lightweight cron-based scheduler
5. **Display / Wallpaper**: The app uses the `wallpaper` Node package to set the latest generated image as your desktop background

You can also set a custom model via environment variables if you prefer a different OpenRouter-compatible image model.

## 🛠️ Configuration

### API Keys

Create a `.env` file in the root directory:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

### Generation Schedule

In the settings window, you can configure:
- **Frequency**: Daily, every 12 hours, every 6 hours, or custom cron
- **Time**: Specific time of day for generation
- **Batch Size**: How many affirmations to generate per session (1-5)

## 📁 Project Structure

```text
affirmation-screensaver/
├── src/
│   ├── main/
│   │   ├── main.js              # Electron main process
│   │   ├── tray.js              # System tray logic
│   │   ├── scheduler.js         # Cron job scheduler
│   │   ├── affirmationGenerator.js  # OpenRouter integration
│   │   └── imageGenerator.js    # Image generation integration via OpenRouter
│   └── renderer/
│       ├── onboarding.html      # First-run setup
│       ├── settings.html        # Settings window
│       ├── screensaver.html     # Fullscreen display
│       └── styles.css           # Shared styles
├── assets/                       # Icons and static files
├── generated-images/             # Cached affirmation images used as wallpapers
├── .env.example
├── package.json
└── README.md
```

## 🔧 Development

```bash
# Run in development mode with DevTools
npm run dev

# Build for your platform
npm run build

# Build for specific platforms
npm run build:win    # Windows
npm run build:mac    # macOS
npm run build:linux  # Linux
```

## 📝 API & Environment

### OpenRouter

Used for both:
- **Text Generation**: Generate contextual affirmation prompts based on user goals
- **Image Generation**: Generate beautiful images with affirmation text overlays using `google/gemini-2.5-flash-image` (or another configured image model) with a 16:9 aspect ratio (e.g. 1344×768 resolution)

Environment variables (via `.env`):

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
# Optional overrides
# OPENROUTER_BASE_URL=custom_openrouter_base_url
# OPENROUTER_MODEL_TEXT=custom_text_model
# OPENROUTER_MODEL_IMAGE=custom_image_model
```

The app uses `dotenv` to load these values in development.

## 🤝 Contributing

Contributions welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 🧪 Status

- Current state: early MVP / prototype
- Primary goal: validate the core loop of "collect preferences → generate affirmations → auto-rotate wallpaper"
- Not yet production-hardened (expect rough edges and missing polish)

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Credits

- Inspired by [before-dawn](https://github.com/muffinista/before-dawn)
- Powered by OpenRouter (Gemini 2.5 Flash Image model)

---

**Note**: This is an MVP. Future features could include:
- Voice affirmations
- Multi-language support
- Community sharing of affirmations
- Analytics on mood tracking
