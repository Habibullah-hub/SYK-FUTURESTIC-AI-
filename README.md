# SYK Studio — AI Cinematic Film Lab

A mobile-first cinematic scene planning workspace.

## Current status
- Responsive dark cinematic UI
- Scene prompt director with camera, aspect ratio, duration and quality targets
- Realism-focused prompt composer
- Local shot-list saving using browser localStorage
- No fake video generation: a real inference provider is not connected yet

## Important: free and unlimited video generation
High-quality video generation requires substantial GPU compute. No honest implementation can promise unlimited, long-duration, 4K AI video forever at zero cost without a funded compute source. This project will prioritize open-source/self-hostable engines and legitimate free tiers, with limits and costs clearly disclosed.

## Run
Open `index.html` in a modern browser. Drafts are stored locally in that browser.

## Next engineering stages
1. Add installable PWA manifest and offline shell.
2. Add secure backend adapter for a selected video inference provider.
3. Add image-to-video, text-to-video, reference images and character consistency.
4. Add job queue, progress, retry, download and project export.
5. Add authentication and owner-only studio access before exposing any generation controls.

Never put provider API keys in browser JavaScript.