# Bright Harbor Careers

Bright Harbor Careers is a modern applicant tracking system with two separate experiences:

- Public career site for candidates
- Administrative ATS for HR professionals, hiring managers, contributors, and admins

Recommended deployment stack:

- GitHub for source control
- Supabase for PostgreSQL data
- Netlify for hosting the Next.js app

The app uses Next.js App Router, React, TypeScript, Tailwind CSS, shadcn-style local UI components, React Hook Form, Zod, Auth.js, Prisma, PostgreSQL, Docker, and a Microsoft Graph-ready integration layer.

## Important Data Note

The project is configured for Prisma + PostgreSQL, and Supabase is the recommended production database host. The Prisma schema, seed script, Auth.js adapter, and deployment variables are ready for Supabase.

Some rich ATS preview screens still read from local sample data in `lib/mock-data.ts`. To make every table and screen fully live from Supabase, replace those mock reads route by route with Prisma queries. The database structure is already in place for that work.

## Fast Local Preview

Use this when you just want to open the app locally.

```bash
cd "/Users/rebeccakaul/Documents/Employee Onboarding Tracker"
npm install
cp .env.example .env
npm run prisma:generate
npm run dev
```

Open:

- Public site: [http://localhost:3000](http://localhost:3000)
- Jobs: [http://localhost:3000/jobs](http://localhost:3000/jobs)
- Admin login: [http://localhost:3000/login](http://localhost:3000/login)
- Admin dashboard: [http://localhost:3000/dashboard](http://localhost:3000/dashboard)

Demo login:

- Email: `admin@brightharbor.example`
- Password: `BrightHarbor!2026`

For local preview, `.env.example` uses `AUTH_ENFORCE=false`, so the dashboard can open without a live database session.

## Prerequisites

- Node.js 22 or newer
- npm 11 or newer
- Git
- GitHub account
- Netlify account
- Supabase account
- Docker Desktop, only if you want local PostgreSQL

Check local versions:

```bash
node -v
npm -v
git --version
docker --version
```

## Recommended Production Setup

Follow this order:

1. Put the project in GitHub.
2. Create a Supabase project.
3. Add Supabase database URLs to local `.env`.
4. Run Prisma migrations against Supabase.
5. Connect the GitHub repo to Netlify.
6. Add the same environment variables in Netlify.
7. Deploy.

## 1. Connect The Project To GitHub

This folder is not a Git repository until you initialize it.

```bash
cd "/Users/rebeccakaul/Documents/Employee Onboarding Tracker"
git init -b main
git add .
git commit -m "Initial Bright Harbor Careers app"
```

Create a new empty GitHub repository named:

```text
bright-harbor-careers
```

Do not initialize the GitHub repository with a README, license, or `.gitignore`, because this project already has those files.

Connect your local project to GitHub:

```bash
git remote add origin https://github.com/YOUR-USERNAME/bright-harbor-careers.git
git remote -v
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username or organization.

Alternative with GitHub CLI:

```bash
gh auth login
gh repo create bright-harbor-careers --private --source=. --remote=origin --push
```

## 2. Create The Supabase Database

1. Open Supabase.
2. Create a new project.
3. Save the database password somewhere secure.
4. Go to the project database connection settings.
5. Copy two connection strings:

- `DATABASE_URL`: Supabase pooled connection string for application traffic.
- `DIRECT_URL`: Supabase session-pooler or direct connection string for Prisma migrations.

Recommended pattern:

```bash
DATABASE_URL="postgresql://postgres.PROJECT_REF:PASSWORD@REGION.pooler.supabase.com:6543/postgres?pgbouncer=true&connection_limit=1"
DIRECT_URL="postgresql://postgres.PROJECT_REF:PASSWORD@REGION.pooler.supabase.com:5432/postgres"
```

Notes:

- `DATABASE_URL` is what the deployed app uses at runtime.
- `DIRECT_URL` is what Prisma uses for migrations.
- If your password contains special characters, URL-encode it before placing it in the connection string.
- Supabase connection strings vary by region and project. Use the exact values from your Supabase dashboard.

## 3. Configure Local Environment For Supabase

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and replace the local database URLs:

```bash
DATABASE_URL="your-supabase-pooled-url"
DIRECT_URL="your-supabase-session-or-direct-url"
```

Keep these local development values unless you are preparing production:

```bash
NEXTAUTH_URL="http://localhost:3000"
AUTH_TRUST_HOST="true"
DEMO_MODE="true"
AUTH_ENFORCE="false"
```

Generate a strong production auth secret:

```bash
openssl rand -base64 32
```

Use that generated value for:

```bash
AUTH_SECRET="generated-secret"
```

## 4. Run Prisma Against Supabase

Generate the Prisma client:

```bash
npm run prisma:generate
```

Create and apply the initial migration:

```bash
npm run prisma:migrate
```

Seed sample data into Supabase:

```bash
npm run prisma:seed
```

Open Prisma Studio:

```bash
npx prisma studio
```

For production deployments, use:

```bash
npm run prisma:migrate:deploy
```

## 5. Configure Netlify

This project includes `netlify.toml`:

```toml
[build]
  command = "npm run netlify:build"
  publish = ".next"

[build.environment]
  NODE_VERSION = "22"
  NPM_FLAGS = "--include=dev"
```

The Netlify build command runs:

```bash
npm run prisma:generate && npm run build
```

That matters because Netlify installs dependencies in a fresh environment and needs the Prisma client generated before the Next.js build.

## 6. Deploy To Netlify From GitHub

1. Push the latest code to GitHub:

```bash
git add .
git commit -m "Configure Supabase and Netlify deployment"
git push
```

2. Open Netlify.
3. Choose "Add new site" or "Import an existing project".
4. Connect your GitHub account.
5. Select the `bright-harbor-careers` repository.
6. Confirm these build settings:

```text
Build command: npm run netlify:build
Publish directory: .next
Node version: 22
```

7. Add these environment variables in Netlify:

```bash
DATABASE_URL="your-supabase-pooled-url"
DIRECT_URL="your-supabase-session-or-direct-url"
NEXTAUTH_URL="https://your-netlify-site.netlify.app"
AUTH_SECRET="your-strong-random-secret"
AUTH_TRUST_HOST="true"
DEMO_MODE="false"
AUTH_ENFORCE="true"
RESUME_STORAGE_DRIVER="local"
MICROSOFT_REDIRECT_URI="https://your-netlify-site.netlify.app/api/microsoft/callback"
```

8. Deploy the site.

9. After deployment, update `NEXTAUTH_URL` to your final custom domain if you add one.

## 7. Apply Supabase Migrations For Production

Netlify should not run schema-changing development migrations during every app build.

Recommended options:

- Run migrations locally against Supabase before deploying:

```bash
npm run prisma:migrate
git add prisma/migrations
git commit -m "Add database migration"
git push
```

- Or run production-safe migrations from a trusted environment:

```bash
npm run prisma:migrate:deploy
```

After migrations, seed only when you intentionally want demo/sample records:

```bash
npm run prisma:seed
```

## 8. Microsoft 365 Redirect URL

If you connect Microsoft 365 later, add this callback URL to the Microsoft Entra ID App Registration:

```text
https://your-netlify-site.netlify.app/api/microsoft/callback
```

Then set the same URL in Netlify:

```bash
MICROSOFT_REDIRECT_URI="https://your-netlify-site.netlify.app/api/microsoft/callback"
```

## Local PostgreSQL Option

If you want local PostgreSQL instead of Supabase during development:

```bash
docker compose up -d postgres
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
npm run dev
```

Local database values:

```bash
DATABASE_URL="postgresql://bright_harbor:bright_harbor@localhost:5432/bright_harbor?schema=public"
DIRECT_URL="postgresql://bright_harbor:bright_harbor@localhost:5432/bright_harbor?schema=public"
```

## Main Product Routes

Candidate experience:

- `/` - Public home page
- `/jobs` - Searchable job board
- `/jobs/[slug]` - Job details page
- `/jobs/[slug]/apply` - Dynamic application form
- `/about` - Recruiting brand page
- `/contact` - Candidate contact page

Admin experience:

- `/login` - Secure login
- `/dashboard` - Hiring dashboard
- `/dashboard/jobs` - Job management
- `/dashboard/jobs/new` - Multi-step job creation wizard
- `/dashboard/candidates` - Candidate pipeline and list
- `/dashboard/candidates/[id]` - Candidate profile with communications
- `/dashboard/team` - Users, roles, and permissions
- `/dashboard/reports` - Hiring reports
- `/dashboard/settings` - Organization, templates, roles, and integrations

## API Routes

Core ATS:

- `GET /api/jobs`
- `POST /api/jobs`
- `GET /api/jobs/[id]`
- `PATCH /api/jobs/[id]`
- `DELETE /api/jobs/[id]`
- `GET /api/candidates`
- `GET /api/candidates/[id]`
- `PATCH /api/candidates/[id]`
- `POST /api/applications`
- `GET /api/questions`
- `POST /api/questions`
- `POST /api/uploads/resume`
- `GET /api/search?q=designer`
- `GET /api/reports`
- `GET /api/users`
- `GET /api/roles`
- `GET /api/admin/audit-logs`

Communications and Microsoft 365:

- `GET /api/communications?candidateId=cand_001`
- `POST /api/communications`
- `GET /api/microsoft/authorize`
- `GET /api/microsoft/callback`
- `POST /api/microsoft/test-connection`
- `POST /api/microsoft/sync`

## Database Models

The Prisma schema is in `prisma/schema.prisma`.

Major models:

- `Organization`
- `User`
- `Role`
- `Permission`
- `Department`
- `Job`
- `Application`
- `Candidate`
- `Resume`
- `Question`
- `Answer`
- `TeamAssignment`
- `Note`
- `Activity`
- `Interview`
- `Tag`
- `Attachment`
- `Communication`
- `EmailTemplate`
- `IntegrationConfig`
- `ConnectedMailbox`
- `AuditLog`

## Resume And Attachment Storage

Local development stores uploaded resume files under:

```text
storage/resumes
```

Netlify file storage is ephemeral, so production resume storage should be moved to S3 or Supabase Storage before handling real candidate documents.

Recommended production values for S3:

```bash
RESUME_STORAGE_DRIVER="s3"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="your-private-bucket"
AWS_ACCESS_KEY_ID="..."
AWS_SECRET_ACCESS_KEY="..."
```

## Validation

Run all checks:

```bash
npm run typecheck
npm run lint
npm run test
npm run build
npm audit
```

What each command does:

- `npm run typecheck` - TypeScript validation
- `npm run lint` - ESLint validation
- `npm run test` - Lightweight role and scoring tests
- `npm run build` - Production Next.js build
- `npm audit` - Dependency security audit

## Production Checklist

Before production:

- Supabase project created
- `DATABASE_URL` set to Supabase pooled URL
- `DIRECT_URL` set to Supabase migration URL
- Prisma migrations applied
- `AUTH_SECRET` set to a strong generated value
- `AUTH_ENFORCE=true`
- `DEMO_MODE=false`
- Netlify environment variables configured
- Netlify production domain added to `NEXTAUTH_URL`
- Microsoft redirect URL updated if Outlook integration is enabled
- Resume storage moved to S3 or Supabase Storage
- OAuth tokens encrypted with production key management
- Background workers planned for email sync, scheduled sends, resume parsing, and calendar webhooks
- Mock data reads replaced with Prisma queries where live data is required

## Troubleshooting

### npm cache permission error

If `npm install` reports a cache permission issue, use a local cache:

```bash
npm install --cache ./.npm-cache
```

### Port 3000 is already in use

Run the app on another port:

```bash
npm run dev -- --port 3001
```

### Prisma cannot connect to Supabase

Check:

- `DATABASE_URL` is the pooled Supabase URL.
- `DIRECT_URL` is the session-pooler or direct Supabase URL.
- The database password is URL-encoded.
- The Supabase project is not paused.
- Your local network allows outbound PostgreSQL connections.
- Netlify has both `DATABASE_URL` and `DIRECT_URL` set.

### Prisma says config detected and skips environment variable loading

That message is normal. This project loads `.env` in `prisma.config.ts`.

### Dashboard opens without login locally

That is expected when:

```bash
AUTH_ENFORCE="false"
```

Set this for production:

```bash
AUTH_ENFORCE="true"
```

### Netlify build cannot find Prisma Client

Confirm Netlify is using:

```text
Build command: npm run netlify:build
```

That command runs `prisma generate` before `next build`.

### File watcher warning on macOS

The dev server may print:

```text
EMFILE: too many open files, watch
```

The app can still serve pages. Close other development servers or increase the local file descriptor limit before starting Next.js.

## Project Structure

```text
app/                    Next.js routes, pages, and API endpoints
components/             Shared UI and product components
lib/                    Validation, RBAC, security, mock data, integrations
lib/microsoft/          Microsoft Graph provider pattern
lib/communications/     Central messaging hub and email matching
prisma/                 Prisma schema and seed script
tests/                  Lightweight automated tests
public/                 Static assets
storage/                Local upload directory, ignored by git
netlify.toml            Netlify build settings
```

## Future Work

- Replace mock-backed UI routes with Prisma queries
- Add Supabase Storage or S3 adapter for real documents
- Add Playwright end-to-end tests for candidate applications and HR workflows
- Add real Microsoft Graph webhook subscriptions for mail and calendar sync
- Add production token encryption using AWS KMS, Azure Key Vault, or another managed key service
- Add background workers for scheduled sends, Teams link generation, and resume parsing
- Add full i18n routing and locale-aware content
# Bright-Harbor-Careers
