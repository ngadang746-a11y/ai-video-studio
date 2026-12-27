# AI VIDEO STUDIO — starter full-stack

Responsive starter for a multi-agent video editing workspace. UI works on phone and desktop.

## What works now
- Responsive editor shell, preview area, media library and multi-track timeline layout.
- Upload video, image and audio files; first uploaded video can be previewed in-browser.
- Add a text clip to the text track.
- 10-agent dashboard, Supervisor panel, per-agent detail/extension slots and distinct simulated cursor pointers.
- Prompt box demonstrates the Supervisor's assignment flow. The UI explicitly labels this as a simulation until AI provider adapters are connected.
- Express upload API and a real single-video trim/export endpoint using FFmpeg.

## What is scaffolded, not yet implemented
- Real AI generation/editing: requires choosing an AI provider, setting credentials on the server, and implementing provider-specific adapters for each agent.
- Full multi-track compositing, image overlays, audio mixing, transitions, captions burned into video, undo/redo history, project database and cloud storage.
- The current export endpoint trims one video source only. It does not yet composite the timeline's image/audio/text tracks.

## Requirements
- Node.js 18+
- FFmpeg installed and available on PATH (or set `FFMPEG_PATH` in `.env`) for video export.

## Run locally
```bash
npm install
cp .env.example .env
npm start
```
Open http://localhost:3000

## Connect real AI providers safely
1. Configure `AI_PROVIDER` and `AI_API_KEY` in the server `.env`; never expose keys in browser JavaScript.
2. Implement provider adapters behind `POST /api/agents/:id/task` in `server/index.js` (or a dedicated `server/providers/` directory).
3. Give each agent a typed input/output contract and tools with explicit permissions. AI 10 should orchestrate jobs rather than directly execute arbitrary shell commands.
4. Add durable job state, progress events (SSE/WebSocket), retries, usage limits, content moderation, and audit logs before public deployment.

## Production notes
This is a development starter, not a hardened public service. Add authentication, authorization, rate limiting, upload scanning, storage quotas, HTTPS, CSRF protections where applicable, background job workers, database-backed projects, and cleanup policies before exposing it to the internet. Upload limit is currently 500 MB per file.
