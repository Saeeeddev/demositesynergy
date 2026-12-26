# Site Synergy

This repository contains the two React + Vite apps for Site Synergy:

| Folder | App | Description |
| --- | --- | --- |
| `public-website/` | Public website | Marketing site for Site Synergy, with English and Persian (`fa`) locales. |
| `dashboard/` | Dashboard | Browser-only demo dashboard for managing sites, projects, and financial data. |

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer (includes `npm`)

## Getting started

Each app is installed and run independently.

### Public website

```bash
cd public-website
npm install
npm run dev
```

Open the Vite URL printed in the terminal.

### Dashboard

```bash
cd dashboard
npm install
npm run dev
```

The app opens at `/login`. Only the demo login is available:

- Phone: `09123456789`
- Password: `demo1234`

The dashboard is a browser-only demo. Its data comes from the checked-in `db.json`, and profile edits and locally created records are stored in the browser's local storage. Map tiles and location search require an internet connection.

## Production builds

```bash
cd public-website && npm run build
cd dashboard && npm run build
```

See `dashboard/README.md` for more details about the dashboard demo.
