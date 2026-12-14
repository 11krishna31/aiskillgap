# RAVEN — Vercel + Supabase migration

This package rebuilds the Streamlit presentation layer as a Next.js application while retaining the original Python extraction, taxonomy, matching, weighted scoring and recommendation engine. The original source is retained under `backend/raven/` for traceability.

## What is included

- Next.js/React frontend with RAVEN's dark indigo visual language, Newsreader/DM Sans typography, left navigation, KPI cards, tables, status chips and responsive layouts.
- FastAPI serverless backend at `api/index.py`.
- PostgreSQL repository adapter using Supabase PostgreSQL; it preserves the original PBKDF2-SHA256 password hashing and 5-failed-attempt lockout logic.
- Original skill taxonomy, resources and prepared job dataset.
- Resume extraction for PDF, DOCX and TXT (10 MB cap).
- Profile editing, job search, custom job descriptions, analysis snapshots, recommendations, progress logging, account export and account deletion.
- `backend/raven/streamlit_app_reference.py` is the original Streamlit UI retained as a reference; it is not used by Vercel.

## Important scope note

This is a first deployable migration baseline, not a verified byte-for-byte UI clone. The major workflows and visual system have been ported, but some Streamlit-only interactions and report formatting are not yet identical. The original implementation includes additional features (for example, the full guided requirement-review step, PDF report export, snapshot comparison and administrator taxonomy/resource editing) that need a further parity pass before calling the migration feature-complete. Do not decommission the original Streamlit deployment until the parity checklist below passes.

## 1. Supabase setup

1. Create a Supabase project.
2. Open **Project Settings → Database → Connection string → URI**.
3. Copy the connection string and replace the password placeholder.
4. Use the direct database connection string if your deployment supports it; otherwise use Supabase's session pooler connection string. Keep `sslmode=require`.
5. The backend creates its tables and indexes automatically on its first successful API request. No manual SQL migration is required.

Tables created: `users`, `profiles`, `resumes`, `jobs`, `analyses`, `recommendations`, `progress_records`, `taxonomy`, `resources`, `quick_matches`, `meta`, `login_attempts`.

**Existing SQLite data is not automatically copied.** Before production use, export the existing `raven.db` data and run a controlled migration. Do not point this app at an empty Supabase project and assume existing users/history have been transferred.

## 2. Environment variables

Copy `.env.example` to `.env.local` for local development and set:

- `SUPABASE_DB_URL`: Supabase PostgreSQL URI.
- `RAVEN_SECRET_KEY`: random secret of at least 32 characters. Keep it stable; changing it invalidates all sessions.
- `RAVEN_ADMIN_EMAIL`: initial administrator email.
- `RAVEN_ADMIN_PASSWORD`: strong initial administrator password. Set this before the first API request. If omitted, a random password is printed in function logs.
- `CORS_ORIGINS`: comma-separated allowed frontend origins.
- `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `ADZUNA_COUNTRY`: optional live Adzuna integration.

Never commit `.env.local` or expose `SUPABASE_DB_URL` / `RAVEN_SECRET_KEY` in browser variables. Do not prefix secrets with `NEXT_PUBLIC_`.

## 3. Local development

Requirements: Node.js 20+, Python 3.11+.

```bash
npm install
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. Next.js serves the frontend and Vercel's Python runtime is not emulated by `next dev`; for local API testing, run the API separately:

```bash
uvicorn api.index:app --reload --port 8000
```

For that local split setup, change `API` in `app/page.tsx` from `/api` to `http://localhost:8000/api`, and set `CORS_ORIGINS=http://localhost:3000`.

## 4. Deploy to Vercel

1. Push the contents of this folder to a new GitHub repository (the root must contain `package.json`, `vercel.json`, `api/index.py`, and `app/`).
2. Import the repository in Vercel. Set the Framework Preset to **Next.js** and Root Directory to `./`.
3. Add all required environment variables from `.env.example` in Vercel → Project → Settings → Environment Variables. Add them to Production and Preview as appropriate.
4. Set `CORS_ORIGINS` to your Vercel production URL (and preview URL if needed).
5. Deploy. Open `/api/health` on the deployed domain; it should return `{"ok":true,"service":"RAVEN API"}`.
6. Register a student account, sign out, then sign in with the initial administrator credentials. Change the administrator password after first login.

## 5. Security and production notes

- Existing RAVEN PBKDF2-SHA256 password hashes are preserved for accounts that are migrated with their original `password_hash` values.
- API sessions are signed with `RAVEN_SECRET_KEY` and expire after seven days. Keep the secret server-side.
- Use HTTPS only. Restrict Supabase database network access where possible and enable backups / point-in-time recovery on a paid plan if the data matters.
- The backend uses a database connection per operation. For high concurrency, use Supabase's transaction pooler and test connection limits.
- The API currently returns extracted resume text to the authenticated browser after upload so the user can review it. Do not add logging of resume contents.
- The prepared job dataset is fictional/demo data and must remain labelled as sample postings in a production UI.

## 6. Parity checklist before replacing the original

- [ ] Export and migrate existing SQLite users, profiles, resumes, jobs, analyses, recommendations, progress, taxonomy and resources.
- [ ] Verify existing users can sign in with their current passwords after migration.
- [ ] Port the guided requirement confirmation/editing screen and its Unclear priority behaviour.
- [ ] Port the original PDF report export and CSV export.
- [ ] Port snapshot comparison and re-analysis workflow.
- [ ] Port full administrator taxonomy/resource management and admin account settings.
- [ ] Verify all mobile layouts and accessibility with actual users.
- [ ] Run the original 31-test suite against the migrated domain layer and add API/browser integration tests.
- [ ] Validate rate limiting, session revocation, account deletion and database backups.

## Project structure

```text
app/                  Next.js pages and visual system
api/index.py          FastAPI Vercel serverless entry point
backend/raven/        Original RAVEN engine + PostgreSQL repository adapter
  seed_data/          Original jobs, skills and resources
  services.py         Original matching/scoring/recommendation services
  extractors.py       Original PDF/DOCX/TXT extraction
  repository_pg.py    Supabase PostgreSQL persistence
components/           Reserved for shared React components
lib/                  Reserved for frontend utilities
vercel.json           Vercel Python function routing
requirements.txt      Python runtime dependencies
```

## Existing database migration

If you have the original `raven.db`, copy it to your working machine and run:

```bash
pip install -r requirements.txt
SUPABASE_DB_URL='your-supabase-postgres-uri' python backend/migrate_sqlite_to_supabase.py /absolute/path/to/raven.db
```

The migration keeps original `password_hash` values so users can continue using their existing RAVEN passwords. It skips rows whose primary keys already exist. Run it once against a fresh Supabase project before the first real user signup. Review the printed row counts and compare them with the SQLite source. Keep a backup of `raven.db`; the script does not alter it.
