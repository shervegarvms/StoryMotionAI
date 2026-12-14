# StoryMotion AI

HTML/JavaScript AI video generation and browser editor using OpenRouter's video API.

## Deploy to Netlify
1. Extract this ZIP and upload the folder to a GitHub repository.
2. Import the repository into Netlify (or use Netlify Drop for a quick preview; serverless functions require a Netlify deployment).
3. In Netlify: Site configuration → Environment variables, add `OPENROUTER_API_KEY` with your OpenRouter key. Do not put the key in `index.html`.
4. Redeploy the site. Open the deployed URL and refresh the model list.

Optional environment variable: `OPENROUTER_API_ORIGIN` = `https://openrouter.ai` (default), `https://us.openrouter.ai`, or `https://eu.openrouter.ai`.

## Features
- Discovers current OpenRouter video models and model capabilities.
- Text-to-video jobs with status polling.
- Optional image first-frame input where supported by the selected model.
- Preview and download generated MP4 clips.
- Timeline ordering, add/remove, local clip import, and FFmpeg.wasm browser export.
- Optional music file input in the editor (mixing behavior depends on clip audio streams and codec compatibility).
- YouTube, vertical Shorts/Reels, and square aspect-ratio controls.

## Important limitations
- Video generation is paid and billed by the selected model/provider. Check the OpenRouter model catalog and pricing before submitting jobs.
- A selected model may not support every duration, resolution, aspect ratio, audio option, or image input. The app validates advertised capabilities where available; the API remains authoritative.
- Browser FFmpeg export can be memory-intensive. Multi-clip concatenation works best when clips have compatible codecs, dimensions, frame rates, and audio streams. For reliable production editing, add a dedicated media-processing backend.
- The current app provides clip-based assembly, not a professional multitrack nonlinear editor, AI music licensing, speech transcription, or automatic cartoon conversion. Those require additional services/features.
- Keep the OpenRouter key in Netlify environment variables. Do not deploy a public static-only copy with the key embedded in client JavaScript.
