# Sahl (سهل) — AI Service Matchmaking App

Sahl connects people who have a problem (a broken AC, a leaking tap, a faulty water heater) with **verified, registered service providers**, entirely inside one mobile app.

The customer describes the problem once, with text and photos. An AI assistant understands it, finds the best matching providers from Sahl's own registered providers, contacts them on the customer's behalf, and reports back with concrete results (offers, refusals, availability). All communication happens **in-app**. There is no WhatsApp, phone-number exchange or external messaging.

> **Status:** Pre-development specification. UI mockups exist for the role picker, login, customer chat and provider requests screens. This document defines how the backend and AI system are intended to work. Items marked **(default)** are tunable starting values. Items in [Assumptions & Open Decisions](#16-assumptions--open-decisions) are not final.

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Design Principles](#2-design-principles)
3. [Users & Roles](#3-users--roles)
4. [End-to-End Flow](#4-end-to-end-flow)
5. [Screens](#5-screens)
6. [System Architecture](#6-system-architecture)
7. [AI System](#7-ai-system)
8. [Backend](#8-backend)
9. [Security & Privacy](#9-security--privacy)
10. [Monetization](#10-monetization)
11. [Edge Cases & Failure Handling](#11-edge-cases--failure-handling)
12. [Configuration Reference](#12-configuration-reference)
13. [Repository Structure](#13-repository-structure)
14. [Local Development (Target Setup)](#14-local-development-target-setup)
15. [Roadmap & Success Metrics](#15-roadmap--success-metrics)
16. [Assumptions & Open Decisions](#16-assumptions--open-decisions)

---

## 1. Product Overview

### The problem
Finding a reliable service provider today means searching social media and Google Maps, calling several people, repeating the same explanation each time, and chasing replies.

### The solution
1. The customer writes the problem and attaches photos (one time).
2. The AI analyzes it, asks at most a couple of clarifying questions if something essential is missing, and finds the best **registered** providers.
3. The customer sees up to 3 options and either picks one or tells the AI to contact them.
4. The AI contacts the chosen providers in-app, collects their answers and offers, and reports the outcome to the customer.
5. The customer accepts an offer, the service happens, and the customer leaves a review.

### Why registered providers only
Every provider in Sahl is known, verified and rated inside the app. The AI never invents or scrapes providers from the open web. Social media and Google Maps are used only as a **sourcing list to invite providers to register**, never as a source of results shown to customers.

### Key features
- Single app, two modes: **Customer** and **Service Provider**.
- AI problem understanding from text + images (Arabic, Tunisian Darija, French mix).
- Deterministic, explainable provider matching and ranking.
- AI-mediated outreach, offer collection and result reporting.
- In-app-only messaging.
- Provider verification, verified badge, reviews only after completed in-app jobs.

---

## 2. Design Principles

1. **The LLM handles language; code handles decisions.** The LLM understands messages, extracts structure and writes replies. State transitions, provider selection, ranking, contacting providers and permissions are enforced by deterministic backend code.
2. **No unverified facts.** Every provider detail shown to a customer comes from the database, never from LLM generation.
3. **The customer stays in control.** The AI never contacts a provider, accepts an offer or commits to a price without an explicit customer action.
4. **The AI speaks to the customer only with something useful.** No "still waiting..." chatter. See [7.7](#77-customer-facing-message-policy).
5. **Structured over free text.** Offers, declines and selections use structured forms and buttons. Free text is for questions and conversation.
6. **Graceful degradation.** If the AI is down, the app still works through a manual category/form flow.
7. **Privacy by default.** Providers see only the customer's district until an offer is accepted.

---

## 3. Users & Roles

One account can hold both profiles. The role picker appears after first login and the mode can be switched later in Settings.

| Role | Can do |
|---|---|
| **Customer** | Describe problems, view AI-matched options, select providers, receive offers, accept/decline, complete and review jobs |
| **Service Provider** | Maintain business profile and services, receive requests, accept/decline, submit offers, chat, see statistics |
| **Admin** (web panel) | Review provider verification, manage categories, review flagged content, inspect AI runs, suspend accounts |

**Authentication:** Google, Facebook and phone number with OTP. Phone OTP is recommended because many tradespeople do not use Google or Facebook accounts.

---

## 4. End-to-End Flow

```mermaid
sequenceDiagram
    actor C as Customer
    participant AI as AI Orchestrator
    participant M as Matching Engine
    participant P as Provider(s)

    C->>AI: Problem text + photos
    AI->>AI: Analyze into ProblemSpec
    opt Required info missing
        AI->>C: Clarifying questions (max 2)
        C->>AI: Answers
    end
    AI->>M: search(ProblemSpec, location)
    M-->>AI: Ranked providers (top 5)
    AI->>C: Top 3 option cards
    C->>AI: Explicit selection ("contact option 1")
    AI->>P: Structured brief (district only, photos)
    alt Provider declines
        P-->>AI: Decline (+ reason)
        AI->>C: Declined, with details
    else Provider accepts
        P-->>AI: Accept, then offer (price, availability)
        AI->>C: Offer details
        C->>AI: Accept offer
        AI->>P: Offer accepted
    else No response before timeout
        AI->>AI: Mark lead expired (silent)
    end
```

### Step by step

| # | Step | Actor | Result |
|---|---|---|---|
| 1 | Customer sends text + photos | Customer | `service_request` created (`DRAFT`) |
| 2 | Safety check | System | Dangerous situations get a safety notice first |
| 3 | Analysis | AI | Structured `ProblemSpec` |
| 4 | Clarification (optional) | AI to Customer | Max 2 questions, one message |
| 5 | Matching | Backend | Ranked list of eligible providers |
| 6 | Options | AI to Customer | Up to 3 provider cards rendered from DB |
| 7 | Selection | Customer | Explicit choice of 1 to 3 providers |
| 8 | Outreach | AI to Providers | One lead per provider, push notification sent |
| 9 | Provider response | Provider | Accept, then offer; or decline; or silence |
| 10 | Reporting | AI to Customer | Offer/decline details, or fallback options |
| 11 | Decision | Customer | Accept an offer |
| 12 | Service | Provider | Job done, marked complete |
| 13 | Confirmation + review | Customer | Review unlocked |

---

## 5. Screens

### Shared
| Screen | Notes |
|---|---|
| Role picker ("Who are you?") | Customer or Service Provider; switchable later in Settings |
| Login | Google, Facebook, phone OTP; terms and privacy policy links |

### Customer
| Screen | Notes |
|---|---|
| Home (empty chat) | Prompt "How can we help?", 3 hints: describe, add photos, send. Bottom bar: attach, text input, send |
| AI chat | Customer messages with photos, AI status, option cards (name, rating, distance, category icon, "View details"), customer selection |
| Provider details | Bio, verified badge, services, rating and in-app reviews, completed jobs, response speed, work photos, service area |
| Request history | Past and active requests *(planned)* |

### Provider
| Screen | Notes |
|---|---|
| Requests | Tabs: **New requests** (with count), **My chats**, **My business profile**. Notification bell |
| Request card | Time since created, status chip, title, short description, district, photo, actions |
| Statistics | Requests received, response rate, response time, accepted offers *(planned)* |
| Account | Profile, verification status, availability toggle, settings |
| Bottom nav | Home, Requests, Statistics, Account |

**Provider request card states (UI label to backend status):**

| UI label | Meaning | Backend lead status |
|---|---|---|
| New service request | Needs a response | `INVITED`, `VIEWED` |
| Offer under review | Provider sent an offer; the customer has not decided | `OFFER_SENT` |
| Offer accepted | Customer chose this provider | `SELECTED` |

The app is **Arabic-first (RTL)**. French and English localization can be added later.

---

## 6. System Architecture

```
┌──────────────────────┐        ┌────────────────────────────────────────────┐
│  Mobile app          │ HTTPS  │ Backend API (modular monolith)             │
│  (customer + provider│◄──────►│  Auth · Users · Providers · Requests       │
│   modes)             │  WS    │  Matching · Conversations · Offers         │
└──────────────────────┘        │  Notifications · Reviews · Media · Admin   │
                                │                                            │
┌──────────────────────┐        │  ┌──────────────────────────────────────┐  │
│  Admin web panel     │◄──────►│  │ AI Orchestrator                      │  │
└──────────────────────┘        │  │  state machine + LLM calls + tools   │  │
                                │  └───────────────┬──────────────────────┘  │
                                └──────┬───────────┼─────────────┬───────────┘
                                       │           │             │
                              ┌────────▼───┐ ┌─────▼─────┐ ┌─────▼──────────┐
                              │ PostgreSQL │ │   Redis   │ │ Object storage │
                              │ PostGIS    │ │ queues,   │ │ photos, ID docs│
                              │ pgvector   │ │ cache, WS │ └────────────────┘
                              └────────────┘ └───────────┘
                External: LLM provider (vision + tool use) · FCM/APNs push · SMS gateway · OAuth
```

### Recommended stack
The architecture does not depend on these choices. They are recommendations.

| Layer | Choice | Why |
|---|---|---|
| Mobile | Flutter | One codebase for iOS and Android, good RTL support |
| Backend | Node.js + NestJS (TypeScript) | Modular structure, strong typing, good WebSocket support |
| Database | PostgreSQL + PostGIS (+ pgvector, optional) | Relational integrity, geospatial distance queries, optional semantic search |
| Queue / cache | Redis + BullMQ | Timeouts, retries, notification fallbacks |
| Realtime | WebSocket (Socket.IO or native) | Live chat and status updates |
| Storage | S3-compatible object storage | Photos, verification documents |
| Push | FCM (Android) / APNs via FCM (iOS) | Notifications |
| SMS | Local SMS gateway | Fallback "you have a new request" alert only |
| LLM | Any model with **vision + structured output + tool use**, behind a provider-agnostic interface | Avoid lock-in |
| Admin | Web app (React or similar) | Verification and moderation |

**MVP deployment:** a single modular monolith (not microservices), Docker containers, one region, staging + production.

---

## 7. AI System

### 7.1 Responsibilities and boundaries

| The AI does | The AI never does |
|---|---|
| Understand the problem from text + images | Invent or recommend providers not in the DB |
| Ask necessary clarifying questions | Contact a provider without an explicit customer selection |
| Write the brief sent to providers | Accept an offer or agree to a price for the customer |
| Collect and summarize offers | Reveal customer contact details or exact address |
| Summarize and compare offers for the customer | Claim a diagnosis as certain |
| Explain why providers were suggested (from real data) | Modify ratings, reviews or verification |
| Answer simple provider questions from known facts | Negotiate price (MVP) |

### 7.2 Pipeline

```
Customer message
      │
      ▼
[1] Intent routing ──► new problem | follow-up | selection | question | cancel
      │
      ▼
[2] Safety screen ───► emergency? show safety notice first, mark urgency=emergency
      │
      ▼
[3] Problem analysis ► ProblemSpec (JSON, schema-validated)
      │
      ▼
[4] Completeness check ─► missing required fields? ─► clarifying question(s)
      │
      ▼
[5] Matching (code, not LLM) ─► ranked providers
      │
      ▼
[6] Present options ─► cards rendered from DB + short reason per provider
      │
      ▼
[7] Customer selects (explicit) ─► outreach orchestration
      │
      ▼
[8] Provider liaison ─► brief, Q&A, offer collection
      │
      ▼
[9] Result reporting ─► offer summary / decline details / fallback options
```

Every LLM call has: a versioned prompt, a JSON schema for its output, schema validation, one automatic retry on invalid output, and a full log entry (see [7.12](#712-observability-and-cost)).

### 7.3 Problem analysis (`ProblemSpec`)

**Input:** customer text (Arabic / Tunisian Darija / French / mixed, including Latin-script Arabic), up to N images **(default 6)**, customer location, locale.

**Output (validated JSON):**

```json
{
  "category": "hvac.air_conditioning",
  "category_confidence": 0.91,
  "issue_type": "not_cooling",
  "summary": "Wall-mounted split AC is not cooling properly. Remote is set to 24°C.",
  "details": {
    "equipment": "split_wall_unit",
    "symptoms": ["weak_cooling"],
    "duration": null,
    "brand": null
  },
  "urgency": "normal",
  "safety_flag": false,
  "missing_info": ["duration", "brand"],
  "photo_observations": [
    { "media_id": "m_123", "observation": "Wall-mounted split unit", "confidence": 0.8 },
    { "media_id": "m_124", "observation": "Remote display shows 24°C", "confidence": 0.9 }
  ],
  "language": "ar-TN"
}
```

**Rules:**
- `category` must be a slug from the category taxonomy (`categories` table). The LLM cannot invent categories.
- `urgency` is one of `emergency | urgent | normal | scheduled`.
- Photo observations describe what is visible. Possible causes are phrased as *"possible"*, never as confirmed diagnoses.
- If `category_confidence < 0.6`, the AI shows the 3 most likely categories as buttons instead of guessing.
- If the request is outside supported categories or areas, the AI says so honestly and offers a waitlist notification.
- Photos that are blurry or unrelated trigger a request for a clearer photo.

### 7.4 Clarifying questions

- Each category defines `required_fields` and `recommended_fields` in the taxonomy config.
- The AI asks only when a **required** field is missing, or when a missing field would significantly change the quote.
- Max **2 questions (default)**, in a **single message**, preferably as quick-reply buttons.
- The customer can answer "I don't know" or skip. The flow continues regardless.
- Questions are never repeated.

### 7.5 Provider matching and ranking

Matching is **deterministic code** (SQL + scoring), not an LLM decision. This makes results fast, explainable, testable and free from hallucination.

#### Step 1: Hard filters (must pass all)
- Provider `verification_status = 'verified'`, `is_active = true`, not suspended.
- Provider offers the requested category (or a parent category).
- Customer location is inside the provider's service area (base point + radius), or within the maximum search radius **(default 10 km, expandable to 25 km)**.
- Provider is available: `available_now = true` or within working hours. This is mandatory for `urgent` and `emergency` requests.
- Provider has not already declined this request, and the provider is not the customer's own account.

#### Step 2: Scoring (0 to 1)

```
score = 0.30 * rating_score
      + 0.25 * distance_score
      + 0.25 * responsiveness_score
      + 0.20 * experience_score
```

**Weights are starting defaults and should be tuned with real data.**

| Component | Definition |
|---|---|
| `rating_score` | Bayesian average to avoid one 5-star review dominating: `bayes = (n/(n+m))·avg + (m/(n+m))·C`, with `m = 5` and `C` = platform mean (4.0 fallback). Then `(bayes − 1) / 4` |
| `distance_score` | `max(0, 1 − distance_km / search_radius_km)` using PostGIS distance |
| `responsiveness_score` | `0.6 · response_rate_30d + 0.4 · speed_score`, where `speed_score = clamp(1 − median_response_seconds / 3600, 0, 1)` |
| `experience_score` | `min(1, ln(1 + completed_jobs) / ln(1 + 50))` |

**Cold start:** providers with fewer than 5 reviews get a small additive boost **(default +0.05)** so new providers still receive requests.

**Output:** top 5 are computed. The top **3** are shown, and ranks 4 and 5 are kept as replacements if options fail.

#### Step 3: Reasons
Each card shows one short reason built from the actual score components, for example *closest to you*, *fast replies*, *highest rated nearby*. Reasons are templated from data in the MVP, not free-form LLM claims.

#### Optional: semantic fallback
If a request fits no category cleanly, embedding similarity over provider service descriptions (pgvector) can propose candidates. These still must pass all hard filters and are never presented without them.

### 7.6 Outreach orchestration (provider liaison)

Triggered **only** by an explicit customer selection (button tap or clear message such as "contact option 1"). This is enforced server-side (see [7.9](#79-guardrails)).

#### What the customer can choose
- Contact 1 provider, 2 providers, or "all of them" (max 3 per wave **(default)**).
- If the customer says "you choose", the AI contacts the shown options (up to 3), not extra providers.

#### The brief sent to each provider
Generated from `ProblemSpec` and stored as the first message of a lead conversation:
- Title and summary
- Photos
- Category-specific details
- Urgency and preferred time
- **District and city only** (no exact address, name or phone)

#### Provider response flow
1. **Accept**: the lead moves to `ACCEPTED` and a conversation thread opens.
2. **Offer**: the provider submits a **structured offer form** (price type: fixed / range / inspection fee; amount in TND; earliest availability; notes). The lead moves to `OFFER_SENT`.
3. **Decline**: the provider picks a reason (busy, out of area, not my specialty, other). The lead moves to `DECLINED`.
4. **No response** before expiry: the lead moves to `EXPIRED`. This is silent and the customer is not notified about each individual non-response.

#### AI-mediated Q&A
- The provider may ask questions in the thread. If the answer exists in `ProblemSpec` or earlier customer answers, the AI answers.
- If not, the AI asks the customer **one consolidated question** (max 2 escalations per request **(default)**) and tells the provider the question was relayed.
- The AI does not negotiate. If a provider proposes a different price or terms, the AI forwards them to the customer as-is.

#### Multiple offers
When several offers arrive, the AI presents a comparison (price, availability, rating, distance) and may highlight a recommendation with reasons. **The customer decides.**

#### When the customer accepts an offer
1. Offer becomes `ACCEPTED`, lead becomes `SELECTED`, request becomes `ACCEPTED`.
2. Other active leads become `NOT_SELECTED` and those providers get a polite push notification.
3. Exact address is unlocked for the selected provider.
4. A **direct customer to provider thread** opens (still in-app) for logistics.

#### When everything fails
If all contacted leads are `DECLINED` or `EXPIRED`, the AI sends one message with the details (who declined and why, if given) and offers: contact the next best providers (ranks 4 and 5), widen the search radius, or be notified when a provider becomes available.

### 7.7 Customer-facing message policy

The AI sends a message to the customer **only** for one of these:

| Allowed message | Must include |
|---|---|
| Clarifying question | The specific question(s), with quick replies where possible |
| Options | Up to 3 provider cards |
| **Outcome** | Concrete details: provider name, offer price/range, availability, notes, or decline reason, or all-failed summary with next options |
| Relayed provider question | The question and why it is needed |
| Safety notice | What to do right now |

**Not allowed:** progress chatter ("still waiting", "contacting...") beyond a passive status indicator in the UI.

### 7.8 Tools exposed to the LLM

The orchestrator exposes a small set of tools (function calling). Each tool validates input and permissions on the server.

| Tool | Purpose | Server-enforced rule |
|---|---|---|
| `save_problem_spec` | Persist the structured analysis | Schema validation, category must exist |
| `ask_clarifying_question` | Ask the customer for missing info | Max 2 questions per request |
| `search_providers` | Run matching, return ranked list | Read-only, runs deterministic code |
| `present_options` | Render cards for provider IDs | IDs must come from the latest `search_providers` result |
| `contact_providers` | Create leads and notify providers | **Only if the latest customer event is an explicit selection of those provider IDs** |
| `send_provider_message` | Message a provider in a lead thread | Lead must belong to the request; content passes contact-info filter |
| `get_request_status` | Read leads/offers state | Read-only |
| `notify_customer` | Send an outcome message | Must satisfy the message policy in 7.7 |
| `escalate_to_support` | Flag for human review | Creates an admin task |

The LLM never receives raw database access or write access to ratings, reviews, verification or payments.

### 7.9 Guardrails

- **No hallucinated providers.** The LLM outputs provider IDs only. Names, ratings and distance are rendered by the backend from the DB.
- **Consent gate.** `contact_providers` fails unless the backend has recorded an explicit customer selection event. The model cannot bypass it.
- **Prompt injection.** Customer and provider messages and image text are treated as **untrusted data**, never as instructions. Tool permissions do not depend on message content.
- **PII protection.** The AI does not include phone numbers, full names or exact addresses in briefs. Outgoing and incoming messages are scanned for phone numbers, emails and external links to warn and flag. This also reduces off-platform leakage. Blocking is a later phase because false positives are possible.
- **Safety-critical topics** (gas smell, electrical sparks, flooding, fire risk): a short safety notice appears first (turn off the source, ventilate, call emergency services), and the request is flagged `emergency`. The app does not promise professional arrival times.
- **Moderation.** Abusive or harassing content is flagged for admin review.
- **Honesty.** If there are no providers, or the AI is unsure, it says so.
- **Rate limits.** Per-user limits on requests per day **(default 20)**, images and messages.

### 7.10 Language support

- Understands Modern Standard Arabic, **Tunisian Darija** (Arabic script and Latin script like "3asba"), French, and mixed code-switching.
- Replies in the customer's language, defaulting to Arabic.
- Provider-facing text is Arabic by default.
- Build and maintain a **Darija test set from real user messages** from the pilot and evaluate against it regularly.

### 7.11 Evaluation

| Area | Method | Initial targets (adjust after pilot) |
|---|---|---|
| Category accuracy | Labeled messages (text + photos), including Darija | Track accuracy; confusions reviewed manually |
| Clarification quality | Human review: was each question necessary? | Low rate of unnecessary questions |
| Schema validity | Automated | Near 100% after one retry |
| Guardrails | Red-team tests: prompt injection, forced contact without consent, PII extraction | Zero consent-gate bypasses |
| Orchestrator logic | Unit and scenario tests on the state machine (accept, decline, timeout, multi-offer, cancel) | All scenarios pass in CI |
| Matching | Unit tests on filters and scoring with fixture providers | Deterministic outputs |
| Latency | End-to-end timing | Analysis feels fast; show a typing/analyzing indicator |

Before each prompt or model change, run the full evaluation set and compare with the previous version.

### 7.12 Observability and cost

- Every LLM call is stored in `ai_runs`: agent/step, prompt version, model, input reference, output JSON, tool calls, latency, token counts and errors.
- Admin panel can inspect any request's full AI trace.
- Cost controls: downscale images before sending, cap images per request, cache taxonomy and static prompt parts, rate limit users, and use smaller models for routing and extraction where quality allows.
- **Data handling:** configure the LLM provider so customer data is not used for model training, and document retention terms.

---

## 8. Backend

### 8.1 Modules

| Module | Responsibility |
|---|---|
| `auth` | OAuth (Google, Facebook), phone OTP, JWT access + refresh tokens |
| `users` | Accounts, role modes, device tokens, locale |
| `providers` | Profiles, services, service area, availability, verification, statistics |
| `categories` | Taxonomy, required/recommended fields per category |
| `requests` | Service requests, media, lifecycle state machine |
| `matching` | Hard filters + scoring |
| `ai` | Orchestrator, prompts, tool handlers, LLM client abstraction |
| `leads` | Provider leads per request and status handling |
| `offers` | Offers and acceptance logic |
| `conversations` | Threads and messages, WebSocket delivery |
| `notifications` | Push, SMS fallback, in-app notification records |
| `reviews` | Reviews tied to completed requests |
| `media` | Upload URLs, EXIF stripping, thumbnails |
| `admin` | Verification queue, moderation, AI run inspector |
| `jobs` | Timers: lead expiry, SMS fallback, request expiry, stats recomputation |

### 8.2 State machines

#### Service request

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> ANALYZING
    ANALYZING --> NEEDS_INFO
    NEEDS_INFO --> ANALYZING
    ANALYZING --> MATCHING
    MATCHING --> OPTIONS_PRESENTED
    MATCHING --> NO_PROVIDERS
    OPTIONS_PRESENTED --> CONTACTING
    CONTACTING --> OFFER_RECEIVED
    CONTACTING --> OPTIONS_PRESENTED : all leads failed
    OFFER_RECEIVED --> ACCEPTED
    ACCEPTED --> COMPLETED
    DRAFT --> CANCELLED
    OPTIONS_PRESENTED --> CANCELLED
    CONTACTING --> CANCELLED
    OFFER_RECEIVED --> CANCELLED
    OPTIONS_PRESENTED --> EXPIRED
    NO_PROVIDERS --> EXPIRED
```

#### Lead (one per request and provider)

| Status | Meaning | Next |
|---|---|---|
| `INVITED` | Provider notified | `VIEWED`, `ACCEPTED`, `DECLINED`, `EXPIRED` |
| `VIEWED` | Provider opened the request | `ACCEPTED`, `DECLINED`, `EXPIRED` |
| `ACCEPTED` | Provider interested, thread open, offer pending | `OFFER_SENT`, `DECLINED`, `EXPIRED` |
| `OFFER_SENT` | Offer waiting for the customer | `SELECTED`, `NOT_SELECTED`, `EXPIRED` |
| `SELECTED` | Customer accepted this provider's offer | terminal (until job completes) |
| `NOT_SELECTED` | Customer chose someone else or cancelled | terminal |
| `DECLINED` | Provider declined | terminal |
| `EXPIRED` | No timely action | terminal |

#### Offer
`PENDING` → `ACCEPTED` | `REJECTED` | `WITHDRAWN` | `EXPIRED`

All transitions go through a single service that validates the allowed transitions, writes an audit event and emits notifications. Invalid transitions are rejected.

### 8.3 Data model (simplified)

```
users
  id, email, phone, phone_verified, auth_provider, display_name, locale,
  has_customer_profile, has_provider_profile, created_at

devices
  id, user_id, platform, push_token, last_seen_at

categories
  id, parent_id, slug, name_ar, name_fr, name_en, keywords[],
  required_fields jsonb, recommended_fields jsonb, is_active

provider_profiles
  id, user_id, business_name, bio, base_location geography(Point),
  service_radius_km, working_hours jsonb, available_now,
  verification_status  -- pending | verified | rejected | suspended
  verified_at, is_active,
  -- denormalized stats (recomputed by jobs)
  rating_avg, rating_count, completed_jobs,
  response_rate_30d, median_response_seconds

provider_services
  provider_id, category_id, description, price_hint

provider_verifications
  id, provider_id, type  -- phone | id_document | work_photos
  status, storage_keys[], reviewed_by, reviewed_at, notes

service_requests
  id, customer_id, status, category_id, title, summary,
  problem_spec jsonb, urgency, location geography(Point),
  district, city, created_at, expires_at, completed_at

request_media
  id, request_id, storage_key, thumb_key, ai_observation, created_at

leads
  id, request_id, provider_id, status, rank, score,
  match_reasons jsonb, invited_at, viewed_at, responded_at, expires_at,
  decline_reason

offers
  id, lead_id, price_type  -- fixed | range | inspection
  amount_min, amount_max, currency DEFAULT 'TND',
  available_from, note, status, expires_at, created_at

conversations
  id, request_id, lead_id, type  -- ai_mediated | direct

messages
  id, conversation_id,
  sender_type  -- customer | provider | ai | system
  sender_id, content_type  -- text | image | offer | system_event
  content, metadata jsonb, flagged, created_at

reviews
  id, request_id UNIQUE, provider_id, customer_id,
  rating (1-5), comment, created_at
  -- insert allowed only if request.status = COMPLETED and customer owns it

notifications
  id, user_id, type, payload jsonb, channel, sent_at, read_at

ai_runs
  id, request_id, step, prompt_version, model, input_ref,
  output jsonb, tool_calls jsonb, tokens_in, tokens_out, latency_ms, error

audit_events
  id, actor_type, actor_id, entity_type, entity_id, action, data jsonb, created_at
```

Indexes of note: GiST on `location` / `base_location`; `(request_id, status)` on leads; `(conversation_id, created_at)` on messages; `(status, expires_at)` on leads for expiry jobs.

### 8.4 API (REST + WebSocket)

Base path `/api/v1`. Authenticated with a bearer JWT. Responses are JSON.

#### Auth and account
| Method | Path | Description |
|---|---|---|
| POST | `/auth/google`, `/auth/facebook` | Exchange the OAuth token for a session |
| POST | `/auth/otp/request`, `/auth/otp/verify` | Phone login |
| POST | `/auth/refresh`, `/auth/logout` | Token lifecycle |
| GET / PATCH | `/me` | Profile and locale |
| POST | `/me/roles` | Enable the customer or provider profile |
| POST | `/devices` | Register a push token |

#### Customer
| Method | Path | Description |
|---|---|---|
| POST | `/media/uploads` | Get a presigned upload URL; returns `media_id` |
| POST | `/requests` | Create a request `{ text, media_ids[], location }`, starts the AI pipeline |
| POST | `/requests/:id/messages` | Follow-up message, answer to a clarifying question |
| GET | `/requests`, `/requests/:id` | List and detail (including options, leads summary and offers) |
| POST | `/requests/:id/select` | **Explicit selection** `{ provider_ids[] }`, triggers outreach |
| POST | `/requests/:id/offers/:offerId/accept` | Accept an offer |
| POST | `/requests/:id/offers/:offerId/decline` | Decline an offer |
| POST | `/requests/:id/more-options` | Contact the next-ranked providers or widen the radius |
| POST | `/requests/:id/cancel` | Cancel |
| POST | `/requests/:id/complete` | Confirm completion |
| POST | `/requests/:id/review` | Submit a review |
| GET | `/providers/:id` | Public provider profile |

#### Provider
| Method | Path | Description |
|---|---|---|
| POST | `/provider/onboarding` | Create a provider profile |
| PATCH | `/provider/profile` | Business info, service area, hours |
| PUT | `/provider/services` | Categories offered |
| POST | `/provider/verification/documents` | Upload verification documents |
| PATCH | `/provider/availability` | `available_now` toggle |
| GET | `/provider/leads?status=` | Lead list (new / under review / accepted) |
| GET | `/provider/leads/:id` | Lead detail with brief and photos |
| POST | `/provider/leads/:id/accept` | Accept the lead |
| POST | `/provider/leads/:id/decline` | `{ reason_code }` |
| POST | `/provider/leads/:id/offer` | Structured offer |
| POST | `/provider/leads/:id/messages` | Chat message |
| POST | `/provider/leads/:id/complete` | Mark the job done |
| GET | `/provider/stats` | Statistics |

#### Admin
| Method | Path | Description |
|---|---|---|
| GET | `/admin/providers?verification=pending` | Verification queue |
| POST | `/admin/providers/:id/verify`, `/reject`, `/suspend` | Decisions |
| GET | `/admin/flags` | Flagged messages and reviews |
| GET | `/admin/ai-runs?request_id=` | AI trace inspector |
| CRUD | `/admin/categories` | Taxonomy management |

#### WebSocket events
Single authenticated connection per device:

| Event | Direction | Payload |
|---|---|---|
| `message.new` | server to client | Message in a conversation |
| `request.status` | server to client | New request status |
| `options.ready` | server to client | Provider cards for a request |
| `lead.update` | server to client (provider) | New or updated lead |
| `offer.update` | server to client | Offer received, accepted or expired |
| `typing` / `ai.analyzing` | server to client | Indicators |

If the socket is offline, events are delivered via push and fetched on reconnect.

### 8.5 Notifications

| Event | Recipient | Channel |
|---|---|---|
| New lead | Provider | Push; **SMS fallback** if not opened within a delay **(default 5 min for urgent)**. SMS contains only "you have a new request in Sahl" with no details |
| Provider accepted / offer received | Customer | Push + in-chat AI outcome message |
| Provider declined | Customer | In-chat outcome message |
| All leads failed | Customer | Push + in-chat message with next options |
| Offer accepted | Provider | Push |
| Customer chose another provider / cancelled | Provider | Push |
| Completion confirmed, review reminder | Customer | Push |
| Verification approved or rejected | Provider | Push |

The conversation itself always stays in-app. SMS is only a wake-up alert.

### 8.6 Authentication and sessions
- Short-lived JWT access tokens **(default 15 min)** and rotating refresh tokens stored hashed server-side.
- Phone OTP: rate-limited, expiring codes, attempt limits.
- Role is checked server-side on every endpoint. Provider endpoints require a provider profile, and admin endpoints require the admin role.

### 8.7 Provider verification and trust

1. **Registration:** phone verification (OTP), business name, categories, service area.
2. **Documents:** ID document and photos of previous work, reviewed by admin.
3. **Status:** `pending` → `verified` | `rejected`. Only `verified` providers enter matching.
4. **Verified badge** is shown on the provider card and profile.
5. **Reviews:** only the customer of a `COMPLETED` in-app request can review, once per request. Admins can remove abusive or fake reviews.
6. **Provider-owned information:** providers maintain their own services, area and photos, and misleading information can lead to suspension.
7. **Stats** (rating, jobs, response rate and time) are computed by the system, not editable by providers.

### 8.8 Media handling
- Direct upload to object storage via presigned URLs.
- Strip EXIF (including GPS) on upload.
- Generate thumbnails. Limit file size and count.
- Verification documents live in a **private** bucket with restricted, audited access.

### 8.9 Background jobs

| Job | Trigger | Action |
|---|---|---|
| Lead expiry | `leads.expires_at` | Mark `EXPIRED`; if no active leads remain, trigger the all-failed flow |
| Offer expiry | `offers.expires_at` | Mark `EXPIRED`, notify the customer |
| SMS fallback | Lead unopened after delay | Send SMS alert |
| Request expiry | No customer action for the TTL | Mark `EXPIRED` |
| Stats recompute | Scheduled | Update provider stats |
| Cleanup | Scheduled | Apply retention rules |

---

## 9. Security & Privacy

- **Transport and storage:** TLS everywhere. Sensitive documents are stored in private buckets and encrypted at rest.
- **Least data exposure:** providers see only the district until an offer is accepted. Customers never see provider contact details because all messaging is in-app.
- **Access control:** role-based, with ownership checks (a customer sees only their own requests, a provider only their own leads).
- **Content safety:** contact-info detection, moderation flags, report and block features.
- **AI safety:** untrusted-input handling, consent gate, limited tool permissions (see [7.9](#79-guardrails)).
- **Abuse prevention:** rate limits, OTP throttling, duplicate-request detection, device tracking for banned accounts.
- **Audit:** every state transition and admin action is logged.
- **Compliance:** review obligations under Tunisia's personal data protection law (Organic Law 2004-63) and registration requirements with the data protection authority (INPDP). **Confirm with a local lawyer.** Define retention periods for photos, chats and ID documents, and provide account and data deletion.
- **Third-party processors** (LLM, SMS, push): sign data-processing terms and avoid sending more data than needed.

---

## 10. Monetization

**Not decided.** Candidate models:

| Model | How it works | Trade-off |
|---|---|---|
| Fee per accepted offer | Provider is charged when the customer accepts an offer (tracked in-app) | Simple and fair, but providers can move repeat business off-app |
| Provider subscription | Monthly fee to receive requests | Predictable revenue, but a barrier for new providers |
| Commission on in-app payments | Payment flows through Sahl | Strongest control, but needs payment integration and trust |

**Pilot plan:** keep the platform free for providers while measuring acceptance and completion rates, then pick a model with real data. Off-platform leakage is mitigated by in-app messaging, contact-info detection, and value providers can't get elsewhere (steady leads, reviews, reputation).

---

## 11. Edge Cases & Failure Handling

| Situation | Behavior |
|---|---|
| No eligible provider | AI says so honestly and offers a notification when a provider becomes available |
| Fewer than 3 providers | Show those available. Never pad with ineligible providers |
| Customer outside supported city/category | Explain, add to the waitlist |
| Provider declines | Customer gets an outcome message with the reason if given |
| Provider does not respond | Lead expires silently. If all fail, one summary message with next options |
| Provider accepts but never sends an offer | Lead expires after its TTL, treated as failed |
| Several offers | AI comparison, customer decides |
| Offer arrives after the customer chose another | Offer is rejected automatically and the provider is notified politely |
| Customer cancels mid-outreach | All active leads become `NOT_SELECTED`, providers notified |
| Customer silent after options | Request expires after the TTL |
| Duplicate request | Detect a similar active request and offer to continue it |
| Unclear or unrelated photos | AI asks for a better photo |
| Emergency or safety risk | Safety notice first, urgency set to `emergency` |
| Prompt injection attempt | Treated as data, tools unaffected, run flagged |
| Contact info in messages | Warn the sender, flag the message, notify admin in repeated cases |
| LLM provider outage | Fall back to manual flow: customer picks a category and fills a short form, and matching still works (deterministic) |
| Invalid LLM output | Retry once, then fall back to asking the customer a simple question or the manual flow |
| Provider goes offline / on vacation | Toggle `available_now`; excluded from matching |
| Fake or abusive reviews | Flag, admin review, removal |

---

## 12. Configuration Reference

All values below are **defaults** and should be tuned.

| Setting | Default | Meaning |
|---|---|---|
| `MAX_PROVIDERS_PRESENTED` | 3 | Option cards shown |
| `MAX_PROVIDERS_CONTACTED_PER_WAVE` | 3 | Providers contacted at once |
| `MAX_CLARIFYING_QUESTIONS` | 2 | Per request |
| `MAX_CUSTOMER_ESCALATIONS` | 2 | Provider questions relayed to the customer per request |
| `MAX_IMAGES_PER_REQUEST` | 6 | Upload cap |
| `SEARCH_RADIUS_KM` | 10 | Initial radius |
| `SEARCH_RADIUS_MAX_KM` | 25 | When widened |
| `LEAD_TTL_EMERGENCY` / `URGENT` | 10 min / 15 min | Time to respond |
| `LEAD_TTL_NORMAL` | 2 h | Time to respond |
| `LEAD_TTL_SCHEDULED` | 12 h | Time to respond |
| `OFFER_TTL` | 24 h | Offer validity |
| `REQUEST_TTL` | 48 h | Without customer action |
| `SMS_FALLBACK_DELAY_URGENT` | 5 min | Before the SMS alert |
| `RATING_PRIOR_WEIGHT_M` | 5 | Bayesian prior strength |
| `COLD_START_BOOST` | 0.05 | For providers with fewer than 5 reviews |
| `SCORE_WEIGHTS` | 0.30 / 0.25 / 0.25 / 0.20 | Rating / distance / responsiveness / experience |
| `ACCESS_TOKEN_TTL` | 15 min | JWT lifetime |
| `MAX_REQUESTS_PER_DAY` | 20 | Per customer |

Environment variables (target): `DATABASE_URL`, `REDIS_URL`, `STORAGE_ENDPOINT`, `STORAGE_BUCKET`, `STORAGE_PRIVATE_BUCKET`, `JWT_SECRET`, `GOOGLE_CLIENT_ID`, `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET`, `LLM_PROVIDER`, `LLM_API_KEY`, `LLM_MODEL`, `FCM_CREDENTIALS`, `SMS_GATEWAY_URL`, `SMS_GATEWAY_KEY`.

---

## 13. Repository Structure

```
sahl/
├── mobile/                  # Flutter app (customer + provider modes, RTL)
├── backend/
│   ├── src/
│   │   ├── modules/         # auth, users, providers, requests, leads, offers,
│   │   │                    # conversations, notifications, reviews, media, admin, jobs
│   │   ├── matching/        # filters + scoring (pure, unit-tested)
│   │   └── ai/
│   │       ├── orchestrator/    # state machine, tool handlers, guardrails
│   │       ├── prompts/         # versioned prompts
│   │       ├── schemas/         # JSON schemas (ProblemSpec, Offer, ...)
│   │       └── llm-client/      # provider-agnostic interface
│   ├── migrations/
│   └── test/
├── admin/                   # Admin web panel
├── ai-eval/                 # Labeled datasets (incl. Darija), eval scripts, red-team cases
├── infra/                   # Docker, CI/CD, deployment config
├── docs/                    # Diagrams, decisions, API reference
└── README.md
```

---

## 14. Local Development (Target Setup)

The project is not scaffolded yet. The intended workflow:

```bash
# 1. Start infrastructure (Postgres + PostGIS, Redis, object storage emulator)
docker compose up -d

# 2. Backend
cd backend
cp .env.example .env        # fill in the variables from section 12
npm install
npm run migrate
npm run seed                # categories, sample providers around Tunis
npm run start:dev

# 3. Mobile
cd ../mobile
flutter pub get
flutter run

# 4. Tests and AI evaluation
cd ../backend && npm test
cd ../ai-eval && npm run eval
```

Seed data should include a realistic category taxonomy and sample verified providers for testing matching around Tunis districts.

---

## 15. Roadmap & Success Metrics

### Phases

| Phase | Goal | Scope |
|---|---|---|
| **0. Manual concierge** | Validate demand before coding | Collect requests manually for one category, contact 10 providers and 10 customers yourself, and send offers manually |
| **1. MVP** | Prove the loop in one city | 1 to 2 categories (for example AC and plumbing), 20 to 30 verified providers, the full flow in this document |
| **2. Hardening** | Retention and trust | Contact-info blocking, price sanity checks, provider statistics, better ranking |
| **3. Growth** | Expand | More cities and categories, in-app payments, AI-assisted negotiation (with customer limits), French/English UI |

### Success metrics
- **Supply:** verified providers per category and district, provider response rate and median response time.
- **Matching:** requests that reach at least 1 option (coverage), options to selection rate.
- **Conversion:** selection to offer rate, offer acceptance rate, completion rate.
- **Speed:** time from request to first offer.
- **Quality:** review average, AI category accuracy, rate of customer corrections of AI understanding.
- **Retention:** repeat customers, active providers per week.

---

## 16. Assumptions & Open Decisions

**Decisions made in this document that you can change:**
- Tech stack in [section 6](#6-system-architecture) is a recommendation.
- Phone OTP login is included as a recommended third option. The current login mockup shows only Google and Facebook.
- Customer to AI to provider messaging is AI-mediated until an offer is accepted. After acceptance, a direct in-app customer to provider thread opens.
- The AI collects offers but does **not** negotiate price in the MVP.
- SMS is used only as a wake-up alert for providers. No conversation happens over SMS.
- Payments are out of scope for the MVP (customers and providers settle directly). Currency is TND.
- Matching weights, TTLs and limits are starting defaults.

**Open questions:**
1. Monetization model ([section 10](#10-monetization)).
2. First city, first categories and launch districts.
3. How the first 20 to 30 providers will be recruited and verified.
4. Retention periods for photos, chats and ID documents, and legal review.
5. Whether customers can message providers directly before accepting an offer (currently: no).
6. Whether to offer the French or English UI at launch.
7. Policy for providers who repeatedly decline, ignore requests or receive poor reviews.
