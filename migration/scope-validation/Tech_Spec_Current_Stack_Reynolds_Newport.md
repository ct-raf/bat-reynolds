# Tech Spec — Current Technology Stack

**Reynolds corporate sites (Workstream 1) and Newport Pleasure (Workstream 2)**
Project Drago — BAT / Reynolds · Code & Theory × Adobe · DRAFT v2 · Dec 3, 2026

**Changes in v2:** added RAI's Newport architecture diagram and the November Adobe–BAT call notes.

- AEM runs on Adobe Managed Services (dispatcher, 1 author, 2 publishers).
- The middleware sits behind an AWS ALB and publishes to Amazon EventBridge.
- The back-end systems are corrected: Arrowhead is the redemption API; there's an ECOMM account with webMethods and ATCDB.
- Inputs pending from RAI are listed in §6.

---

## How to read this document

This spec describes the **as-is** technology on the live sites, as input to the EDS migration and POC. It does not size work.

| Marker | Meaning |
|---|---|
| **[V]** | Verified on the live site from outside (page HTML, network traffic, public JavaScript), read-only and logged out. The date is given where it matters. |
| **[R]** | Reported in RAI or Adobe documents (WS2 Technical Guide, architecture diagrams, scope documents). It can't be checked from outside, so confirm it with RAI. |
| **[D]** | Shown on **RAI's Newport architecture diagram**, shared after the November Adobe–BAT call. A subset of [R]: it comes from RAI itself. |

Sources and dates:

- Reynolds sites: sitemaps, ~200 pages and browser checks on Nov 17. Homepages rechecked Dec 3.
- Newport: production site checks on Nov 30, Dec 2 and Dec 3, plus the WS2 Technical Guide (Nov 18), RAI's architecture diagram and the November Adobe–BAT call notes.
- No credentials were used. Nothing was submitted to any site.

---

## 1. Summary

| | Reynolds corporate sites (10) | Newport Pleasure |
|---|---|---|
| CMS | WordPress 7.1.x, one theme per site [V] | Adobe Experience Manager (Sites), Core Components [V], on **Adobe Managed Services**: Dispatcher/Apache, 1 author, 2 publishers [D]. AEM version not stated |
| Front end | Server-rendered WordPress themes. Mostly block editor (Gutenberg); Elementor on one site; one small Vue app (rjrt.com) [V] | Server-rendered AEM pages plus a large plain-JavaScript component bundle (87 components). **No React detected** [V] |
| Back end / APIs | WordPress itself. One custom REST API (rjrt.com ingredients) [V] | `brandsite-api` middleware [V]: Spring Boot [D] on AWS ECS Fargate [R], behind an AWS Application Load Balancer, publishing to Amazon EventBridge [D]. 133 endpoints in the front-end code, 65 used by the POC journeys [R] |
| Web server / CDN | nginx behind Imperva (CDN, WAF, bot protection) on all ten [V] | Imperva in front of www and api [V]. Imperva routes pages to the AEM dispatcher and API calls to the ALB [D] |
| Tag management | Google Tag Manager on 9 sites [V] | Adobe Launch (Tags) with Web SDK [V] |
| Analytics | GA4 (via GTM; direct on LiveWell); Microsoft Clarity on 8 sites [V] | Adobe Analytics via Web SDK; Adobe Target; AEP; Audience Manager ID sync [V]; Campaign [R] |
| Consent | OneTrust on 8 sites [V] | None [V] |
| Identity / login | None (public sites) [V] | Member login and SSO through the middleware; age/ID checks via Veratad; MFA [V] |
| Locales | English (US) only [V] | English (US) only [V] |
| RUM | Not detected | Adobe RUM (rum.hlx.page) already live [V] |

---

## 2. Reynolds corporate sites (Workstream 1)

### 2.1 Platform and hosting

- **CMS:** WordPress. All ten sites confirmed [V].
  - Version exposed on sfntc.com and livewellatrai.com: **7.1.5** (Dec 3).
  - On Nov 17, three sites exposed 7.1.4, so core was updated between the two checks [V].
  - The other sites hide the version.
- **Web server:** nginx (response header on all ten) [V].
- **CDN / WAF / bot protection:** Imperva (`X-CDN: Imperva`, Incapsula cookies) on all ten [V].
  - On Nov 11–12, eight sites were blocked from C&T's network. On Nov 17 and Dec 3, all ten were reachable.
- **Themes:** custom, one per site. No shared parent theme is visible [V].
- **SEO sitemaps:**
  - Yoast-style `sitemap_index.xml` on Modoral, RA, RJRT, SFNTC, Vapor and OIVI.
  - WordPress core `wp-sitemap.xml` on ASC, Science and RDRN.
  - None on LiveWell [V].
- **Locales:** English (US) only. No hreflang, translation plugins or `/es/` paths [V].

### 2.2 Per-site stack

All rows verified [V] (homepage Dec 3 plus the Nov 17 page scan).

| Site | Theme | Editor / builder | Notable plugins / libraries | Fonts & icons | Notes |
|---|---|---|---|---|---|
| modoralbrands.com | `modoral` | Block editor | — | Theme fonts | 9 pages + 2 posts. Has a search page. No age gate |
| reynoldsamerican.com | `reynolds-2026` | Block editor | 3D FlipBook plugin; jQuery 3.7.1; Slick and Swiper carousels; Vimeo player | Font Awesome Pro kit | Custom post types: news, people, flipbook. Header search, Media Center filter and search. LinkedIn Insight Tag |
| rjrt.com | `rjrt` | Block editor | jQuery 3.7.0 (Google CDN); **Vue.js** app for ingredients | Theme fonts | Custom REST API `ingredients/v1` (§2.4). Press-release post type |
| americansnuffco.com | `asc` | Block editor | — | Adobe Fonts (Typekit), Google Fonts | Root URL is a disclaimer screen; pages live under `/home/…` |
| sfntc.com | `sfntc-blocks` (block theme) | Site editor / blocks | — | Theme fonts | Disclaimer screen on every URL until a POST (`sfntc_enter=1`) sets a session |
| rjrvapor.com | `rjrvapor` | Block editor | — | Font Awesome Pro kit, Adobe Fonts | NY and WV disclosure pages. No age gate |
| reynoldsscience.com | `reynolds_science_2025` | Block editor + Genesis Blocks | WPFront Scroll Top; Swiper | Font Awesome Pro kit, Google Fonts | Custom post types: library-entry (110), conference (18), regulatory-filing; author taxonomy. Library has search and filter. Adobe built an EDS homepage in `AdobeDrago/reynoldsscience` |
| livewellatrai.com | `reynolds-livewell` | Block editor | jQuery 3.7.1 (ROC-Gems-2 plugin seen Nov 17) | Theme fonts | Single page. Links to ~20 benefit vendors and an Alight enrollment login |
| rightdecisionsrightnow.com | `rdrn` | **Elementor 4.3.5** | Gravity Forms (on a test page); Swiper | Google Fonts | 387 pages; branching lesson pages; custom post type and taxonomies (sidebar, grade, activity, page-segment) |
| ownitvoiceit.com | `ownitvoiceit` | Block editor + Genesis Blocks | Tailwind CSS utility classes; jQuery 3.7.0 | Google Fonts | 4 pages. Phone2Action "Take Action" button commented out |

### 2.3 Tags, consent and analytics

| Technology | Where | Notes |
|---|---|---|
| OneTrust (cookie consent) | 8 sites: all except reynoldsscience.com and livewellatrai.com [V] | One domain script ID per site (Appendix A) |
| Google Tag Manager | 9 sites: all except livewellatrai.com [V] | One container per site (Appendix A) |
| Google Analytics 4 | Via GTM; loaded directly on LiveWell (`G-ZM0B66V7VK`) [V] | |
| Microsoft Clarity | 8 sites: inline on 7, via GTM on rjrt.com [V] | Session recording |
| LinkedIn Insight Tag | reynoldsamerican.com (partner 6637418) [V] | |
| Adobe tags | None [V] | WS1 doesn't use Launch |

### 2.4 APIs and dynamic features

- **RJRT ingredients API** (WordPress REST, custom namespace) [V]:
  - Endpoints: `/wp-json/ingredients/v1/all`, `/brands`, `/brand-products`, `/ingredient-list`.
  - Consumed by a Vue.js app in the rjrt theme: tabs plus "brand family → brand style" dropdowns.
  - CORS reflects the request origin with credentials, so it already accepts calls from EDS preview hosts.
- **Search and listings** [V]:
  - Reynolds American: header search and the Media Center (category filter, keyword search, paging).
  - Reynolds Science: Library search and category filter.
  - Modoral: search page.
  - All run on WordPress search and query.
- **Forms:** Gravity Forms on a test page only (RDRN). No other submitting forms on the scanned pages [V].
- **Media** [V]:
  - Vimeo (RA); self-hosted MP4 (RA, ASC, RDRN); 3D FlipBook (RA, 3 pages).
  - 30+ linked PDFs across sites.
- **External portals (links only)** [V]:
  - Cybergrants (foundation applications), Alight (benefits login), careers.bat.com.
  - rjrtdocs.com, bat-science.com, Phone2Action (hidden).

### 2.5 Gates and access

- **Age gates:** none on any site, checked in both page code and browser [V].
- **Disclaimer screens** [V]:
  - sfntc.com: every URL, cleared by a POST that sets a session.
  - americansnuffco.com: root URL only, with a "Continue to site" link.
- **Logins:** none on the sites. Authentication happens only on the external portals [V].

### 2.6 Known unknowns (WS1)

- WordPress hosting provider, PHP version and database. Not visible from outside.
- Whether any site loads extra tags through GTM beyond Clarity (rjrt.com). Container contents weren't inspected.
- Font licences: Font Awesome Pro, Adobe Fonts and theme fonts.

---

## 3. Newport Pleasure (Workstream 2)

### 3.1 Platform and hosting

- **CMS:** Adobe Experience Manager (Sites) [V].
  - Signs: `/etc.clientlibs/…` client libraries, AEM grid (`aem-GridColumn`), Core Components markup (`cmp-*`), the Core Components data layer, Sling login (`sling.auth.redirect`), and user-generated content posted to `/content/usergenerated/…`.
  - **Deployment** [D]: Adobe Managed Services. Dispatcher/Apache in front of one author and two publish instances. The author and publishers also connect to the ALB, i.e. they call the middleware.
  - The AEM version isn't stated on the diagram or visible from outside; ask in the technical review (§6).
- **Release process:** page metadata exposes `git.build.branch` (e.g. `release/176-Nov-17-2026`), revision and build time [V]. A new front-end release shipped between Nov 30 and Dec 2 (bundle hashes changed) [V].
- **Authoring:**
  - AEM author per environment: `cms-dev`, `cms-qa`, `cms-stage` and `cms.raimktg.com`, referenced in the code [V].
  - UGC moderation tool in AEM author (stage screenshot) [R].
- **CDN / WAF / bot protection** [V]:
  - Imperva in front of `www` and `api` (`X-Iinfo` and `x-imperva-params` headers).
  - A bot-protection script is injected on every page.
  - Non-browser clients get a "Pardon Our Interruption" challenge.
- **Security headers** [V]:
  - HSTS (`max-age=31536000`).
  - **No Content-Security-Policy**.
  - HTML is sent `Cache-Control: no-cache, no-store`.
- **Service worker:** `resource-cache-service-worker.js`, active, caching login status (60 s) and profile responses. Config is in `/content/dam/scripts/config/newport-cache-config.json` [V].
- **Secure pages:** `/secure/*` pages return their full HTML to logged-out visitors (200), then redirect to `/?resource=…` in JavaScript (`secureAuto.js`) [V].
- **Locales:** English (US) only [V].

### 3.2 Front end

All items verified [V] (bundles as of Dec 3).

| Item | Detail |
|---|---|
| Component model | AEM Core Components markup plus 87 custom components, registered as plain JavaScript classes (`cmp-*`), e.g. registration, comments, poll, leaderboard, store locator, sweepstakes and the rewards (`cmp-lplus-*`) components |
| Framework | **No React, Preact or Vue detected** in `clientlib-all`, `clientlib-dependencies` or the Loyalty Plus bundle; `window.React` is undefined. (The background sections of the scope documents say "React front end"; that isn't supported.) |
| Bundles | `clientlib-all` (~3 MB), `clientlib-dependencies`, `loyaltyplus/clientlib-newport` (~175 KB), the AEM Core data layer, `secureAuto.js` (from DAM) |
| API client | axios-based client in `clientlib-all`: `secure*` / `anonymous*` methods, `site-key: newport`, `x-aem-path`, 30 s timeout, retries on throttling |
| Libraries | Video.js 7.22.0 (+ http-streaming 2.16.3), GSAP 3.15.1, FilePond 4.32.14, core-js polyfills; Colorbox and Juxtapose in `clientlib-dependencies` |
| jQuery | Not on the page globally. jQuery 3.6.0 from `code.jquery.com` loads only for the Veratad step in registration |
| Fonts | MyFonts-licensed web fonts (pageview counter `hello.myfonts.net` on every page); GT America family referenced in page styles |
| Data layers | `window.digitalData` (custom) and `window.adobeDataLayer` (AEM Core Components) |
| Site configuration | `<meta>` tags (`brandsiteApiEndpoint`, `brandsiteApiSiteKey`) and body `data-*` feature flags (`smsOptinEnabled`, `badgesEnabled`, `konyRedirectPath`, Google Maps key, etc.) |

### 3.3 Middleware: `brandsite-api`

| Item | Detail |
|---|---|
| Hosts | Production `api.newport-pleasure.com` [V]; stage `api-stage.raimktg.com` [R] |
| SSO hosts | `api.raimktg.com` (prod) [V]; `api-dev`, `api-qa`, `api-stage.raimktg.com`, `api.dev-aemwork.net` (referenced in `secureAuto.js`) [V] |
| Runtime | Spring Boot [D] on AWS ECS Fargate [R], behind an AWS Application Load Balancer (ALB) [D]. Swagger at `/swagger-ui/index.html` on stage [R] |
| Events | Publishes to **Amazon EventBridge** [D]. Consumers aren't shown, so POC writes (comments, votes, uploads, redemptions) may trigger downstream actions |
| Callers | Browsers (via Imperva → ALB) and AEM author and publish instances [D] |
| Surface | 133 endpoints in the front-end code; the POC journeys use 65 [R] |
| Areas | `/login/*`, `/profile/*`, `/registration/*`, `/ugc/*`, `/common/*`, `/rewards/*`, `/games/*`, `/offers/*`, `/dpp/*`, `/chat/*` [V] |
| Session | Session cookie on the API host, validated via `POST /login/status/v2`. Sign-in via `POST /login/soa-login` (FormData). Keep-alive via `/dpp/extend-session` [V]. Cookie name and lifetime unconfirmed (scope v0.4, #15) |
| Security | CSRF check on Origin/Referer; CORS with credentials [R] |

### 3.4 Systems behind the middleware

None of these are called directly from the browser, so none can be observed from outside. Each row gives its source.

| System | Where it runs | Role | Source |
|---|---|---|---|
| UGC database | ECOMM AWS account | Comments, likes, polls, surveys, contest entries; read by the AEM moderation tool | [D]; Aurora per Technical Guide [R] |
| SSO Login database | ECOMM AWS account | SSO sessions | [D]; Aurora per Technical Guide [R] |
| SOA webMethods (Software AG) | ECOMM AWS account | Integration layer between the middleware and ATCDB | [D] |
| ATCDB — Profile | Behind webMethods | Consumer profile (registration, profile-info) | [D] |
| ATCDB — Redemption | Behind webMethods | Redemption records | [D] |
| Arrowhead | External | **Redemption API** (the diagram labels it so); the front end also uses it for sweepstakes entries (`/ugc/enter-contest-arrowhead`) | [D]; [V] endpoint name |
| Loyalty Plus (Merkle) | External | Points, tiers, catalog, activity history | [D] |
| Brightcove API service | External | Called by the middleware (likely video view and tracking data); the player itself is called from the browser (§3.5) | [D] |
| Amazon EventBridge | Middleware AWS account | Event bus the middleware publishes to | [D] |
| AEM (dispatcher, publishers) | Adobe Managed Services | Content read by the middleware (B2B servlets) | [D]; [R] |

**On older documents but not on RAI's diagram.** Confirm these in the technical review (§6):

| System | Role in our documents | Source |
|---|---|---|
| Veratad | Age and identity verification (KBA, SSN, DCAM). Its browser SDK is verified [V]; its middleware link isn't shown | [R] |
| Neocurrency | Reward redemption and fulfillment. The diagram shows Arrowhead and ATCDB Redemption on the redemption path instead | [R] |
| Surgeon General Warning service | Quarterly images via `/common/warningcontent` (endpoint verified [V]) | [R] |
| Salesforce (Live Agent; contact form via `/chat/contact-form`) | Customer service | [V] browser side only |
| Coupons / offers system | `/offers/*` endpoints [V]; the call notes list "coupon integrations" separately from rewards | Call notes |

### 3.5 Third parties called from the browser

All items verified [V].

| Service | Used for |
|---|---|
| Veratad SDK (`vx-fe.idresponse.com`) + jQuery CDN | DCAM document-scan modal in registration |
| Amazon S3 (`<bucket>.s3.amazonaws.com`) | Direct upload of contest photos and videos, using policy fields from `/common/s3PolicyFields` |
| Google Maps Platform (Maps JS, Geocoding) | Store locator, content suppression by state, forgot-username ZIP lookup. Browser key in page data |
| Brightcove (players, edge API, boltdns CDN, metrics); YouTube; Vimeo | Video. View counts via `/common/track-video` and `/common/video-view-count` |
| Adobe Dynamic Media (`s7d2.scene7.com`); CloudFront | Rewards page images; catalog item images (`?$DM$` presets) |
| MyFonts | Web-font licence pageview counter |
| Salesforce Embedded Service / Live Agent | Customer chat (`cmp-chat-two`) |
| Adobe Experience Cloud | See §3.6 |

### 3.6 Martech

| Item | Detail |
|---|---|
| Adobe Launch (Tags) | Property `b57d62cd96da / 11fd78f7f360` [V] |
| Web SDK (alloy) | Datastream `108f339e-d4a9-4d4f-8694-4844f43271f5`; edge `rjreynolds.data.adobedc.net`; IMS org `02D9C50759DEA0920A495ED3@AdobeOrg` [V] |
| Launch extensions | Web SDK, Core, YouTube video tracking, Brightcove video tracking, Common Web SDK Plugins. **No ad pixels or third-party tags** [V] |
| Adobe Target | Via Web SDK (prefetch rule at page top; login rule sends profile data) [V] |
| Adobe Analytics, AEP | Via Web SDK (pre-login, post-login, flow, rewards, media and search rules) [V] |
| Audience Manager | ID sync via `adobedc.demdex.net` [V] |
| Adobe Campaign | [R]. No browser-side trace |
| Adobe RUM | `rum.hlx.page` on every page [V] |
| Consent manager | None [V] |

### 3.7 Compliance mechanisms

| Mechanism | How it works today |
|---|---|
| Surgeon General Warning | From the SGW service on every page; images rotate quarterly [V] |
| State-based content rules | Four places [V]: Adobe Target; `content-suppression` (allowed-states list, browser geolocation + Google reverse geocoding, falling back to the profile state); store locator (`styleRestrictedStates`); sweepstakes videos (`data-states`) |
| 21+ age verification | At registration via Veratad through the middleware [V] |
| DOJ warning | `cmp-doj-warning` component on the secure homepage [V] |

### 3.8 Mobile app and other channels

- **Native app:**
  - App prompt (`/common/app-usage-info`) and Kony redirect (`/common/kony-redirect`, `pwashortcut`).
  - SMS-keyword login (`/login/sms-keyword`).
  - Deep links (`rjrtnewport://com.rjrt.NewPort`).
  - The shared code also has deep links for Grizzly, Camel (The Oasis) and Pall Mall [V].
- **PWA:** the call notes describe Newport as a "PWA/AEM structure". The site has a service worker, a `pwashortcut` parameter on login and Kony redirects [V]. The PWA scope (manifest, install, offline) is to be covered in the technical review.
- **Shared multi-brand code:** the same front-end code references other RAI brands, so the component library is shared across brand sites [V].

### 3.9 Environments

| Environment | Site / author | API |
|---|---|---|
| Production | `www.newport-pleasure.com` [V]; author `cms.raimktg.com` [V] | `api.newport-pleasure.com` [V]; SSO `api.raimktg.com` [V] |
| Stage | `aem-stage.newport-pleasure.com` (seen in SGW image URLs) [R]; author `cms-stage.raimktg.com` [V] | `api-stage.raimktg.com` [R] |
| QA / Dev | `cms-qa`, `cms-dev.raimktg.com` [V] | `api-qa`, `api-dev.raimktg.com`; `api.dev-aemwork.net` [V] |

Lower environments sit behind Imperva with IP allowlisting [R].

### 3.10 Known unknowns (WS2)

- AEM version and dispatcher configuration. The deployment model is now known: Adobe Managed Services [D].
- Middleware runtime details (Java version, database engines and versions).
- What consumes the middleware's EventBridge events, and whether stage writes reach real downstream systems (emails, points, fulfillment).
- The redemption path: Arrowhead and ATCDB Redemption (diagram) versus Neocurrency (scope documents).
- Where Veratad and the SGW service sit (not on the diagram).
- Session cookie name, domain and lifetime on stage.
- The UGC moderation tool's APIs and how moderators sign in.
- Target activities that are running; Launch rules that read `adobeDataLayer`.

---

## 4. Across both workstreams

| Area | Reynolds (WS1) | Newport (WS2) |
|---|---|---|
| Edge | Imperva | Imperva |
| Tag manager | GTM | Adobe Launch |
| Consent | OneTrust (8 of 10) | None |
| Session recording | Microsoft Clarity (8 of 10) | None detected |
| Adobe Experience Cloud | None | Analytics, Target, AEP, Audience Manager, Campaign [R] |
| Authenticated users | None | Members (SSO, MFA, Veratad) |
| Custom APIs | 1 (ingredients) | `brandsite-api` (133 endpoints) |
| Content Security Policy | Not checked per site | None |

---

## 5. Target platform (for reference)

| Item | Detail |
|---|---|
| Delivery | Adobe Edge Delivery Services (aem.page / aem.live) |
| Authoring | Document Authoring (DA, da.live) and Experience Workspace |
| WS1 code | This project, `@adobe/aem-boilerplate` 1.3.0. No build step; devDependencies are lint only (ESLint 8, Stylelint). Blocks today: cards, columns, footer, fragment, header, hero, widget. Content source `content.da.live/ct-raf/bat-reynolds` |
| WS2 code | `AdobeDrago/newport-pleasure` (stock boilerplate) [R] |
| CSP (boilerplate) | `script-src 'nonce-aem' 'strict-dynamic'`, `require-trusted-types-for 'script'`, `frame-src 'self' https:` (from `head.html`) |
| Proposed for WS2 | Cloudflare Worker as a same-origin `/api/*` proxy to the middleware. Not yet agreed with RAI (scope v0.4, #9) |

---

## 6. Inputs pending from RAI (November Adobe–BAT call)

These actions from the call will replace [R] items and known unknowns with RAI's own answers. Owners are as recorded in the call notes.

| Input | Owner (call notes) | What it settles in this spec |
|---|---|---|
| Newport technical review with Reynolds architects and SMEs: APIs, PWA/AEM structure, rewards and coupon integrations, games, Target experiences, constraints | Vanya, Nissan / Tim | §3.3–3.10 known unknowns; the systems not on the diagram; the redemption path; EventBridge consumers |
| Newport documentation: component structure, APIs, integrations (loyalty, rewards, coupons, other external services) | Vanya | §3.2 component model; §3.4 systems; endpoint inventory |
| List of running Target experiences and what each does | Chris (asking Brandon) | §3.6–3.7: which state rules run in Target versus the three browser components |
| Lower-environment access: Atul's static IP whitelisted; read-only stage access | Nissan, Atul, Chris, Vanya | Lets [R] stage items (hosts, Swagger, cookies) be verified |
| Prototype KPIs: conversion efficiency, code reduction, component consolidation, effort saved versus manual conversion | Neil | Baselines in §7 |

## 7. Baselines for the prototype KPIs

Measured from outside, as starting points for Neil's KPIs. Confirm the definitions first: "conversion efficiency" could mean site-conversion effort or user conversion.

| KPI | WordPress prototype (Modoral) and WS1 | Newport (AEM) |
|---|---|---|
| Code reduction | Ten custom WordPress themes (one per site) plus plugins; Modoral uses its own `modoral` theme | Front-end JavaScript ~3.3 MB across `clientlib-all` (~3.0 MB), `clientlib-newport` (~175 KB) and `clientlib-dependencies` (~80 KB), plus `secureAuto.js` and the service worker [V] |
| Component consolidation | Ten themes → one shared block library (21 blocks planned for WS1) | 87 front-end components [V] → 17 committed POC blocks (24 with redemption) |
| Effort saved vs manual | Needs time tracking per page: EMA first-pass import versus hand-built pages | Needs time tracking per block: EDS rebuild versus estimated manual port |
| Performance (existing metric) | Lighthouse before/after per page | Lighthouse before/after; RUM already on the AEM site |

## Appendix A — Tag IDs found on the Reynolds sites (Nov 17) [V]

| Site | GTM container | OneTrust domain ID | Clarity |
|---|---|---|---|
| modoralbrands.com | GTM-WXC3KBX | 019299ab-875a-79f6-b03e-9a26846b9063 | Inline |
| reynoldsamerican.com | GTM-T2GHLL3 | eaae15f1-7301-4676-8568-8809bb93b7b0 | Inline |
| rjrt.com | GTM-565JDHV | 019299b1-70ef-7d3a-baff-05d6ac394cf6 | Via GTM |
| americansnuffco.com | GTM-PKSNNWH | 0192998b-8c5c-71de-9e9e-d54d795e4047 | Inline |
| sfntc.com | GTM-5MHZ9K4 | 019299bb-8d93-7053-89ee-2207c5c2a94f | Inline |
| rjrvapor.com | GTM-NLBWFFH | 019299ba-d770-79a4-ab56-3e7d3fa3d6a1 | Inline |
| reynoldsscience.com | GTM-53LXHXX | None | Not in page code |
| livewellatrai.com | None (GA4 G-ZM0B66V7VK) | None | None |
| rightdecisionsrightnow.com | GTM-MMXV9H73 | 019299bc-5a9f-7dd3-a52b-f67e9b1df793 | Inline |
| ownitvoiceit.com | GTM-55FW6NT | 019299bc-16f1-7114-a94e-5b5d28ca9798 | Inline |

## Appendix B — Related documents

- `WS1_Reynolds_Corporate_Sites_EDS_Scope_v0.2.docx` — WS1 scope with validation findings
- `sitemap-inventory.csv` — 921 Reynolds URLs from the sitemaps
- `Newport_Pleasure_EDS_Scope_Document_v0.4.docx` — current WS2 scope
- WS2 Newport Pleasure — EDS Technical Guide (Nov 18) — endpoint inventory and session detail
