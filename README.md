# Meiyarasu.S — Developer Portfolio

A responsive personal portfolio built with React, Vite, CSS, Framer Motion, and Lucide React.

## Requirements

- Node.js 18 or newer
- npm

## Run locally

```bash
npm install
npm run dev
```

Vite prints the local development URL after startup.

## Build and preview

```bash
npm run build
npm run preview
```

The production-ready static site is generated in `dist/`.

## Personalize before publishing

1. In `src/App.jsx`, set the `profile` values for your email, GitHub profile, LinkedIn profile, and resume URL. Leave a value empty until you have a real destination.
2. Update the editable project `github` and `demo` values in the `projects` array when links are available.
3. Replace the education placeholders with your college, graduation year, and CGPA.
4. Replace the stats and milestone prompts with your real numbers and achievements.

The contact form validates fields in the browser. When an email address is configured it opens the visitor’s email app with the message prepared; it does not send messages through a backend. No backend or email service is configured by default.

## Deploy to Vercel

Import the repository into Vercel and use the Vite defaults:

- Build command: `npm run build`
- Output directory: `dist`

Alternatively, deploy with the Vercel CLI using `vercel` and follow its prompts.

## Deploy to GitHub Pages

Run `npm run build`, then publish the contents of `dist/` using your preferred GitHub Pages deployment workflow. Configure the Vite `base` option in `vite.config.js` if publishing under a repository subpath.
