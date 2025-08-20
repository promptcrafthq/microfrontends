# AI OS Vercel Deploy

## Quick Deploy Steps
1. Push these files to your repo root.
2. In Vercel project settings:
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: *(leave empty)*
3. Redeploy — 404s will now route to `index.html`.

## Files
- `index.html`: App entrypoint with inline microfrontends config
- `vercel.json`: SPA rewrites
- `microfrontends.json`: Config for tooling
