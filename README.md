<div align="center">

# Quiz AI

**A full-stack study app that turns course files, lecture recordings and YouTube videos into AI-generated quizzes, with explanations, exams and progress tracking.**

[![Live demo](https://img.shields.io/badge/Live_demo-quiz.ziadalghawi.com-1660ff)](https://quiz.ziadalghawi.com)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-99%2B_in_every_category-0cce6b)](#tests-and-ci)
[![Source code: private](https://img.shields.io/badge/Source_code-private-lightgrey)](#source-code)

[Live demo](https://quiz.ziadalghawi.com) · [Features](#features) · [Tech stack](#tech-stack) · [Architecture](#architecture) · [Tests and CI](#tests-and-ci) · [Source code](#source-code)

</div>

This repository shows what Quiz AI does and how it is built: screenshots, a demo GIF, the
architecture and the stack. The source code is private and is not shared or handed out, but I'm
happy to show it and walk you through it in a call. See [Source code](#source-code).

## Live demo

**[quiz.ziadalghawi.com](https://quiz.ziadalghawi.com)**

No account is needed: **Open the live demo** gives you your own workspace with four sample courses,
their quizzes and eight weeks of results, plus a short tour. You can also make quizzes from your own
files there. Payments run in Stripe test mode (card `4242 4242 4242 4242`).

![Quiz AI landing page: turn lecture PDFs into practice exams](docs/screenshots/landing.png)

| Instant feedback with an explanation                             | Results with corrections and a mistakes retry                                 |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| ![Quiz player after an answer](docs/screenshots/quiz-player.png) | ![Results screen with a review of every answer](docs/screenshots/results.png) |

<details>
<summary><strong>Watch the demo</strong>: open the live demo, take a quiz, see the result and the overview</summary>

![Demo: the live demo opens a sample course, a quiz with explanations, the result and the overview](docs/demo.gif)

<sub>Recorded on a production build with the live demo's sample data.</sub>

</details>

| Your courses and their chapters                                         | Overview: progress, review queue and stats                     |
| ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| ![A course page with chapters and quizzes](docs/screenshots/course.png) | ![The overview page with stats](docs/screenshots/overview.png) |

## Highlights

- **A complete product, live in production:** accounts, subscriptions, a guest trial, public share
  links and a full study workflow, running on Vercel and Supabase.
- **AI with a controlled cost:** a cheaper model goes first, with one retry on a stronger model.
  Output is schema-validated, and quotas, a burst limit and a global daily cap bound the spend.
- **Tested at three levels:** 583 automated tests (unit, real Postgres and Playwright), run on
  every pull request.
- **Observable in production:** one-line JSON logs for every generation, Stripe event and server
  error, and a private admin page with the success rate, time per quiz and why generations fail.
- **Security on the server:** ownership checks on every read and write, server-side scoring, and
  exams that never send the correct answers to the browser.
- **Production-style delivery:** scanned container images, a Helm chart and GitOps with Argo CD on
  a local Kubernetes cluster.

## Features

**Study material and generation**

- **Courses and chapters:** upload PDF, Word, PowerPoint, Excel, OpenDocument or text files (up to
  50 MB each) as chapters of a course. Files are read in the browser, so only their text is sent;
  it is saved with where each page, slide or sheet starts, and the file itself isn't stored.
- **Photos and scans:** photos of notes become one chapter, and a scanned PDF is recognized and
  read page by page. Gemini writes down each page's text once (about 2 seconds and $0.001 a page),
  so every quiz after that costs the same as from a PDF.
- **Recordings and videos:** the browser cuts the sound of a lecture into pieces of 5 minutes and
  compresses it, so a video of several hundred MB is never uploaded. Gemini writes down what is said
  once (about 3 seconds and $0.004 a piece), and each answer shows the minute it comes from.
- **YouTube videos:** paste the link of a public video. Gemini reads it from YouTube in pieces of 5
  minutes, so nothing is downloaded, and each answer links to its minute in the video. The server
  works out the length with Gemini's free token count, without a YouTube API key.
- **AI quiz generation:** pick chapters and a question count; Gemini writes questions with four
  options, a short explanation and the page the answer comes from, with a quote. The app looks for
  each quote on the document's pages and shows only the quotes it finds.
- **Quick quiz:** one file or video straight to a quiz, without setting up a course.
- **Review quiz:** mix questions from 2 to 10 generated quizzes of a course. It makes no AI call, so
  it is instant and doesn't count toward the monthly quota.

**Practice and progress**

- **Quiz player:** one question at a time, keyboard shortcuts (1–4, Enter), and the right answer
  with its explanation, the page, slide, sheet or minute and the quote after each answer.
- **Results and saved attempts:** score, every answer with the correct one, and the explanation,
  beside the quiz's last tries, the course's chapter mastery and the weakest chapter to practise
  next. Attempts can be reopened later from the course page.
- **Practice mistakes:** retry only the questions you got wrong, in one quiz or across a whole
  course.
- **Review queue:** every question you miss in a saved quiz or exam comes back the next day. Each
  right answer moves it up one of five boxes, so it comes back after 3, 7, 14 and then 30 days; a
  miss starts it over. The overview shows how many are due today, and a round takes up to 20 of
  them.
- **Mastery:** each chapter's and course's score from the newest try at each of its quizzes; a quiz
  made from several chapters counts for each of them in equal parts.
- **Course exam:** 10, 20 or 30 questions from all quizzes of a course, a question navigator, and no
  feedback until you finish.
- **Stats:** the weekly average score over eight weeks, mastery by course, the last seven days,
  streaks and an activity heatmap (plain SVG, keyboard accessible, no chart library).

**Accounts, plans and sharing**

- **Live demo:** one click signs a visitor in as a guest and fills their workspace with four sample
  courses, 15 quizzes and 40 attempts over eight weeks, with a tour that ticks its own steps. "Reset
  demo" starts again.
- **Guest trial:** up to 3 quizzes without an account. Signing up and then signing in on the same
  device moves them, their attempts and their quota use to the account.
- **Quiz sharing:** a public link that can be turned off at any time. Anyone can play without an
  account, and signed-in users can save a copy.
- **Plans and billing:** Free (10 AI quizzes a month, 5–15 questions) and Pro (50 a month, up to 25
  questions), with Stripe Checkout and the Stripe billing portal.
- **Accounts:** email and password or Google, password reset and email change with 6-digit codes,
  and account deletion that also cancels the subscription.
- **Interface:** light and dark mode, and layouts down to phone width.

![A course exam with the question navigator](docs/screenshots/exam.png)

## Tech stack

| Area      | Technology                                                                                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Framework | Next.js 16 (App Router, Server Components, Server Actions), React 19                                                                                                |
| Language  | TypeScript (strict), Zod at every boundary                                                                                                                          |
| Database  | PostgreSQL 17, Drizzle ORM, committed SQL migrations                                                                                                                |
| Auth      | Better Auth: email/password, Google OAuth, database sessions                                                                                                        |
| AI        | Gemini 3.5 Flash-Lite with one retry on Gemini 3.8 Flash, via LangChain, streamed JSON output                                                                       |
| Documents | PDF.js, fflate and a small XML reader in the browser; Mediabunny for sound; Gemini for photos, scans, recordings and YouTube videos; unpdf as the server's fallback |
| Payments  | Stripe Checkout, billing portal and webhooks                                                                                                                        |
| Email     | Nodemailer over SMTP                                                                                                                                                |
| UI        | Tailwind CSS 4, Radix UI primitives, lucide icons                                                                                                                   |
| Quality   | Vitest, Playwright, ESLint, Prettier, knip, jscpd, GitHub Actions                                                                                                   |
| Hosting   | Vercel (app), Supabase (Postgres)                                                                                                                                   |
| DevOps    | Docker, GHCR, Trivy, Helm, kind, Argo CD, Sealed Secrets                                                                                                            |

## Architecture

```mermaid
flowchart LR
  Browser -->|pages| RSC[Server Components]
  Browser -->|forms| SA[Server Actions]
  Browser -->|PDF upload, generation| API[Route handlers]
  RSC --> Services
  SA --> Services
  API --> Services
  Services[src/server/services] --> DB[(PostgreSQL)]
  Services -->|quiz generation| Gemini[Google Gemini]
  Services --> Stripe
  Stripe -->|signed webhook| API
  Cron[Vercel Cron] -->|daily guest cleanup| API
  Services --> SMTP[Email]
  Browser -->|sign-in| Auth[Better Auth] --> DB
  Auth --> Google[Google OAuth]
```

- **Reads:** Server Components call the services in `src/server/services`.
- **Writes:** Server Actions validate the input with Zod, check the session and call a service.
- **Route handlers** only where plain HTTP is needed: PDF upload and generation, the Stripe
  webhook, auth, `/api/health` and the daily guest cleanup.
- **Business logic and every database query** live in the services; components and handlers stay
  thin. Plan limits and question counts have one source of truth, `src/lib/plans.ts`.
- **Generation:** the limits are checked first and answer at once. Then the route streams the
  progress as JSON lines while Gemini writes the quiz as JSON text: a small counter
  (`src/lib/question-counter.ts`) sees each question finish before the rest arrives, and the whole
  answer is checked against the Zod schema at the end. Only an error, an invalid schema or too few
  questions trigger the retry on the stronger model. Answers are shuffled in code, and the text
  sent to the model is capped to bound the cost per quiz.

<details>
<summary><strong>Security and cost control</strong></summary>

- **Ownership on every read and write:** someone else's course, quiz or attempt is a 404, the same
  as a missing one, so ids can't be probed.
- **The server scores attempts:** the browser sends only the chosen answer ids; exams never send
  the correct answers to the browser.
- **Payments:** the price comes from server configuration. The webhook verifies Stripe's
  signature, and the subscription status alone decides the plan.
- **Authentication:** scrypt password hashes, database sessions, rate limits on sign-in, sign-up
  and password reset (stored in Postgres, so they work across serverless instances), and the same
  answer for new and existing emails at sign-up.
- **Uploads:** the text the browser read is checked with Zod, PDFs and page images by signature and
  size, with caps on chapters per course and per user, and an upload rate limit. Office files are
  unpacked in the browser without their pictures, with a size cap against zip bombs.
- **AI cost:** monthly quotas, a burst limit of 3 generations per 10 minutes, a global daily cap,
  and a per-user database lock so parallel requests can't both take the last slot. Photos,
  scanned pages and minutes of recordings and videos have a monthly limit per plan and a daily one
  for everyone, and guests can't use them. The server measures each piece of sound and each video
  itself.
- **Guest trial:** guests can't open account pages or actions (courses, billing, settings,
  sharing) and can't change an email, password or profile. Each guest gets 3 quizzes in total, all
  guests together 5 per day (part of the daily cap), documents are cut at 50,000 characters, and an
  IP address can start 3 guest sessions per hour. Guests are deleted after 7 days.
- **Shared quizzes:** a link holds 24 random bytes, not the quiz id; a link that was turned off is
  a 404; exams can't be shared; shared pages aren't indexed.
- **Cleanup:** the guest cleanup route runs only with `CRON_SECRET` as a Bearer token (compared in
  constant time) and answers 401 without it.

</details>

## Tests and CI

583 tests pass on `main`. Every page also gets a Lighthouse score of 99 or more in each category.

| Level      | Tool       | Tests | Covers                                                                                                                                                                                              |
| ---------- | ---------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Unit       | Vitest     | 306   | Validation schemas, reading files, scoring, mastery, answer sources, review queue boxes, exam and review selection, model routing, error mapping, Stripe webhook, demo figures, logs, admin access  |
| Database   | Vitest     | 218   | Real Postgres: quotas under parallel requests, scan, recording and video limits, courses, attempts, stats, mastery, review queue, billing, auth rules, sharing, guests, demo seed, admin figures    |
| End-to-end | Playwright | 59    | Sign-up and sign-in, course and quiz flows, uploads of every file type, YouTube links, sample quiz, sharing, saving a copy, guest trial, live demo and tour, review queue, landing page, admin page |

The end-to-end tests run against a production build on their own database. Quiz generation is
mocked and the Gemini and Stripe keys are invalid, so a test can't cost money.

**GitHub Actions** runs on every pull request and on merges into `develop` and `main`:

| Workflow | Job          | What it does                                                                                                      |
| -------- | ------------ | ----------------------------------------------------------------------------------------------------------------- |
| CI       | `check`      | Lint, format check, typecheck, unused-code check (knip), unit tests, migrations, database tests, production build |
| CI       | `e2e`        | Playwright tests against a production build and Postgres 17                                                       |
| CI       | `lighthouse` | Lighthouse on four public pages, on a phone and a desktop                                                         |
| CI       | `helm`       | `helm lint --strict` and `helm template` for the chart                                                            |
| Docker   | `build-scan` | Builds both images and scans them with Trivy (pull requests and pushes to `develop` and `main`)                   |

## Monitoring

- **Uptime:** UptimeRobot calls `/api/health` every 5 minutes.
- **Logs:** the server writes each event as one JSON line (`src/server/log.ts`), so the Vercel logs
  and `kubectl logs` can be searched by field. `generation.finished` has the status, time, model
  calls and tokens of every generation; `generation.model_failed` and `generation.model_unusable`
  name each model call that gave no usable quiz. Stripe webhooks (`stripe.subscription_changed`,
  `stripe.webhook_rejected`), the guest cleanup and failed database pings are logged too, and
  `src/instrumentation.ts` logs every error a page, route or Server Action throws as
  `request.failed`, with its route and the digest the error page shows. No emails, passwords or
  document text are logged.
- **Admin page:** `/admin` sums up the last 30 days of quiz generation: success rate, median and
  95th percentile time, how often the fallback model was needed, why generations failed, runs per
  day, tokens per model, today's share of the daily cap and the number of users. It reads the
  `quiz_generations` table, not the logs. Only accounts listed in `ADMIN_EMAILS` can open it;
  everyone else gets a 404.

![The admin page with 14 days of made-up runs in a local database](docs/screenshots/admin.png)

## Deployment

Production runs on **Vercel and Supabase**: `main` is the live site, and new work goes through pull
requests into `develop`. The same app is also packaged as container images and deployed with
GitOps to a local Kubernetes cluster (kind).

```mermaid
flowchart LR
  PR[Pull request] --> GH[GitHub]
  GH -->|every PR and merge| CI[CI: lint, types, tests, build, helm lint]
  GH -->|PR: build + Trivy scan| DW[Docker workflow]
  DW -->|merge into develop or main| GHCR[(GHCR images)]
  GH -->|main| Vercel[Vercel production] --> Supabase[(Supabase Postgres)]
  subgraph kind[Local cluster: kind]
    Argo[Argo CD] -->|PreSync| Job[Migrations Job]
    Argo --> App[App Deployment]
    Argo --> Cron[Guest cleanup CronJob]
    Cron -->|daily, Bearer CRON_SECRET| App
    Argo --> PG[(Postgres)]
    Argo --> SS[SealedSecret]
    SS -->|Sealed Secrets controller decrypts| Secret[App Secret]
    Secret --> App
    Job --> PG
    App --> PG
  end
  GH -->|deploy/ on develop| Argo
  GHCR -->|images| App
  GHCR -->|images| Job
```

## Source code

The source code is in a private repository and is not shared, copied or handed out. If you are
hiring and want to see how it is written, I'm happy to show it: we can go through the code together
in a call, on a shared screen.

- Book a call: [cal.com/ziad-alghawi/intro](https://cal.com/ziad-alghawi/intro)
- Or send me a message on [LinkedIn](https://www.linkedin.com/in/ziad-alghawi)

## Author

Built by **Ziad Alghawi**: [Portfolio](https://ziadalghawi.com) ·
[LinkedIn](https://www.linkedin.com/in/ziad-alghawi) · [GitHub](https://github.com/Ziad-Alghawi)

## License

Copyright (c) 2024-2026 Ziad Alghawi. All rights reserved. The text, screenshots and videos in this
repository may not be reused without permission. See [LICENSE](LICENSE).
