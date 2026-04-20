# TextStamp — SvelteKit Text-Over-Image App

A SvelteKit app to overlay text on images and download the result.

## Setup

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## Features
- Upload any image (drag & drop or click)
- Enter multiline text
- Customize: font, size, color, stroke, position, alignment, opacity, bold/italic, background
- Generate and download as PNG

## Build for production
```bash
npm run build
npm run preview
sudo npm i -g vercel && vercel
vercel --prod
```

https://text-overlay-app.vercel.app 