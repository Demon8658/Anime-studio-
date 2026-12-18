# Demon Anime Studio v1

Standalone browser studio with a character bible, real cloud image generation, ComfyUI workflow integration, configurable image-to-video generation, a held-frame WebM animatic exporter, IndexedDB library and JSON backup/import.

## Run the API server

Requires Node.js 18+.

```bash
npm install
cp .env.example .env
# Edit .env and set REPLICATE_API_TOKEN
npm start
```

The API listens on port 8787. Serve `index.html` separately (for example `npx serve . -l 5500`) and in Connections set the API URL to `http://localhost:8787`. Do not expose the token in frontend code.

## GitHub Pages + phone

GitHub Pages can host `index.html`, but it cannot run the Node API. Run the API on a computer or hosted Node service reachable from the phone, then set its HTTPS URL in Connections. For local-network use, use the computer's LAN IP rather than `localhost` in Chrome on the phone. Both devices must be on the same Wi-Fi and the computer firewall must allow the API port.

## Actual image generation

The cloud route calls Replicate's official `black-forest-labs/flux-schnell` model. It is a real API request and requires a paid/credited Replicate account. FLUX Schnell is a general image model, not a specialist anime checkpoint. For stronger anime results, use ComfyUI with an anime checkpoint and export a workflow in API format. Upload that JSON under Connections. Insert `{{PROMPT}}`, `{{NEGATIVE_PROMPT}}`, and optionally `{{SEED}}` in the relevant text inputs. ComfyUI must be reachable from the Node server.

## Video generation

The Animate page sends a prediction to the configured Replicate `owner/name` model. Model schemas differ. Open the model's API page and edit the JSON input to match its current schema. The app replaces `{{PROMPT}}` and `{{IMAGE_URL}}`. The image must have a public URL; ComfyUI outputs are local data URLs and need to be uploaded somewhere first.

## Current limitations

- Character reference images are saved locally but are not automatically passed to FLUX Schnell. Prompt-based character continuity is not guaranteed. For stronger consistency, use a ComfyUI workflow with IP-Adapter/PuLID or a reference-image-capable model.
- Aspect ratio, seed and negative prompt are not passed to the default FLUX model endpoint; its current integration intentionally sends the prompt only. Adapt `server.js` to a model whose schema supports those controls.
- The shot list is not a full nonlinear editor. The animatic exporter repeats still images; it does not generate in-between motion.
- IndexedDB is browser storage, not cloud sync. Export backups regularly.
- Before public deployment, add authentication, strict CORS allowlists, rate limiting, user quotas and HTTPS.
