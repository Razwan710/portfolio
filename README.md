# Razwan Zahid — Modern React Portfolio

A responsive portfolio built with React, Vite, Framer Motion and Lucide icons.

## Run locally
1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL printed by Vite.

## Personalize before publishing
Open `src/data.js` and update:
- `email` with your real email address.
- `linkedin`, `github`, and `whatsapp` with your actual profile URLs.
- `resume` if your CV uses a different filename.

To enable the resume button, place your CV at `public/resume.pdf`.
The contact form opens the visitor's email application (mailto); it does not send messages through a server. For direct website submissions, connect a form service or backend.

## Deploy to Netlify
Run `npm run build`. Set the Netlify build command to `npm run build` and publish directory to `dist`.
