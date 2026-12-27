# JobWatch (TCA Job Watch)

Job alerts + application tracker. Users sign in (Google or email/password), say which roles,
places, salary floor, experience cap, **delivery windows** and **channels** they want, and get
matches from LinkedIn, Indeed and employer career sites (via [freehire.me](https://freehire.me)) by
**email, Telegram or Discord**. Every match lands in a
**job log / tracker** with stage, applied date, resume + cover letter used, notes and the full JD.

New matches pop up in a **swipe sorter** (Apply / Super Apply with a 24-hour timer / Maybe / Not
interested), every job shows **pay** (posted, or a clearly labelled estimate), and each job page has
an **Application kit**: cover letter and tailored resume as Word files, follow-up and thank-you
emails, a recruiter email finder, and an interview-practice prompt for ChatGPT / Claude / Gemini.

| Piece | Where | Tech |
|---|---|---|
| Website + API | Vercel | Next.js 15 (App Router), React 19 |
| Auth + DB + files | Supabase (`tca-job-watch`, ca-central-1) | Postgres + RLS, Auth, Storage |
| Scraper + delivery | GitHub Actions, started every 30 min by an outside timer (cron-job.org) | Python + [JobSpy](https://github.com/speedyapply/JobSpy) + [freehire.me](https://github.com/strelov1/freehire) API |

## Job sources
| Source | What it adds | How |
|---|---|---|
| LinkedIn + Indeed | The biggest boards | JobSpy in the worker; LinkedIn's public search pages for "Find jobs now" |
| [freehire.me](https://freehire.me) (open source) | Postings straight from employer career sites (Workday, Greenhouse, Lever, Oracle, Dayforce, iCIMS…), each with a **"is this job real?"** read-out (fresh / stale / maybe evergreen, reposts), the listed requirements and the minimum years asked for | Public keyless API, `GET /api/v1/agent/jobs/search` (`lib/freehire.ts`, `freehire()` in the worker) |

Both run side by side; either can fail without affecting the other. freehire's keyword search is
loose, so its results must match the alert's role in the title (`titleMatchesRole`), and the same
opening found on two sources (same title + employer) is kept once, preferring the employer's own
link. Only the role, city and country are sent. Postings show a freshness badge ("Posted 2d ago",
"Reposted 4×", "Maybe evergreen"), and the job page lists must-haves and nice-to-haves.

## How it fits together
```
Browser ──> Next.js (Vercel) ──RLS──> Supabase  <──secret-gated RPCs── worker (GitHub Actions, every 30 min)
                     │                                                   │
          Telegram webhook (/api/telegram/webhook)              scrape due alerts (JobSpy)
                                                                deliver queued matches in-window
```
- No service-role key is used anywhere. The worker and the Telegram webhook call narrow
  `SECURITY DEFINER` functions gated by secrets stored in the private `private.app_config` table.
- Email alerts go only to the user's verified sign-in email. Telegram chats can only be linked by
  the bot itself (`/start <token>`), so nobody can point alerts at someone else.

## Environment variables
**Vercel** (Project → Settings → Environment Variables):
`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_SITE_URL`,
`TELEGRAM_BOT_TOKEN`, `NEXT_PUBLIC_TELEGRAM_BOT_USERNAME`, `TELEGRAM_WEBHOOK_SECRET`,
`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM` (a free Gmail account with an
app password works; any SMTP relay such as Brevo's free plan drops in by changing these),
`WORKER_SECRET` (same value as the GitHub secret; lets the worker trigger search briefs), optional `DEMO_EMAIL` + `DEMO_PASSWORD` (enables the one-click read-only demo;
writes are blocked in the database for that account).

**GitHub Actions** (repo → Settings → Secrets and variables → Actions):
secrets `WORKER_SECRET`, `TELEGRAM_BOT_TOKEN`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`,
`EMAIL_FROM`; variable `SITE_URL`.

## 100% free, no paid APIs
Everything runs on free tiers and keyless, open resources: JobSpy (open source), LinkedIn's
public job pages and freehire.me's public API (open source) for searching; schema.org data, page markup and Jina Reader (open source,
keyless) for job descriptions; Clearbit's free company autocomplete and Google public DNS for the
email finder; official open wage data (Job Bank, U.S. BLS) for pay estimates; Gmail SMTP,
Telegram and Discord webhooks for alerts. Cover letters, resumes, emails and interview prompts are
built by the app's own templates; the interview prompt is pasted into the user's own free
ChatGPT / Claude / Gemini account.

## Pay: posted first, estimates clearly labelled
`lib/pay/` decides what every card, list, email and the dashboard show:
1. **Posted pay**: the posting's salary field (JobSpy for Indeed/LinkedIn, LinkedIn's card), the
   posting's schema.org `baseSalary`, or a pay sentence in the description (`pay_hint` in the database).
2. **Estimate** when nothing is posted: the job title is matched to an occupation
   (`lib/pay/data/occupations.json`) and looked up in official wage data for the area: Canada's
   **Job Bank wages 2025** (by city region, then province, then national) and the **U.S. BLS OEWS
   May 2025** (by state, then national). Seniority in the title moves the band (entry-level, mid,
   senior, lead). Estimates are always a range, marked **Est.**, with fine print.

Refresh the data each year with `python scripts/build_wages.py <download-dir>` (sources and steps
are in the script). The worker gets pay labels from the site's `/api/pay`.

## Search briefs (email after "Find jobs now")
After a manual search, users who get email alerts receive a short brief: counts, typical pay, top
picks (posted pay first), companies hiring, and a button back to the sorter (`lib/brief.ts`).
- Inside one of the user's delivery windows (their timezone, `lib/schedule.ts`) it is sent at once.
- Outside them it is queued in `scheduled_messages` for the exact moment the next window opens;
  further searches while it waits join the same email. Jobs already sorted in the app are dropped,
  and nothing is sent if none are left.
- The worker calls `POST /api/briefs/run` (Bearer `WORKER_SECRET`, also set on Vercel) every run to
  send what's due. Users can turn briefs off in Settings; every brief links there.
- An instant alert's first batch follows the same rule: sent now only if a window is open.

## Your data, security and limits

**Your data.** Settings → *Your data* lets people download everything stored about them (JSON), delete their job log, documents (files included), alerts, or all of it, and delete their account. Account deletion removes the stored files, then calls `delete_my_account()` (migration `20261017000014`), which removes the sign-in; everything else cascades from it.

**Injection.** No SQL is built from strings: Supabase/PostgREST takes values as parameters, database functions use typed arguments with no dynamic SQL, and Row Level Security limits every query to the signed-in user. Inputs are cleaned in `lib/sanitize.ts` (type, length, control characters, UUID/date/enum checks). The job-log search is the only filter string built from user text; `filterTerm()` whitelists its characters and the value is quoted. Links people paste are fetched through `lib/safeFetch.ts`, which only allows public hosts and re-checks every redirect and DNS answer.

**CSRF and framing.** Server actions are POST-only and Next.js rejects them when `Origin` doesn't match the host. Cookie-based route handlers (`/auth/demo`, `/auth/signout`, the data export) refuse cross-site requests, session cookies are `SameSite=Lax`, and every page is sent with `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `nosniff`, HSTS and a strict referrer policy (`next.config.ts`).

**Rate limits** (`lib/ratelimit.ts`, counted in Postgres by `rate_limit_hit()` so all servers and the worker share them; fails open):

| What | Limit |
| --- | --- |
| Find jobs now / new alerts | 8 / 12 per user per hour |
| Add job / fetch description | 60 / 40 per user per hour |
| Application kit / email finder | 150 / 25 per user per hour |
| Test messages · export · deletes | 6 · 10 · 10 per user per hour |
| Other saves (swipes, stages, settings) | 900 per user per hour |
| `/api/pay` · demo sign-in | 300 per IP per hour · 15 per IP per 15 min |
| Telegram bot messages in | 30 per chat per minute |
| LinkedIn (on-demand) · freehire.me · Jina Reader · Clearbit · DNS · company sites | 240/h · 120/min · 15/min · 300/h · 600/h · 600/h app-wide |
| Email | 450 a day app-wide (Gmail's free limit is ~500) and 30 per address per day |

Database backstops apply even to direct API calls: 600 jobs per user per hour and 50 documents (30 uploads per hour) per user. Telegram sends are paced at about one message a second per chat and Discord at two a second, both waiting and retrying once on a 429. The worker pauses between searches and does at most 40 per run. Emails carry a `List-Unsubscribe` link.

**Set in the Supabase dashboard** (not in code): Authentication → Rate Limits (keep sign-up/sign-in and email-sending limits low, e.g. 30 emails/hour), and optionally Authentication → Attack Protection → CAPTCHA (Cloudflare Turnstile is free). Google Cloud: the OAuth client needs no quota changes; keep the consent screen's authorised domains to this site only.

## Delivery windows
Defined in `lib/config.ts` and mirrored in `worker/run_alerts.py` (`WINDOWS`) — keep them in sync.
Matches found outside a user's windows wait and are delivered when the next window opens, in the
user's timezone. `instant` = every match while a window is open; `daily`/`weekly` = one digest.

## Adding the paywall later
Everything gates through `lib/plans.ts` → `entitlementsFor(plan)`.
1. Add a checkout route (e.g. Stripe Checkout) and a billing webhook.
2. The webhook sets `profiles.plan`, `plan_status`, `plan_renews_at`, `billing_customer_id`
   (users can't write these). Use a secret-gated RPC like the worker's, or the service role server-side.
3. Set `BETA_ALL_FEATURES = false` in `lib/plans.ts`.
4. Lower the free alert cap without a deploy:
   `update private.app_config set value = '3' where key = 'alert_limit_free';`
   (enforced in the database by `enforce_alert_limit`, so it can't be bypassed via the API).

## Keeping the worker running
GitHub pauses a `schedule:` workflow in a public repo after 60 days without a commit, and it
often skips scheduled runs when it is busy (in December 2026 the "every 30 min" schedule ran only
1 to 6 times a day). So the worker is started from outside GitHub instead: cron-job.org (free)
calls the workflow's `workflow_dispatch` API at :23 and :53 past every hour. A workflow with no
`schedule:` is never paused for inactivity. Actions minutes are free on public repos.

Setup:
1. GitHub token: Settings → Developer settings → Personal access tokens → Fine-grained tokens →
   Generate new token. Name `JobWatch timer`, expiry 1 year, Only select repositories →
   `TCA_Job_Watch`, Repository permissions → Actions: Read and write. Note the expiry date.
2. cron-job.org (free account) → Create cronjob:
   - URL `https://api.github.com/repos/JigarKanjani/TCA_Job_Watch/actions/workflows/alerts.yml/dispatches`
   - Schedule: custom, minutes 23 and 53, every hour, every day.
   - Advanced → Request method `POST`; headers `Authorization: Bearer <token>`,
     `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`;
     request body `{"ref":"main","inputs":{"phase":"all"}}`.
   - Notifications: on failure. Save, then Test run: GitHub answers `204` and a
     `workflow_dispatch` run appears on the Actions tab.
3. Once those runs appear every 30 min, delete the `schedule:` lines from
   `.github/workflows/alerts.yml`.
4. Renew the token before it expires (a refused call shows up as a cron-job.org failure email).

The workflow's `concurrency` group queues overlapping runs, so the backup schedule and the outside
timer can both be on for a while without running at the same time.

## Local development
```bash
cp .env.example .env.local   # fill in values
npm install && npm run dev
# worker
pip install -r worker/requirements.txt
SUPABASE_URL=... SUPABASE_PUBLISHABLE_KEY=... WORKER_SECRET=... python worker/run_alerts.py
```
