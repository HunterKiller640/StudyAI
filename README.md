# StudyAI

StudyAI is a React + Vite AI study assistant for students, teachers, school work, revision, exam preparation, document analysis, and PDF-ready notes.

This publishing build has been hardened so the AI key stays on the server, authenticated users call protected API routes, plan limits are checked server-side, Supabase plan fields cannot be self-upgraded from the browser, and deployment can work on one Vercel project.

## Main features

- Supabase email/password signup and login
- Smart subject, exam, language, and task detection
- CBSE 10, CBSE 12, JEE, NEET, CUET, UPSC, PDF/book, and Teacher presets
- Learn, Find Pages, PDF Maker, Solve, Revise, Test Me, Write, and Check modes
- Connected follow-up chat history
- Markdown and maths rendering
- Image, PDF, and TXT analysis up to 3 MB in the web deployment
- Local history plus Supabase cloud chat saving
- PDF-ready print/export workflow
- Server-side daily plan limits
- Vercel serverless API endpoints for AI requests
- Standalone Node backend for local development and optional extended integrations
- Razorpay/Stripe scaffolding kept server-side and disabled until real checkout details are configured

## Security changes in this publishing build

Production AI requests no longer fall back to a browser Gemini key. The frontend sends the signed-in Supabase access token to the StudyAI API. The API verifies the user, reads the account plan from Supabase, checks daily usage, calls Gemini with the server-only key, and records the successful request.

The Supabase schema intentionally does **not** allow browser clients to update `profiles.plan` or `profiles.role`. Those values must only be changed by trusted server/payment code using the Supabase service-role key.

Do not publish the `.env` or `.env.server` files from an older ZIP. If a private API key or service-role key has previously been shared outside your own machine/account, rotate it before deployment.

## Recommended publishing method: Vercel

### 1. Create/configure Supabase

Create a Supabase project, then open **SQL Editor** and run:

```text
docs/SUPABASE_SCHEMA.sql
```

In Supabase Authentication, configure the site URL and redirect URLs for your final Vercel domain.

### 2. Add Vercel environment variables

In **Vercel -> Project -> Settings -> Environment Variables**, add these frontend values:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_or_anon_key
```

Add these server-only values:

```env
STUDYAI_API_KEY=your_google_generative_ai_api_key
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
STUDYAI_DEFAULT_MODEL=gemini-2.5-flash-lite
```

For a one-project Vercel deployment, **do not set** `VITE_STUDYAI_BACKEND_URL`. StudyAI will automatically call the same-domain endpoints such as `/api/chat`.

### 3. Deploy

Push the clean project to GitHub and import it into Vercel, or upload/import the project using your normal Vercel workflow.

Vercel should detect Vite automatically. The included `vercel.json` declares Vite and allows the API functions additional execution time.

### 4. Verify after deployment

Open:

```text
https://YOUR-DOMAIN.vercel.app/api/health
```

A configured deployment should report that both AI and authentication are configured.

Then:

1. Create a StudyAI account.
2. Sign in.
3. Ask a simple study question.
4. Upload a small PDF/image/TXT file and test analysis.
5. Refresh and verify authentication remains active.
6. Check Supabase `chats`, `messages`, and `ai_usage` tables.

## Local development

Install clean dependencies rather than reusing a copied `node_modules` directory:

```bash
npm ci
```

Copy the examples:

```bash
cp .env.example .env
cp .env.server.example .env.server
```

For local development set:

```env
VITE_STUDYAI_BACKEND_URL=http://localhost:8787
```

Start the backend:

```bash
npm run server
```

Start Vite in another terminal:

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

## Available API routes

Vercel publishing build:

```text
GET  /api/health
POST /api/chat
POST /api/file-analyze
```

`/api/chat` and `/api/file-analyze` require a valid signed-in Supabase bearer token. They are not intended as public anonymous AI endpoints.

The standalone backend also contains optional payment/admin scaffolding documented in `docs/SAAS_SETUP.md`.

## Usage limits

Current plan limits are:

- Free: 50 successful AI requests/day
- StudyAI Plus: 200/day
- StudyAI Pro: unlimited fair-use
- Teacher: unlimited fair-use

The web UI still displays the current count locally for responsiveness, but the authoritative limit is enforced by the backend from Supabase usage records.

## File upload note

The publishable web API limits direct inline analysis to files under 3 MB. This avoids oversized serverless request bodies. Large-book support should later be upgraded to a dedicated upload/storage pipeline rather than sending an entire large PDF as base64 in one request.

## Production checklist

Before announcing the site publicly:

- Run the latest `docs/SUPABASE_SCHEMA.sql`.
- Rotate any private key that was ever included in a shared ZIP.
- Add all Vercel environment variables.
- Confirm `/api/health` is configured.
- Test signup/login and email confirmation behavior.
- Test Free-plan limit enforcement.
- Keep payment buttons in coming-soon mode until real checkout + webhook activation is tested.
- Add your own support/contact email, privacy policy, terms, and final domain before commercial launch.
- Review Gemini/Supabase usage and billing limits so unexpected traffic cannot create uncontrolled cost.

## Project structure

```text
api/                  Vercel serverless AI endpoints
server/               standalone backend + shared production AI service
src/                  React frontend
public/               favicon/icons
docs/                  Supabase schema and product/deployment notes
vercel.json            Vercel configuration
.env.example           safe frontend example
.env.server.example    safe server example
```

## Important: files excluded from the publishable ZIP

The clean package intentionally excludes:

- `.env`
- `.env.server`
- `.git`
- `node_modules`
- `dist`
- logs and editor/cache files

Run `npm ci` after extracting the package or let Vercel install dependencies automatically.

## License

MIT
