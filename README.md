# Expense Board (开销看板)

A simple and lightweight desktop expense tracker built with Electron.

![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Electron](https://img.shields.io/badge/Electron-latest-green)

---

## Features

- **Expense Dashboard** -- Visual overview of your spending habits
- **Daily & Monthly Budget** -- Set and track budget limits
- **Local Storage** -- All data saved locally in Markdown format (finance.md)
- **Multi-language** -- Supports 40+ languages out of the box
- **Auto Theme** -- Automatically switches between light and dark mode

---

## Installation

### Option 1: Pre-built Executable

1. Download the latest release from the `dist` folder or release page
2. Run `开销看板.exe`

### Option 2: Build from Source

```bash
# Clone the repository
git clone https://github.com/Ali-fi/expense-kanban.git
cd expense-kanban

# Install dependencies
npm install

# Start the app in development mode
npm run start

# Build for production
npm run build
```

---

## Configuration

User settings are stored in `expense-settings.json`:

```json
{
  "dailyBudget": 40,
  "monthlyBudget": 1500,
  "currency": "¥",
  "theme": "auto"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `dailyBudget` | number | Daily spending limit |
| `monthlyBudget` | number | Monthly spending limit |
| `currency` | string | Currency symbol to display |
| `theme` | string | "light", "dark", or "auto" |

---

## Project Structure

```
开销看板/
├── 开销看板.exe            # Windows executable
├── app.asar               # Packaged Electron app
├── expense-settings.json  # User settings (not synced to git)
├── finance.md             # Expense records (not synced to git)
├── .gitignore             # Excludes user data files
└── locales/               # i18n language packs
```

---

## Tech Stack

- **Framework:** Electron
- **Storage:** Markdown (finance.md)
- **Build Tool:** Electron Builder

---

## Note

User data files (`finance.md`, `expense-settings.json`) are **excluded from version control** via `.gitignore` to protect your privacy. They are generated automatically when the app runs.

---

## License

MIT License

---

## Supported Languages

Afrikaans, Amharic, Arabic, Bulgarian, Bengali, Catalan, Czech, Danish, German, Greek, English (UK/US), Spanish (Latin America/Spain), Estonian, Persian, Finnish, Filipino, French, Gujarati, Hebrew, Hindi, Croatian, Hungarian, Indonesian, Italian, Japanese, Kannada, Korean, Lithuanian, Latvian, Malayalam, Marathi, Norwegian, Dutch, Polish, Portuguese (Brazil/Portugal), Romanian, Russian, Slovak, Slovenian, Serbian, Swedish, Swahili, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, Vietnamese, Chinese (Simplified/Traditional)