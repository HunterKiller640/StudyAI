# StudyAI Publish-Ready Notes

## What was fixed

- Removed browser-side Gemini API-key fallback.
- Added authenticated Vercel API routes for chat and file analysis.
- Added server-side Free/Plus/Pro/Teacher usage enforcement.
- Added Supabase bearer-token verification for AI requests.
- Prevented users from changing their own `profiles.plan` or `profiles.role` through RLS.
- Moved AI usage tracking to trusted backend/serverless code.
- Limited web file uploads to 3 MB to stay within serverless request limits.
- Added graceful Supabase configuration screen instead of a blank crash.
- Removed fake local Pro activation when payment is not configured.
- Removed hard-coded sales email.
- Updated the model-list utility to use the server-only key.
- Added Vercel configuration and same-origin `/api` support.
- Rewrote deployment instructions and environment examples.
- Removed unused Vite/React starter assets.

## Before you publish

1. Rotate any private API/service-role keys that were present in an older shared ZIP.
2. Run `docs/SUPABASE_SCHEMA.sql` in the Supabase SQL Editor.
3. Add the required Vercel environment variables listed in `README.md`.
4. Do not upload `.env` or `.env.server`.
5. Deploy and open `/api/health` on your final domain.
6. Test signup, login, a normal AI question, and one small PDF/image/TXT upload.
7. Keep paid upgrades disabled until your real checkout/webhook flow is tested.

## Validation completed

- `npm run lint` passes.
- Node syntax checks pass for the standalone backend and all Vercel API routes.
- Secret-pattern scan of publishable source files found no embedded live-looking credentials.

A full Vite production build could not be executed inside the editing container because the uploaded project carried Windows-specific optional native Node modules. The publishable ZIP intentionally excludes `node_modules`; Vercel or a clean `npm ci` will install the correct platform-specific dependencies.
