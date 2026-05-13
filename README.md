# Animated-Gaming-Webiste-Landing-Page

A small, modern single-page marketing website built with React, Vite and Tailwind CSS. This repository contains a responsive, accessible layout with reusable components (Hero, Features, About, Story, Contact, VideoPreview and more) and is intended as a starter / demo project for portfolios or landing pages.

## Tech stack

- React (JSX)
- Vite (dev server & build)
- Tailwind CSS
- PostCSS
- Plain JavaScript + modern toolchain

## Features

- Fast Vite-based dev server
- Responsive layout using Tailwind CSS
- Reusable React components
- Static assets in `public/` (images, fonts, audio, videos)

## Prerequisites

- Node.js 16+ (Node 18+ recommended)
- npm, yarn or pnpm

## Install

Open a terminal in the project root and install dependencies:

```powershell
npm install
# or
# yarn
# pnpm install
```

## Development

Start the Vite dev server (hot reload):

```powershell
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173) in your browser.

## Build & Preview

Create a production build:

```powershell
npm run build
```

Preview the production build locally:

```powershell
npm run preview
```

## Project structure

Top-level files and folders you'll commonly use:

- `index.html` - App entry HTML used by Vite
- `src/` - Application source
	- `main.jsx` - App bootstrapping
	- `App.jsx` - Root app component
	- `index.css` - Tailwind + global styles
	- `components/` - Reusable UI components
		- `Navbar.jsx` - Site navigation
		- `Hero.jsx` - Hero / above-the-fold section
		- `Features.jsx` - Feature list section
		- `About.jsx` - About/summary section
		- `Story.jsx` - Company / product story
		- `VideoPreview.jsx` - Video preview player
		- `Contact.jsx` - Contact / form area
		- `Footer.jsx` - Footer content
		- `Button.jsx`, `AnimatedTitle.jsx` - small utility components
- `public/` - Static assets served as-is (images, fonts, videos, audio)
- `package.json` - Scripts and dependencies
- `tailwind.config.js`, `postcss.config.js` - Tailwind/PostCSS config

Explore the `src/components` directory to see how sections are composed from smaller components.

## Scripts (common)

These scripts are typically available via `package.json` (standard Vite app):

- `npm run dev` - Start dev server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

Check `package.json` for exact scripts in this repository.
 

## Contributing

Contributions are welcome. For small changes:

1. Fork the repo
2. Create a feature branch
3. Make changes and commit
4. Open a pull request

If you make significant structural changes, open an issue first to discuss the design.

## Troubleshooting

- If Tailwind classes don't appear to apply, ensure the dev server is running and that `index.css` imports the Tailwind directives.
- If assets are missing, confirm they are located under `public/` and referenced with an absolute path starting with `/` or imported from `src` when using bundler imports.

## Credits

Built by the Initcore Developer Group . This repo is a small demo/starter layout and components collection.

