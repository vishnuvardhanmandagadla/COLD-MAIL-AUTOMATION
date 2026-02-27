# COLD-MAIL-AUTOMATION (Cloud Version)

End-to-end n8n cold email automation pipeline for EventTitans sales outreach. Scrapes event organizer contacts from venue listing sites, deduplicates and merges leads into a Master Queue, sends AI-personalized 5-stage email sequences via Claude, and auto-classifies incoming replies by sentiment for routing.

---

## System Architecture

```
+=========================================================================+
|                     COLD EMAIL AUTOMATION PIPELINE                       |
+=========================================================================+
|                                                                          |
|  PHASE 1: SCRAPE               PHASE 2: MERGE         PHASE 3: SEND     |
|  +-----------------------+     +------------------+    +----------------+|
|  | contact-scraping.json |     | lead-merging.json|    | coldmail-      ||
|  |                       |     |                  |    | sender.json    ||
|  | Schedule (2 weeks)    |     | Manual Trigger   |    |                ||
|  |   |                   |     |   |              |    | Cron Mon-Fri   ||
|  |   v                   |     |   v              |    | 10AM UTC       ||
|  | Jina AI scrape:       |     | Read 4 sheets:   |    |   |            ||
|  |  - HITEX upcoming     |     |  - Master_Queue  |    |   v            ||
|  |  - IndiaExpoMart      |     |  - Hitex         |    | Read Master Q  ||
|  |  - TradeIndia         |     |  - IndiaExpoMart |    |   |            ||
|  |   |                   |     |  - TradeIndia    |    |   v            ||
|  |   v                   |     |   |              |    | Filter & Score ||
|  | Parse events + URLs   |     |   v              |    |   |            ||
|  |   |                   |     | Merge (4-way)    |    |   v            ||
|  |   v                   |     |   |              |    | Claude AI gen  ||
|  | Scrape each event     |     |   v              |    | email (5 stg)  ||
|  | website for contacts  |     | Dedupe (domain,  |    |   |            ||
|  |   |                   |     |  email, event)   |    |   v            ||
|  |   v                   |     |   |              |    | Send Gmail     ||
|  | Extract:              |     |   v              |    |   |            ||
|  |  - Emails             |     | Compare with     |    |   v            ||
|  |  - Phones             |     | existing Master  |    | Update Sheet   ||
|  |  - WhatsApp           |     |   |              |    |   |            ||
|  |  - Social media       |     |   v              |    |   v            ||
|  |   |                   |     | Generate IDs     |    | Random delay   ||
|  |   v                   |     | + priority score |    | 180-300s       ||
|  | Save to Google Sheets |     |   |              |    |   |            ||
|  | (per-venue sheets)    |     |   v              |    |   v            ||
|  +-----------------------+     | Append to        |    | Next lead...   ||
|                                | Master_Queue     |    +----------------+|
|                                +------------------+                      |
|                                                                          |
|  PHASE 4: HANDLE REPLIES                                                 |
|  +---------------------------------------------------------------------+|
|  | coldmail-reply-handler.json                                          ||
|  |                                                                      ||
|  | Gmail Trigger (every hour, 10AM-6PM)                                 ||
|  |   |                                                                  ||
|  |   v                                                                  ||
|  | Extract sender -> Find in Master_Queue -> Match? --------NO--->[skip]||
|  |   |                                                                  ||
|  |  YES                                                                 ||
|  |   |                                                                  ||
|  |   v                                                                  ||
|  | Claude AI classify sentiment (temperature=0)                         ||
|  |   |                                                                  ||
|  |   v                                                                  ||
|  | Route by Sentiment:                                                  ||
|  |   HOT ---------> status=hot_lead, assign=Vyas, stop sequence         ||
|  |   WARM --------> status=warm_lead, notify, stop sequence             ||
|  |   NEUTRAL -----> log, continue sequence                              ||
|  |   NEGATIVE_LATER -> status=follow_up_later, re-engage in 30 days    ||
|  |   NEGATIVE_NO --> status=not_interested, re-engage in 60 days        ||
|  |   UNSUBSCRIBE --> status=unsubscribed, STOP all permanently          ||
|  +---------------------------------------------------------------------+|
+=========================================================================+
```

---

## Folder Structure

```
coldmail-automation-cloud-version/
|
|-- workflows/
|   |-- contact-scraping.json         # Phase 1: Scrape venue sites for contacts
|   |-- lead-merging.json             # Phase 2: Dedupe + merge into Master Queue
|   |-- coldmail-sender.json          # Phase 3: 5-stage AI email sender
|   |-- coldmail-reply-handler.json   # Phase 4: AI sentiment-based reply routing
|
|-- docs/
|   |-- WORKFLOWS.md                  # Detailed per-workflow documentation
|
|-- README.md                         # This file
```

---

## Pipeline Summary

| Phase | Workflow | Trigger | AI Model | Purpose |
|-------|----------|---------|----------|---------|
| 1 | Contact Scraping | Bi-weekly (Mon 10PM UTC) | - | Scrape HITEX, IndiaExpoMart, TradeIndia for event contacts |
| 2 | Lead Merging | Manual | - | Deduplicate across sources, assign IDs, score, append to Master Queue |
| 3 | Cold Mail Sender | Cron Mon-Fri 10AM UTC | Claude Sonnet 4 | Send personalized 5-stage email sequence |
| 4 | Reply Handler | Gmail Trigger (hourly 10AM-6PM) | Claude Sonnet 4 | Classify replies, route by sentiment, update CRM |

---

## Phase 1: Contact Scraping

**File:** `workflows/contact-scraping.json`

Automated scraper that crawls venue listing pages, extracts event details and organizer contact information, and stores structured data in Google Sheets.

### Sources Scraped

| Source | URL | Method | Output Sheet |
|--------|-----|--------|--------------|
| HITEX Exhibition Centre | hitex.co.in/events/upcoming | Jina AI reader | hitex |
| India Expo Mart | indiaexpomart.com/upcoming-events | Jina AI reader | indiaexpomart |
| TradeIndia | tradeindia.com (trade fairs) | Jina AI reader | tradeindia |

### Flow

```
Schedule Trigger (Bi-weekly, Monday 10PM UTC)
    |
    +---> [HITEX Path]
    |     Jina scrape hitex.co.in/events/upcoming
    |       -> Parse markdown (regex: event name, date, URL)
    |       -> Loop each event
    |       -> HTTP GET each event website
    |       -> Extract: emails, phones, WhatsApp, social media, logo
    |       -> Save to Google Sheets "hitex" tab
    |
    +---> [IndiaExpoMart Path]
    |     Jina scrape indiaexpomart.com/upcoming-events
    |       -> Extract event slugs + URLs
    |       -> Loop each event
    |       -> Jina scrape individual event page
    |       -> Parse: name, date, venue, organizer, website
    |       -> Check has_original_website?
    |           YES -> Jina scrape organizer website -> Extract more contacts
    |           NO  -> Use IndiaExpoMart data only
    |       -> Collect results
    |       -> Save to Google Sheets "indiaexpomart" tab
    |
    +---> [TradeIndia Path] (similar scrape + extract pattern)
```

### Data Extracted Per Event

| Field | Description | Extraction Method |
|-------|-------------|-------------------|
| `event_id` | Unique ID (domain + counter) | Generated from URL |
| `fair_id` | URL slug identifier | Parsed from URL |
| `event_name` | Exhibition/fair name | Regex from markdown/HTML |
| `official_website` | Organizer's own website | Link extraction |
| `fair_date` | Event dates | Multi-format date parser |
| `venue` | Exhibition venue name | Content + JSON-LD |
| `city` | Event city | Content + JSON-LD |
| `emails` | Comma-separated emails | mailto + regex + JSON-LD + obfuscated |
| `phones` | Comma-separated phones | tel: links + Indian format regex |
| `whatsapp` | WhatsApp number | wa.me link extraction |
| `linkedin` | LinkedIn company URL | href extraction |
| `facebook` | Facebook page URL | href extraction (excludes /sharer) |
| `instagram` | Instagram profile | href extraction |
| `twitter` | Twitter/X profile | href extraction (excludes /intent) |
| `youtube` | YouTube channel | href extraction |
| `logo` | Event logo URL | og:image or JSON-LD |
| `organizer_name` | Organizer company name | Regex patterns |

### Contact Extraction Techniques

- **Emails:** `mailto:` links, JSON-LD schema, regex matching, obfuscated `[at]`/`[dot]` formats
- **Phones:** `tel:` links, JSON-LD, WhatsApp `wa.me` links, Indian patterns (+91, 10-digit mobile, landline with STD)
- **Social Media:** `href` extraction with blacklist filtering (excludes share/intent URLs, platform homepages)
- **Blacklist:** Filters out venue platform emails (indiaexpomart, indiaexpocentre), image file extensions, common invalid patterns

---

## Phase 2: Lead Merging

**File:** `workflows/lead-merging.json`

Reads scraped data from all 3 source sheets + existing Master Queue, deduplicates across sources using multi-key matching, generates unique client IDs, calculates dynamic priority scores, and appends new leads.

### Flow

```
Manual Trigger -> Wait 3s
    |
    v (4 parallel reads)
+-- Read Master Queue (existing leads)
+-- Read Hitex sheet
+-- Read IndiaExpoMart sheet
+-- Read TradeIndia sheet
    |
    v
Merge Sources (4-way)
    |
    v
Dedupe Within Batch
    |-- Match keys: web_domain, evt_name+city+monthYear, email, phone
    |-- Merge best data from duplicates
    |-- Track: _total_occurrences, _unique_sources, _is_cross_source_dupe
    |
    v
Compare & Transform
    |-- Skip already-existing leads (by email + domain)
    |-- Generate client_id: ET-00001, ET-00002, etc.
    |-- Calculate dynamic priority_score based on event date proximity
    |-- Normalize: email, phone (+91), WhatsApp
    |-- Initialize CRM fields (status=pending, sequence_stage=1)
    |
    v
Has New Leads? ----NO----> STOP
    |
   YES -> Split In Batches (10) -> Wait 2s -> Append to Master_Queue -> Next batch
```

### Deduplication Keys

| Key Type | Format | Example |
|----------|--------|---------|
| Website domain | `web_acetech` | Matches same-domain events |
| Event+city+month | `evt_acetech_hyderabad_202601` | Matches same event across sources |
| Event+venue | `evt_acetech_hitex` | Matches by venue |
| Email | `email_info@acetech.com` | Exact email match |
| Phone | `phone_9876543210` | Exact phone match |

### Dynamic Priority Scoring

```
Priority = f(days_until_event)

Event tomorrow     -> 500  (highest urgency)
Event in 7 days    -> 486
Event in 30 days   -> 440
Event in 60 days   -> 380
Event in 200 days  -> 100  (minimum for future)
Past event (1 day) -> 49
Past event (40+d)  -> 10   (minimum for past)
No date            -> 100  (default)

Formula:  Future: max(100, 500 - daysUntil * 2)
          Past:   max(10, 50 + daysUntil)
```

---

## Phase 3: Cold Mail Sender

**File:** `workflows/coldmail-sender.json`

5-stage AI-powered cold email sender using Claude Sonnet 4. Reads leads, filters/prioritizes, generates personalized emails with sophisticated stage-specific prompting and feature rotation, sends via Gmail, and updates the CRM.

### Flow

```
Schedule Trigger (Mon-Fri 10AM UTC)
    |
    v
Config (sender=vishnuvardhan@eventtitans.com, max=120, delay=180-300s)
    |
    v
Read Master_Queue -> Filter & Prioritize -> Has Leads?
    |                                          |NO -> Stop
    |YES
    v
Loop Each Lead
    |
    v
Prepare Email Context (parse dates, normalize names)
    |
    v
Stage Choosing (build Claude prompt)
    |-- Select stage instruction (S1-S5 or RE)
    |-- Random pattern (P1/P2/P3) per stage
    |-- Pick 2-3 random features from stage-specific pool
    |
    v
Build API Body -> AI Generate Email (Claude Sonnet 4)
    |
    v
Parse AI Response (JSON + fallback templates)
    |
    v
Send Email (Gmail) -> Calculate Next Send Date -> Update Master_Queue
    |
    v
Random Delay (180-300s) -> Wait -> Next lead...
```

### 5-Stage Email Sequence

| Stage | Type | Words | Goal | Gap | Feature Pool |
|-------|------|-------|------|-----|--------------|
| S1 | First Contact | 40-55 | Event praise + intro + question | 3 days | On-site check-in (3-5s), QR check-in, Walk-in+online registration |
| S2 | Follow Up | 35-50 | Ref prev email + insight | 4 days | 0% Platform Fee, Free+Paid support, Offline check-in |
| S3 | Success Story | 50-65 | Anecdote with numbers | 7 days | Badge Printing, POS+QR ticketing, Multi-day, Group check-ins |
| S4 | Credibility + Offer | 50-65 | 50+ exhibitions + CTA | 7 days | 50+ exhibitions, White-label, Data ownership, Revenue tracking |
| S5 | Final Close | 50-65 | Last email + warm close | END | Fast settlements, On-ground support, Promoter tracking, 20+ solutions |
| RE | Re-engagement | 35-45 | Casual reconnect | 3 days | WhatsApp QR, Live Analytics, On-ground support, 0% fee |

### AI Prompting Strategy

Each stage has 2-3 **pattern variants** (P1, P2, P3) randomly selected, with features drawn from a **per-stage pool** and randomly assigned as F1, F2, F3.

**Key Rules:**
- Write as "Sreeja from EventTitans"
- Positive tone only - never mention negatives/problems
- Never guess names - always "Hi there"
- Never name client's industry in past work references
- `[FIXED]` = use exact text; `[W]` = write fresh
- Self-check: verify 2+ different features used
- Facts only - never invent stats
- End with "Best regards, / Sreeja / EventTitans"

### Lead Filter Logic

```
INCLUDE if:
  - Has email address
  - Status NOT in: unsubscribed, bounced, hot_lead, warm_lead, completed
  - reply_received != TRUE
  - New lead (empty status + no next_send_date) -> always include
  - Existing: next_send_date <= today AND emails_sent < 5
  - Re-engagement: status in (follow_up_later, not_interested) AND next_send_date due

SCORING:
  - New lead: 100
  - Re-engagement (follow_up_later): 600
  - Re-engagement (not_interested): 500
  - In-sequence Stage 2: 1300
  - In-sequence Stage 3: 1200
  - Event proximity: +100 to +400
```

### Configuration

| Parameter | Value |
|-----------|-------|
| `sender_email` | `vishnuvardhan@eventtitans.com` |
| `max_emails` | 120 per run |
| `min_delay_seconds` | 180 (3 minutes) |
| `max_delay_seconds` | 300 (5 minutes) |
| AI Model | `claude-sonnet-4-20250514` |
| Schedule | Mon-Fri 10AM UTC |

---

## Phase 4: Cold Mail Reply Handler

**File:** `workflows/coldmail-reply-handler.json`

Monitors the sender Gmail inbox, matches replies to leads, classifies sentiment using Claude AI (temperature=0 for consistency), and routes to handling paths.

### Flow

```
Gmail Trigger (cron: "0 * 10-18 * * *" -> every hour 10AM-6PM)
    |
    v
Extract Sender Info (parse From header, clean quoted text)
    |
    v
Find Lead in Master Queue (lookup by email)
    |
    v
Lead Found? ----NO----> Skip
    |YES
    v
Merge Email + Lead Data
    |
    v
AI Classify Sentiment (Claude, temperature=0)
    |
    v
Route by Sentiment (6-way switch):
    |
    |-- HOT:            status=hot_lead, assigned_to=Vyas, stop sequence
    |-- WARM:           status=warm_lead, stop sequence
    |-- NEUTRAL:        log reply, continue sequence
    |-- NEGATIVE_LATER: status=follow_up_later, re-engage later
    |-- NEGATIVE_NO:    status=not_interested, re-engage later
    |-- UNSUBSCRIBE:    status=unsubscribed, STOP permanently
    |
    v
Update Master_Queue -> Mark Gmail Read
```

### Sentiment Classification Matrix

| Sentiment | Example Triggers | Auto-Reply | Status Set |
|-----------|-----------------|------------|------------|
| **HOT** | "yes", "lets talk", "schedule a call", "send proposal" | No | `hot_lead` |
| **WARM** | Questions about services/features/rates | Yes | `warm_lead` |
| **NEUTRAL** | "ok", "got it", "thanks" alone, unclear intent | Yes | *(unchanged)* |
| **NEGATIVE_LATER** | "not now", "maybe later", "will reach out", "next quarter" | Yes | `follow_up_later` |
| **NEGATIVE_NO** | "not interested" (firm), "no thanks", "already have vendor" | Yes | `not_interested` |
| **UNSUBSCRIBE** | "stop emailing", "unsubscribe", "remove me", "spam" | Yes | `unsubscribed` |

### Edge Cases

- "not interested **now**" = NEGATIVE_LATER (the "now" changes it)
- "send details, will approach later" = NEGATIVE_LATER
- "will contact YOU later" = NEGATIVE_LATER (not HOT)
- "maybe" alone = WARM
- "thanks" alone = NEUTRAL
- Auto-reply detection: "automatic message", "out of office", "do not reply"

---

## Lead Status State Machine

```
                          +---> [unsubscribed]   BLOCKED (STOP received)
                          |
                          +---> [bounced]        BLOCKED (invalid email)
                          |
[NEW LEAD] ---------> [pending] ----------> [in_sequence]
 (from merging)           |                      |
 client_id=ET-XXXXX       |              S1 -> S2 -> S3 -> S4 -> S5
 priority=scored          |                      |
                          |                      +---> [completed]     (after S5)
                          |                      |
                          |                      +---> [hot_lead]      (HOT reply)
                          |                      |
                          |                      +---> [warm_lead]     (WARM reply)
                          |
                          +---> [follow_up_later] ----+
                          |                           | RE-ENGAGEMENT
                          +---> [not_interested]  ----+ (priority=500-600)
                                                      |
                                                      +---> [in_sequence] (restart at S2)
```

---

## Node-by-Node Reference Tables

### Contact Scraping Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Schedule Trigger | scheduleTrigger | Bi-weekly Monday 10PM UTC |
| 2 | http scrape -1 | httpRequest | Jina AI scrape HITEX events |
| 3 | Code in JavaScript6 | code | Parse HITEX markdown |
| 4 | Split Out | splitOut | Split URLs |
| 5 | Loop Over Items2 | splitInBatches | Loop HITEX events |
| 6 | HTTP Request3 | httpRequest | Fetch event website HTML |
| 7 | Code in JavaScript2 | code | Extract contacts from HTML |
| 8 | Append or update row in sheet1 | googleSheets | Save to "hitex" |
| 9 | Fetch Listing Page | httpRequest | Jina scrape IndiaExpoMart |
| 10 | Extract Event URLs | code | Parse event slugs |
| 11 | Loop Over Items | splitInBatches | Loop events |
| 12 | Fetch Event Page | httpRequest | Jina scrape event page |
| 13 | Parse Event Data | code | Extract event details |
| 14 | Has Website?1 | if | Check for organizer website |
| 15 | Fetch Organizer Site | httpRequest | Scrape organizer site |
| 16 | Extract More Contacts | code | Extract + blacklist filter |
| 17-18 | Wait nodes | wait | Rate limiting |
| 19 | Collect Results | code | Merge paths |
| 20 | Save to IndiaExpoMart Sheet | googleSheets | Save to sheet |

### Lead Merging Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Manual Trigger | manualTrigger | Start merge |
| 2 | Wait 3 Seconds | wait | Rate limit |
| 3-6 | Read sheets (4x) | googleSheets | Master Queue + 3 source sheets |
| 7 | Merge Sources | merge | 4-way merge |
| 8 | Dedupe Within Batch | code | Multi-key dedup |
| 9 | Wait For Both Paths | merge | Sync |
| 10 | Compare & Transform | code | Filter, ID gen, score, normalize |
| 11 | Has New Leads? | if | Check for new leads |
| 12 | Split In Batches | splitInBatches | 10 per batch |
| 13 | Wait 2 Seconds | wait | API rate limit |
| 14 | Append to Master_Queue | googleSheets | Write new leads |

### Cold Mail Sender Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Schedule Trigger | scheduleTrigger | Mon-Fri 10AM UTC |
| 2 | Config1 | set | Sheet ID, sender, max=120, delays |
| 3 | Read Master_Queue1 | googleSheets | Read all leads |
| 4 | Filter & Prioritize Leads1 | code | Filter, score, sort, limit |
| 5 | Has Leads?1 | if | Check for due leads |
| 6 | Loop Each Lead1 | splitInBatches | Process one at a time |
| 7 | Prepare Email Context1 | code | Parse dates, normalize |
| 8 | stage chooseing | code | Build Claude prompt (stage+pattern+features) |
| 9 | Code in JavaScript | code | JSON.stringify API body |
| 10 | AI Generate Email1 | httpRequest | Claude API call |
| 11 | Parse AI Response1 | code | Extract JSON + fallbacks |
| 12 | Send Email (Gmail)1 | gmail | Send via sreeja mail API |
| 13 | Calculate Next Send Date1 | code | Next date + weekend skip |
| 14 | Update Master_Queue1 | googleSheets | Update CRM fields |
| 15 | Calculate Random Delay1 | code | Random 180-300s |
| 16 | Wait (Human Delay)1 | wait | Pause between emails |
| 17 | No Leads to Email1 | noOp | Terminal when empty |

### Reply Handler Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Gmail - New Email1 | gmailTrigger | Hourly 10AM-6PM |
| 2 | Extract Sender Info1 | code | Parse From header, clean body |
| 3 | Workflow Configuration | set | Sheet ID reference |
| 4 | Find Lead in Master Queue1 | googleSheets | Lookup by email |
| 5 | Lead Found?1 | if | Match check |
| 6 | Merge Email + Lead Data1 | code | Combine email + lead |
| 7 | AI Classify Sentiment1 | httpRequest | Claude classification |
| 8 | Parse Classification2 | code | Extract sentiment JSON |
| 9 | Route by Sentiment2 | switch | 6-way routing |
| 10-15 | Update sheets (per sentiment) | googleSheets | Update status per path |
| 16+ | Mark Read (per path) | gmail | Mark processed |

---

## Fields Modified by Each Workflow

### Cold Mail Sender - Writes to Master_Queue

| Field | Value | Description |
|-------|-------|-------------|
| `sequence_stage` | currentStage + 1 | Incremented after send |
| `next_send_date` | Calculated (3/4/7 day gaps, skip weekends) | Next send |
| `last_sent_date` | ISO timestamp | Send time |
| `status` | `in_sequence` or `completed` | Status |
| `emails_sent` | Previous + 1 | Counter |
| `last_subject` | Email subject | Reference |
| `thread_id` | Gmail thread ID | For threading |
| `stage_sent` | Comma-separated ("1,2,3,RE") | Stage history |

### Reply Handler - Writes per Sentiment

| Field | HOT | WARM | NEUTRAL | LATER | NO | UNSUB |
|-------|-----|------|---------|-------|-----|-------|
| `status` | hot_lead | warm_lead | *(unchanged)* | follow_up_later | not_interested | unsubscribed |
| `reply_received` | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE |
| `reply_date` | timestamp | timestamp | timestamp | timestamp | timestamp | timestamp |
| `reply_sentiment` | HOT | WARM | NEUTRAL | NEGATIVE_LATER | NEGATIVE_NO | UNSUBSCRIBE |
| `assigned_to` | Vyas | - | - | - | - | - |
| `sequence_stage` | completed | - | - | - | - | - |

---

## Credentials Required

| Service | Credential Type | Used By |
|---------|----------------|---------|
| Anthropic (Claude) | API Key | Sender, Reply Handler |
| Google Sheets | OAuth2 | All 4 workflows |
| Gmail (sreeja mail api) | OAuth2 | Sender, Reply Handler |
| Jina AI | API Key | Contact Scraping |

---

## Import Instructions

1. Open your n8n instance (cloud or self-hosted)
2. Go to **Workflows** > **Add Workflow**
3. Click **three dots menu** > **Import from File**
4. Select the `.json` file from `workflows/` folder
5. Update credentials (red warning icons)
6. Update config nodes with your Sheet IDs and sender email
7. **Import order:** Contact Scraping -> Lead Merging -> Sender -> Reply Handler
8. Test with small batches before activating

---

## License

Internal use only. Not for redistribution.
