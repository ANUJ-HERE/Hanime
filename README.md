# StreamView (Android 5.1.1 + Render Ready)

A lightweight, hardware-accelerated media streaming frontend and Node.js backend designed for smooth 60fps performance on Android 5.1.1 and one-click deployment on Render.

## Key Optimizations
- **Android 5.1.1 Native Support**: Pure ES5 JavaScript (`XMLHttpRequest`, no Babel/polyfills needed) and prefixed CSS Flexbox/Transforms.
- **Zero-Lag iOS UI**: Avoids heavy `backdrop-filter` blur; uses `translate3d` GPU compositing and lightweight DOM nodes.
- **Render Ready**: Includes `render.yaml` and `compression` middleware.

## Deploy to Render
1. Push this folder to a GitHub repository.
2. In Render, click **New > Blueprint** (or **New > Web Service**) and connect your repo.
3. Optional: Set `API_BASE_URL` in Render Environment Variables to point to your own JSON catalog API (returning `{ "items": [ { "id", "title", "category", "duration", "quality", "views", "thumbnail", "streamUrl" } ] }`).
