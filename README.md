# Frame — Creative Video Studio

A polished, responsive React application for planning animated videos, refining prompts, creating scene-by-scene storyboards, and exporting animated visual concepts.

## Run locally

```sh
npm install
npm run dev
```

Vite serves the app on port 5173 by default. To use port 3000:

```sh
npm run dev -- --port 3000
```

## Included

- Responsive studio with a lavender-and-ivory visual system
- Prompt editor with enhancement, reference attachment metadata, and local creative assistance
- Six visual-style preferences, durations from 5 seconds to 5 minutes, and four aspect-ratio preferences
- Automatic scene planning and editable scene titles
- Cinematic artwork preview, playback controls, and fullscreen modal
- Three original AI-generated concept artworks and reusable prompt templates
- Project library with browser-local persistence, search, and deletion
- Downloadable silent WebM motion concepts using Canvas and MediaRecorder
- JSON storyboard/production-brief export
- Brand-name storage and clearly labeled planning preferences

## Important demo boundaries

This project does **not** connect to an LLM, video-generation provider, payments, authentication, or cloud storage. Prompt enhancement and chat use local rules. Arbitrary prompts do not generate new artwork; previews use three curated, AI-generated images with camera movement. The interface clearly identifies this as demo mode.

Long-form durations create longer production plans; WebM exports are limited to 60 seconds in this demo. Export is real-time and silent, so keep the page open while it renders. Audio, voice, style, and quality settings are planning preferences, not a promise of synthesized audio or freshly generated footage. Visual reference attachments retain their filename only and are not uploaded.

For production, integrate an authenticated server-side LLM and video-model adapter, generation jobs and progress polling, scene continuity, clip stitching, audio and narration synthesis, durable object storage, user accounts, moderation, rate limiting, and provider billing. Keep all provider keys on the server, never in frontend code.

## Stack

React, Vite, Lucide icons, CSS, browser Canvas/MediaRecorder, and localStorage. Fonts use Google Fonts with local system fallbacks. The app is served by a live Vite server rather than as a standalone HTML viewer document.
