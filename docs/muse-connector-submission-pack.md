# SnowSure — Meta Muse Connector Platform submission pack (DRAFT)

**Status: DRAFT ONLY — nothing submitted, no Meta/Muse account created, no contact with Meta, no code or live-site changes.**
**Prepared:** 2026-12-08 (America/Toronto) · **For:** Mike Slone (mikeslone) · **Owner/operator:** 43 Nord LLC, doing business as Afore Travel (see §1)
**Route:** Muse Connector Platform at `platform.muse.ai` / `muse.ai/platform` — submit a connector, 3 steps (Overview / Technical specs / Review). Connection type: **Existing MCP**. Meta reviews functional, security and legal requirements, then lists approved connectors in a directory. No stated review time (per web research 2026-12-08). US/Canada only.

Everything in §§1–4 is grounded in checks run on 2026-12-08 (see §6 verification log). Anything not verified is flagged **UNVERIFIED** — do not paste it into the portal until checked.

---

## 1. The facts that decide the submission

| Item | Value (verified 2026-12-08) |
|---|---|
| Connector / product name | **SnowSure** |
| Product website | https://www.snowsure.ai |
| Hosted MCP endpoint | https://www.snowsure.ai/mcp — Streamable HTTP, MCP spec `2025-03-26` |
| Company / developer (legal operator) | **43 Nord LLC, a Maine LLC, doing business as Afore Travel**, 310 Market Street, Basalt, Colorado 81621, United States. SnowSure and Snowdata are its brands. Source: Terms of Service and Privacy Policy, both live on snowsure.ai (see §6). **This answers the "Afore or SnowSure?" question: the operating company is 43 Nord LLC dba Afore Travel; SnowSure is the brand/product.** Business verification (Persona KYB) will be in that company's name. |
| Support contact | info@snowsure.ai (named in Terms for questions, data questions and content removal) |
| Privacy contact | privacy@snowsure.ai |
| Live MCP test | `initialize` → HTTP 200, no credentials, `protocolVersion 2025-03-26`, `serverInfo: snowsure-mcp 3.12.7`. `tools/list` → HTTP 200, **52 unique tools**. `tools/call get_snow_report {limit: 2}` → HTTP 200 with real ranked data. `resources/list` → HTTP 200, **12 resources**. |
| Auth model | **Reads need no auth.** 8 account tools need a signed-in SnowSure account via OAuth 2.1 (see §3). |
| Icon | https://www.snowsure.ai/icon-512.png — verified live: **512×512 PNG, RGBA, 26,677 bytes**. ⚠️ It is RGBA (has an alpha channel). Muse guidance says use a full-bleed square with safe padding because directories apply their own masks — check the icon has no transparency / no transparent margins before submitting, or re-export it flattened. |
| Pricing relevant to the connector | SnowSure Pro $39.99/yr; Founding Membership $29.99/yr for the first 1,000 (verified on https://www.snowsure.ai/pricing, which redirects to /pro). Free: 7-day forecast. Pro: 14-day forecast, up to nine models side by side. The connector itself charges nothing; Pro is sold on the website/app, not through the connector. |
| Precedent | SnowSure is already an official ChatGPT App, built on this same MCP server (claimed on snowsure.ai/news/chatgpt-app and in the server card, which links https://chatgpt.com/apps/snowsure/asdk_app_6a32759f0a04819192e230c5b9f4a360 — **the ChatGPT listing itself was NOT re-opened/verified in this check**). Also listed on Glama and in the official MCP Registry (per earlier research). |
| GitHub | `mikeslone/snowsure-mcp` is **metadata/documentation only** (README, agent skill, discovery-doc links) — the hosted server itself is not in that repo. `mikeslone/snowsure-web` / `mikeslone/snowsure-mobile` are the web and mobile apps. Do not point the portal at the repo as the server. |

---

## 2. Step 1 — Overview (draft text to paste, after Mike approves)

**Connector name:** SnowSure
**Company or developer:** 43 Nord LLC (doing business as Afore Travel)
**Product website:** https://www.snowsure.ai

### Overview (draft)

> SnowSure gives Muse live, verified ski and snow intelligence for 800+ ski resorts worldwide — live conditions, multi-model forecasts, powder rankings, resort guides, webcams, avalanche bulletins and road access, plus trip planning and a grounded natural-language Answer Engine. Every answer is grounded in SnowSure's own data (up to nine weather models, verified against resort-reported ground truth and a public forecast-accuracy scorecard) — never open web search.
>
> **Who uses it:** skiers and snowboarders planning a day, a weekend or a trip — where to go, when to go, and whether the drive in is open.
>
> **Tasks it supports:** finding the best powder right now by region; conditions, base depth and SnowSure Score for a named resort; 7-day forecasts free (14-day with Pro) with model-by-model comparison and a confidence rating; El Niño/ENSO outlooks for a resort; season history and best-date odds for a trip window; ski-pass coverage and comparisons (Epic, Ikon, Mountain Collective…); storm tracking; avalanche bulletins relayed from official issuers; chain controls, road cameras and roadside weather for the drive in; and — for signed-in users — saving resorts to My Mountains, powder/opening/bluebird alerts, and a personalised snow report.
>
> **How it improves on browser use:** a browser search returns marketing copy, stale reports and conflicting forecasts. SnowSure returns live, structured, resort-by-resort data with sources attached — including model agreement, verified snowfall, and the chance of a powder day — and it can complete the whole chain in one conversation (find powder → compare resorts → plan the trip → check the road → save the resort and set an alert), instead of the user opening a dozen resort pages.
>
> **Restrictions:** forecasts are model-based, not certainty; avalanche and safety data is relayed from official issuers with attribution — it is not a substitute for official bulletins or local advice. 14-day forecasts and full model comparison need SnowSure Pro; free users get the 7-day forecast. Account features (saved resorts, alerts, lodging links) need a signed-in SnowSure account. SnowSure does not take payments or book anything inside the connector: lodging and trip links open the partner checkout, and the connector never auto-books. Data must be credited "Data by SnowSure.com" with a link to https://www.snowsure.com wherever it is shown.

### Example prompts (draft — 8)

1. Where is the best powder in the Alps right now?
2. Compare the 7-day snow forecast for Niseko and Hakuba.
3. What is the SnowSure score and base depth at Zermatt today?
4. Which resorts got fresh snow in the last 24 hours?
5. Plan a 5-day ski trip to Colorado in late January for an intermediate skier.
6. Will El Niño ruin my ski trip to Niseko — and which resorts are El Niño-proof in Europe?
7. Do I need chains to get to Mammoth Mountain, and what do the road cameras show?
8. How likely is a powder day at St. Anton this week, and which day is the best bet?

(1–5 are the server card's own `representativeQueries`; 6–8 are adapted from the developers page and live tool descriptions.)

---

## 3. Step 2 — Technical specs (draft)

| Field | Value |
|---|---|
| Connection type | **Existing MCP** (hosted MCP endpoint — the faster path; do NOT file as a Raw API) |
| MCP endpoint | `https://www.snowsure.ai/mcp` |
| Transport | Streamable HTTP, MCP spec `2025-03-26` (verified live 2026-12-08) |
| Documentation | https://www.snowsure.ai/developers/mcp |
| MCP manifest | https://www.snowsure.ai/.well-known/mcp.json |
| Server card | https://www.snowsure.ai/.well-known/mcp/server-card.json |
| OpenAPI spec (REST API, for reference) | https://www.snowsure.ai/openapi.json — OpenAPI 3.1.0, 70 paths |
| AI guide | https://www.snowsure.ai/llms.txt and https://www.snowsure.ai/llms-full.txt |
| AI catalog | https://www.snowsure.ai/.well-known/ai-catalog.json |
| OAuth discovery | https://www.snowsure.ai/.well-known/oauth-authorization-server — issuer `https://www.snowsure.ai`, authorization endpoint `https://www.snowsure.ai/authorize`, token endpoint `https://www.snowsure.ai/api/oauth/token`, registration endpoint `https://www.snowsure.ai/api/oauth/register`, device-authorization + revocation endpoints present. Scopes: `saved_resorts`, `alert_subscriptions`, `book_lodging`. Grants: authorization_code, refresh_token, device_code. PKCE S256. `token_endpoint_auth_methods_supported: ["none"]` (public client). |
| Auth model for the portal | Reads: none. Account tools (8): OAuth 2.1, SnowSure account. Credentials/test account to be supplied by Mike (see §5). |
| Icon | https://www.snowsure.ai/icon-512.png (512×512 PNG — see transparency check in §5) |
| Support URL | https://www.snowsure.ai/help |
| Privacy Policy | https://www.snowsure.ai/privacy (last updated 2026-10-14) |
| Terms of Service | https://www.snowsure.ai/terms (last updated 2026-10-11) |
| Pricing | https://www.snowsure.ai/pricing (→ /pro) |

### Tool classification — Read / Write / Sensitive write

Live `tools/list` on 2026-12-08 returned **52 unique tools**. (The server card, manifest and developers page all say "53" — that count double-lists `get_powder_reels`; see §4. Use **52** in the portal, and fix the source docs first if possible.)

**Read — 44 tools (no auth, no state change).** Ask & discover: `ask_snowdata`, `search_resorts`, `get_resort`, `get_resort_info`, `get_resort_photos`, `get_destination`, `find_resorts_by_criteria`, `get_regional_summary`, `get_southern_hemisphere_report`, `get_season_openings`. Snow & forecasts: `get_snow_report`, `find_best_powder`, `get_weather_forecast`, `compare_forecasts`, `get_snow_history`, `get_monthly_snow`, `get_trip_window`, `get_powder_chance`, `get_snow_ratio`, `get_snow_quality`, `get_radar_precip`, `get_storm_watch`, `get_powder_reels`, `get_elnino_signal`, `get_elnino_rankings`, `get_ml_trends`, `get_insights`, `list_insight_categories`. Passes & planning: `get_pass`, `find_pass_resorts`, `compare_passes`, `compare_resorts`, `compare_countries`, `plan_ski_trip`, `plan_ski_road_trip`, `find_powder_trips`, `find_flights_to_powder`. Safety & roads: `get_avalanche`, `get_operating_risk`, `get_road_access`, `get_road_cameras`, `get_road_weather`, `get_webcam_status`.

**Write — 5 tools (OAuth, change the signed-in user's own SnowSure account only; no money moves, no third-party data changed).** `save_resort`, `remove_saved_resort`, `subscribe_alerts`, `unsubscribe_alerts`, `book_lodging` — note `book_lodging` only finds lodging and returns a booking link; it **never auto-books** and takes no payment in the connector. `find_powder_trips` (Read) likewise returns bookable trips with links; booking happens on the partner site.

**Read-but-OAuth (personal data, no writes) — 3 tools.** `list_saved_resorts`, `list_alerts`, `get_my_snow_report` — read the signed-in user's own saved resorts/alerts only.

**Sensitive write — none in the submitted connector.** No tool moves money, changes another user's data, posts publicly, or deletes an account.

**Out of scope — do NOT include:** the separate resort-operator write surface described on the developers page (`https://www.snowsure.ai/mcp/write` and per-resort `https://www.snowsure.ai/mcp/c/…` URLs, with tools such as `get_resort_editable_content` / `update_resort_content`). Those tools do **not** appear in the public `tools/list` and are issued per-resort by SnowSure — submitting them would put a privileged write path in front of Meta's reviewers. If the portal asks whether the server has other endpoints, disclose that this operator surface exists separately and is not part of this submission.

**Resources (12, verified live):** 4 are ChatGPT widget resources (`ui://widget/powder-list.html`, `snow-report-card.html`, `resort-info-card.html`, `resort-gallery-card.html`) plus 8 data resources (`snowsure://snow-report`, `resorts`, `regions`, `api-docs`, `insights/catalog`, `destinations`, `trends/catalog`, `faq/index`). ⚠️ The widget resources and the `openai/*` metadata in tool results (e.g. `openai/outputTemplate`, `openai/widgetDescription`) are ChatGPT-specific. Confirm with the portal/docs — or in review — that Muse ignores them harmlessly; do not promise Muse in-chat cards.

---

## 4. Contradictions / stale claims found (fix before submitting, or disclose)

1. **Tool count is 52, not 53.** Live `tools/list` = 52 unique. The server card lists 53 entries because `get_powder_reels` appears twice; the developers page repeats the same duplicate and also says "53 tools". Fix the count in the server card / developers page / manifest, or the portal reviewer will find the mismatch.
2. **README is stale.** `mikeslone/snowsure-mcp` README says "Tools: 39" and "480+ ski resorts", "Auth: none (public, read-only)". Live: 52 tools, 800+ resorts, and 8 tools need OAuth. Update the README — reviewers do read repos.
3. **Server version mismatch.** Server card says `version: 1.0.0`; live `initialize` returns `serverInfo.version: 3.12.7`. Align them.
4. **"Read-only" is incomplete.** The developers page tells Claude/ChatGPT users "Leave OAuth blank — SnowSure is public and read-only" / "Authentication: None". True for the 44 read tools, false for the 8 account tools. The submission should describe the OAuth path explicitly rather than repeating "read-only".
5. **Model count: seven vs up to nine.** README and some copy say "seven weather models"; the live site, server card and `compare_forecasts` say up to nine. Use "up to nine" (the live wording).
6. **Terms of Service has no subscription section.** Confirmed today on the live page (last updated 2026-10-11): the word "subscription" appears **0 times**; no auto-renewal, cancellation, refund or governing-law section. The mobile repo's `docs/UPLOAD_BLOCKERS.md` already flagged this for the App Store. Meta's legal review may flag it too — add a Pro/subscription section before submitting.
7. **Privacy Policy never mentions Muse.** Live policy (last updated 2026-10-14) has a "SnowSure ChatGPT App (MCP Connector)" section and 20 mentions of ChatGPT, 2 of Claude, **0 of Muse**. Either add a Muse paragraph or confirm the generic "AI assistants" wording covers it — do not assume.
8. **ChatGPT App listing not re-verified.** The server card links a ChatGPT listing URL; the listing itself was not opened in this check. Treat "official ChatGPT App" as claimed-but-not-re-verified today.
9. **Tool results carry ChatGPT widget metadata** (`_meta.openai/outputTemplate`, `openai/widgetDescription`, etc. — seen in the live `get_snow_report` call). Harmless for a plain MCP client, but flag it in the submission notes so a reviewer testing in Muse isn't surprised.

---

## 5. Gaps checklist — what Mike must still supply or do himself

These cannot be done by an agent; each needs Mike (or his company) directly.

- [ ] **Sign in at platform.muse.ai** with a work email (suggest `info@snowsure.ai` or `mike@aforetravel.com` — decide which identity owns the submission) and accept the Muse Connector Platform Terms. No agent can do this for him.
- [ ] **Business verification (Persona KYB)** — for **43 Nord LLC dba Afore Travel** (Maine LLC, 310 Market St, Basalt, CO 81621). Have formation/registration documents and a company contact ready. Research says the portal showed no path for individuals — a company is required.
- [ ] **Data processing questionnaire** — reported as 7 pages, ending in security attestations. Needs whoever knows what data flows where (account data, alerts, booking via LuxSki, analytics). Budget real time for this; it is not a checkbox.
- [ ] **Test account that stays available through review** — create a dedicated SnowSure test account (verified email — sign-up requires a 6-digit code), hand its credentials to Meta in the portal, and keep it live. Decide: free or Pro? (Pro unlocks 14-day/model tools a reviewer will otherwise hit as gated — a Pro test account is strongly recommended.) Do NOT put its password in this pack or in chat.
- [ ] **Server-control proof (challenge file)** — the portal issues a 64-hex token; a file must then be served at `https://www.snowsure.ai/.well-known/muse-challenge/<token>` containing `muse-challenge=<token>` as plain text, HTTP 200, no sign-in, no redirect, **within 7 days** of issue. The token can only come from the portal after Mike signs in — do not attempt this step until then, and note it needs a snowsure-web deploy.
- [ ] **Decide submission scope:** (a) all 52 tools including the 8 OAuth account tools, or (b) read-only 44 first, account tools later. Recommendation: submit all 52 but state clearly that account tools are optional OAuth and the connector completes its core tasks without them — unless Meta pushes back on `book_lodging`, in which case drop that one tool (it is the only one near money movement; it still takes no payment).
- [ ] **Fix the doc nits in §4** (52 not 53, README 39→52, server version, Terms subscription section, Privacy Muse paragraph). The first three are quick; Terms/Privacy need a careful edit.
- [ ] **Icon check** — confirm `icon-512.png` is full-bleed with no transparency (it is RGBA). Re-export flattened if needed.
- [ ] **Responsible developer / support contact** — name the maintaining developer and a support contact for the portal (likely Mike + info@snowsure.ai).
- [ ] **Step 3 Review confirmations** — confirm authority to submit the connector and brand assets, that submission does not guarantee approval, and agreement to the Connector Terms (per research; verify the exact wording in the portal).
- [ ] **After approval:** keep the endpoint stable; the same MCP server is also the ChatGPT/Claude surface, so a breaking change hits all of them. Track status in the portal — Meta reportedly does not answer individual status emails.

---

## 6. Verification log (2026-12-08)

| Check | Result |
|---|---|
| `POST https://www.snowsure.ai/mcp` `initialize` (no auth) | HTTP 200, `protocolVersion 2025-03-26`, `serverInfo snowsure-mcp 3.12.7`, capabilities resources+tools. No `Mcp-Session-Id` header returned (stateless). First curl attempt returned only a proxy `200 Connection Established` line — retried with a full client; live test confirmed. |
| `tools/list` (no auth) | HTTP 200, plain JSON, 52 unique tools; names match the server card exactly (modulo the duplicate `get_powder_reels` entry in the card). |
| `tools/call get_snow_report {limit: 2}` (no auth) | HTTP 200, real ranked data + ChatGPT widget `_meta` (see §4.9). |
| `resources/list` (no auth) | HTTP 200, 12 resources (4 ChatGPT widget + 8 data). |
| `/.well-known/mcp/server-card.json` | HTTP 200, 90,968 bytes; says 53 tools, `icon https://www.snowsure.ai/icon-512.png`, ChatGPT App URL, `representativeQueries` (7). |
| `/.well-known/mcp.json` | HTTP 200, 2,535 bytes; same description, terms `https://www.snowsure.ai/terms#api-and-attribution`, attribution "Data by SnowSure.com". |
| `/.well-known/oauth-authorization-server` | HTTP 200, 1,105 bytes; issuer, authorize/token/register/device/revoke endpoints; scopes `saved_resorts`, `alert_subscriptions`, `book_lodging`. |
| `/.well-known/oauth-protected-resource/mcp` | HTTP 404 — no protected-resource metadata at that path (not fatal; discovery doc above exists). |
| `/openapi.json` | HTTP 200, 480,115 bytes, OpenAPI 3.1.0, 70 paths. |
| `/llms.txt` | HTTP 200, 36,988 bytes; 800+ resorts, MCP URL, attribution requirement. |
| `/.well-known/ai-catalog.json` | HTTP 200, 13,525 bytes; host SnowSure, `did:web:www.snowsure.ai`. |
| `/developers/mcp` | HTTP 200 (fetched 2026-12-08 08:46 UTC); Claude/ChatGPT/Cursor instructions, "53 tools", operator write endpoint section, example questions. |
| `/developers` | HTTP 200 (from search results 2026-12-08); MCP URL, "53 tools", REST API. |
| `/icon-512.png` | HTTP 200, 26,677 bytes, PNG 512×512, RGBA. |
| `/privacy` | HTTP 200; last updated 2026-10-14; operator 43 Nord LLC dba Afore Travel, data controller, privacy@snowsure.ai; ChatGPT App section present; **0 mentions of Muse**. |
| `/terms` | HTTP 200; last updated 2026-10-11; operator 43 Nord LLC dba Afore Travel; "subscription" **0 mentions**, no auto-renewal/governing-law section; API/data attribution section present. |
| `/help`, `/pricing` (→ `/pro`), `/faq` | All HTTP 200. Pricing confirms Pro $39.99/yr, Founding $29.99/yr, 14-day forecast with Pro. |
| GitHub `mikeslone/snowsure-mcp` README | Read 2026-12-08: "Tools: 39", "480+ resorts", "Auth: none (public, read-only)", endpoint + transport confirmed. Repo code search for "Muse": **0 results**; for "OAuth": **0 results** (search index may be incomplete — treat as "no Muse/OAuth notes found in repo", not proof of absence). `list_contents` tool was not available to this check. |
| Muse platform itself | **Not visited, not signed in** — all portal details (3 steps, Persona KYB, 7-page questionnaire, challenge file, 512×512 icon) come from third-party write-ups found by web search on 2026-12-08 (mcptower, stacktr.ee, allcleardigital, lefthook, apitracker), not from Meta's own docs, which were described as minimal/absent. Verify each field against the live portal when Mike signs in. |

### Sources
- Live endpoints and pages listed above (fetched 2026-12-08).
- `mikeslone/snowsure-mcp` README (GitHub, read 2026-12-08).
- Web research 2026-12-08 on the Muse Connector Platform: mcptower.com/blog/submit-connector-to-muse; stacktr.ee/blog/muse-connector-platform; allcleardigital.com/blog/meta-muse-connector-submission-guide; lefthook.com/blog/where-to-list-your-mcp-server-2026; apitracker.io/guides/meta-muse-connector-submission.
- Prior context: SnowSure ChatGPT App announcement on snowsure.ai/news/chatgpt-app; mobile repo `docs/UPLOAD_BLOCKERS.md` Terms flag (subscription section missing).

*No passwords, tokens, API keys or credentials are in this document. The test account and the muse-challenge token do not exist yet — both are created in §5, by Mike, after sign-in.*
