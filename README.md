# Weather App

A modern weather dashboard built with React, Vite, TanStack Query, Tailwind CSS, and Recharts. This repository is a beginner-friendly example of a weather application that fetches weather data from an API, displays current conditions, hourly forecasts, and saves favorite cities.

> Project URL: [live demo link here]([https://example.com](https://sky-cast-dev.vercel.app/))

## What this project includes

- React + TypeScript application with Vite
- Data fetching and caching using `@tanstack/react-query`
- Weather charts powered by `recharts`
- Dark/light theme support using `next-themes`
- Favorite cities and search history
- Responsive UI components and skeleton loading states

## Getting started

### Prerequisites

- Node.js 18+ installed
- npm or yarn available

### Install dependencies

```bash
npm install
```

### Add environment variables

Create a `.env` file in the project root and add your OpenWeather API key:

```env
VITE_OPENWEATHER_API_KEY=your_openweather_api_key_here
```

### Run the app locally

```bash
npm run dev
```

Then open the local address shown in the terminal.

## Available scripts

- `npm run dev` — starts the local development server
- `npm run build` — builds the optimized production bundle
- `npm run preview` — previews the production build locally
- `npm run lint` — runs ESLint on the project

## Project structure

- `src/main.tsx` — app entry point
- `src/App.tsx` — main application layout
- `src/components/` — UI and feature components
- `src/hooks/` — custom React hooks
- `src/api/` — API request logic and data types
- `src/context/` — theme and app context providers
- `src/pages/` — page-level components and routes
- `src/lib/utils.ts` — shared utility functions

## Notes for a new contributor

If you are new to this repository, start by exploring `src/components/city-search.tsx` and `src/hooks/use-weather.ts` to understand how the app loads and displays weather data. The app uses React Router for navigation and TanStack Query to manage API requests.

## Add your own URL

Replace the placeholder link above with the actual application or documentation URL when you have it.
