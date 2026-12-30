# minikAdimlar – Backend

Backend of **Minik Adımlar**, a baby care tracking app where parents log their baby's feeding, sleep, growth, diapers, health records and first moments in one place. The app was published on the **App Store** and **Google Play**.

Built as a team project at **Juniors Center** (Oct – Dec 2026). The project concluded in December 2026, and the code is shared here with Juniors Center's permission. No user data is included in this repository.

> I worked on the backend: bug fixing, production deployments, error handling and building the in-app chatbot from scratch. The rest of the backend was built together with the team.

---

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Java 24 |
| Framework | Spring Boot 3.5 (Web, Security, Data JPA, Validation, Mail) |
| Database | PostgreSQL, Flyway migrations |
| Auth | JWT (access + refresh tokens), email verification |
| Storage | Supabase Storage (photo uploads) |
| Notifications | OneSignal (push), in-app notifications with a scheduler |
| API docs | Swagger / OpenAPI |
| Deployment | Linux VPS, systemd |

---

## Features

- **Auth:** register, email verification, login, refresh token, forgot/reset/change password, delete account
- **Baby profiles:** with photo upload
- **Tracking modules:** sleep (start/stop or manual), nutrition (bottle and breastfeeding), growth (height, weight, head circumference), diapers, health records
- **First moments:** milestone entries with photos
- **Content & reading list:** articles filtered by audience, search
- **Events & calendar:** appointments, reminders, daily summary
- **Recap:** 3-month / N-month summaries per baby
- **Notifications:** push (OneSignal) and in-app notifications
- **Chatbot:** knowledge-base search assistant (see below)

---

## My Contributions

### 1. Bug fixes in tracking modules
Tested the sleep, nutrition, growth and diaper modules with real user scenarios in Swagger. Fixed the bugs I found and deployed the fixes to production.

### 2. Error handling (404 / 405)
**Problem:** requests to non-existent endpoints returned `500 Internal Server Error`.
**Fix:** added handlers for `NoResourceFoundException` → **404** and `HttpRequestMethodNotSupportedException` → **405** in `GlobalExceptionHandler`. They are placed before the generic exception handler.

Verified in production:

| Request | Before | After |
| --- | --- | --- |
| Non-existent endpoint, no token | 401 | 401 ✅ |
| Non-existent endpoint, with token | 500 ❌ | 404 ✅ |
| Wrong HTTP method | 500 ❌ | 405 ✅ |

### 3. Email verification in production
Diagnosed why verification codes were not being sent in production (the feature flag was off). Enabled it and tested the full register → code → verify flow.

### 4. Deployment
Deployed backend updates to a Linux VPS (git → Maven build → systemd restart, with jar backups for rollback). Wrote a deployment guide for the team.

### 5. Chatbot (knowledge-base search, no AI)
Built a chatbot that answers parents' questions from an approved knowledge base, using **PostgreSQL full-text search** (`turkish` dictionary). No external AI service, so it has no cost and sends no user data to third parties.

**How it works**
- Each entry has a weighted `search_vector`: question and keywords at weight **A**, answer at weight **B**.
- A result must match at least one weight-A term, which cuts unrelated matches.
- Results below **30% of the top score** are dropped.
- Stop words and very common prefixes (like "bebe", "çocu") are filtered out of the query.

**Safety rules**
- **Emergency** words → the user is told to call 112 right away; no search is run.
- **Health and nutrition** questions → standard redirect to a doctor (out of scope by design), unless the question is about how to use the app.
- Unanswered questions are logged so content can be improved. Health and emergency questions are **never logged** (privacy / KVKK).

**Response statuses:** `OK`, `EMERGENCY`, `OUT_OF_SCOPE`, `NO_RESULT`

**Admin features (ROLE_ADMIN)**
- Add, edit and delete knowledge entries
- Approval workflow: every entry stores who approved it and when. Editing an entry resets approval, and nothing is approved automatically.
- Unanswered questions list and "was this helpful?" feedback summary

**Test results** (50-question test set):

| Version | Top-1 accuracy |
| --- | --- |
| First version | 69% |
| After weighting, stop words and score filter | **95%** |

All four statuses were tested with sample questions: emergency, out-of-scope, no result and normal answers.

---

## API Overview

Base URL (local): `http://localhost:8080`
Auth header: `Authorization: Bearer <accessToken>`
Full interactive docs: `http://localhost:8080/swagger-ui/index.html`

| Module | Base path |
| --- | --- |
| Auth | `/api/auth` |
| Users | `/api/users` |
| Baby | `/api/baby` |
| Sleep | `/api/sleep-tracking` |
| Nutrition | `/api/nutrition-tracking` |
| Growth | `/api/growth-tracking` |
| Diaper | `/api/diaper-tracking` |
| Health | `/api/health-tracking` |
| First moments | `/api/first-moments` |
| Content & reading list | `/api/content`, `/api/reading-list` |
| Events & calendar | `/api/events`, `/api/calendar` |
| Recap | `/api/recap` |
| Notifications | `/api/notifications` |
| Chatbot | `/api/chatbot` |

**Chatbot endpoints**

| Method | Path | Access |
| --- | --- | --- |
| GET | `/api/chatbot/search?q=...` | User |
| POST | `/api/chatbot/feedback` | User |
| POST | `/api/chatbot/knowledge` | Admin |
| GET | `/api/chatbot/unanswered` | Admin |
| GET | `/api/chatbot/feedback/summary` | Admin |
| GET | `/api/chatbot/admin/knowledge?approved=` | Admin |
| PATCH | `/api/chatbot/admin/knowledge/{id}/approval` | Admin |
| PUT / DELETE | `/api/chatbot/admin/knowledge/{id}` | Admin |

**Error format:** Problem Details (`title`, `detail`, `status`, `type`) for 400, 401, 403, 404, 405 and 500.

---

## Running Locally

**Requirements:** Java 24, Maven, PostgreSQL

1. Create a PostgreSQL database.
2. Set the environment variables (no secrets are stored in the code):

| Variable | Description |
| --- | --- |
| `SUPABASE_DB_URL`, `SUPABASE_DB_USER`, `SUPABASE_DB_PASSWORD` | Database connection |
| `JWT_SECRET` | Secret used to sign JWTs |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP account for verification emails |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET` | Photo storage |
| `ONESIGNAL_APP_ID`, `ONESIGNAL_REST_API_KEY` | Push notifications (optional) |

3. Run:
```bash
mvn spring-boot:run
```
Flyway creates the tables on startup. Then open Swagger, register a user and log in to get a token.

---

## Team

Built by the Minik Adımlar team at **Juniors Center**: backend, mobile, design, testing and content. Thanks to everyone who worked on it 💜

**Beyzanur Altındal** · [LinkedIn](https://linkedin.com/in/beyzanur-altındal-9b8653223) · [GitHub](https://github.com/beyzanur314)
