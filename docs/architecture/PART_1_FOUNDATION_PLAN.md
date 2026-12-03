# MARK 16 — CineWiki
# Part 1: Project Foundation & Technical Architecture

**Document:** `docs/architecture/PART_1_FOUNDATION_PLAN.md`  
**Project code:** MARK 16  
**Project name:** CineWiki  
**Project owner:** Aman Kumar (`@thevloger2024`)  
**AI development and code-writing assistant:** ChatGPT (OpenAI)  
**Repository:** https://github.com/thevloger2024/mark16  
**Planning review date:** 3 December 2026  
**Status:** Planning baseline — implementation has not started

---

## 1. Purpose of Part 1

Part 1 establishes the technical foundation on which all later CineWiki features will be built. It is not the complete website and it does not claim that the catalogue, search engine, user community, or admin panel already exists.

At the end of Part 1, the project should have:

- A reproducible Rust development environment and Cargo project.
- A working Leptos application foundation with server-side rendering (SSR) and browser hydration.
- An Axum/Tokio HTTP server.
- A PostgreSQL connection layer implemented with SQLx.
- A controlled database migration process.
- Environment configuration, structured logging, central error handling, and basic security controls.
- A minimal, working CineWiki application shell and health endpoint.
- The initial image-source/rights data model and provider integration boundaries.
- Automated checks and tests in GitHub Actions.
- Setup, architecture, and deployment documentation.

Part 1 is complete only when the project compiles, tests, runs locally, connects to PostgreSQL, and passes the defined verification checklist.

## 2. Product and engineering principles

1. **Rust-first:** application logic is written in Rust. Leptos compiles browser-side Rust to WebAssembly. HTML and CSS remain necessary web technologies; no separate React/Next.js frontend is planned.
2. **Free-first:** choose free and open-source software and free service tiers wherever practical. Do not introduce a paid API, paid software subscription, paid hosting plan, or paid upgrade without the project owner's explicit approval.
3. **No false promise of unlimited free hosting:** third-party free tiers have quotas, sleep policies, availability limits, and terms that can change. CineWiki must remain portable if a provider changes or removes its free plan.
4. **Rights-aware media:** never use a poster or portrait merely because it is visible online. Store the source, creator, exact licence, attribution, and approval status for every displayed third-party image.
5. **Commercial flexibility:** prefer image licences that permit commercial reuse (for example Public Domain, CC0, or CC BY after item-level checks). Avoid non-commercial-only assets so future advertising or sponsorship does not automatically invalidate the image plan.
6. **Modular monolith:** keep one deployable application with clearly separated modules. Do not add microservices until real scale or operational needs justify them.
7. **SEO and accessibility:** use SSR, semantic HTML, descriptive page metadata, keyboard-friendly controls, and responsive layouts.
8. **Security by default:** keep secrets out of Git, validate untrusted input, use parameterized database queries, and protect authentication and admin routes.
9. **Source traceability:** record where imported data and media came from. Do not scrape, bypass rate limits, or represent unverified information as verified.
10. **Small verified changes:** implement and test one logical file/change at a time; commit only verified changes.

## 3. Technical stack decisions

| Area | Selected technology | Purpose |
|---|---|---|
| Primary language | Rust stable toolchain | Main application and backend logic |
| Full-stack UI | Leptos | Components, reactive UI, SSR, hydration, server functions |
| HTTP server | Axum | HTTP routing, request handling, middleware |
| Async runtime | Tokio | Server and asynchronous work |
| Database | PostgreSQL | Relational source of truth |
| Rust database layer | SQLx | Connection pool, parameterized queries, migrations |
| Leptos build tooling | cargo-leptos | Development and production build workflow |
| Browser target | `wasm32-unknown-unknown` | Browser-side Leptos/WebAssembly build |
| Styling | Plain CSS initially | No paid styling service or required CSS framework |
| Version control | Git + GitHub | Source history and backup |
| CI | GitHub Actions | Format, lint, build, and test checks |
| Local database | Existing local PostgreSQL installation, using a separate CineWiki database | Development and integration testing |
| Candidate hosted database | Neon Free | Initial hosted PostgreSQL evaluation |
| Preview hosting candidate | Render Free | Preview/hobby testing only; not assumed production-ready |

### 3.1 Version policy

Use mutually compatible stable releases at implementation time. Do not copy old version numbers from tutorials without checking current compatibility.

- Record the Rust toolchain in `rust-toolchain.toml`.
- Keep `Cargo.lock` in Git for repeatable application builds.
- Pin direct dependency versions in `Cargo.toml` according to the selected compatible release set.
- Upgrade dependencies deliberately and run the complete test suite after upgrades.
- Do not use nightly Rust unless a required feature cannot be delivered on stable Rust and the reason is documented.

### 3.2 Why Leptos + Axum

Leptos supports browser rendering, server-side rendering, and hydration. Its Axum integration provides a conventional native Tokio/Axum deployment path. This suits a search-oriented information website where initial HTML rendering and individual entity URLs matter.

The browser receives HTML from SSR and hydrates interactive parts using compiled WebAssembly. HTML and CSS are still part of the website, but application logic remains Rust-first.

### 3.3 Why PostgreSQL + SQLx

CineWiki has many related entities: films, people, credits, series, awards, countries, users, reviews, images, and rights records. PostgreSQL provides relational constraints and transactions for these relationships. SQLx provides asynchronous PostgreSQL access from Rust.

Use parameterized queries. Introduce schema changes through versioned SQL migrations, not undocumented manual edits. Use SQLx compile-time query checking where practical; make the build reproducible for local and CI environments.

## 4. System architecture

The intended request path is:

1. A visitor opens a CineWiki URL.
2. Leptos renders the requested page on the server when SSR is required.
3. Axum receives and routes the HTTP request.
4. The relevant application module validates and processes the request.
5. A repository/data-access layer uses SQLx to query PostgreSQL.
6. The server returns rendered HTML or a response payload.
7. Leptos hydrates the page in the browser to provide interactive behaviour.

Logical architecture:

```text
Visitor Browser
    |
    v
Leptos UI (Rust + SSR + WASM hydration)
    |
    v
Axum HTTP Server + Tokio
    |
    v
Application Modules
    |-- Search
    |-- Films
    |-- People
    |-- Series
    |-- Awards / Country
    |-- News
    |-- Images & Rights
    |-- Users / Community
    |-- Box Office
    |-- Admin
    |
    v
SQLx Repositories and Migrations
    |
    v
PostgreSQL
```

This is a **modular monolith**, not a microservice system. Modules have defined responsibilities and communicate through explicit application/service interfaces. Only one application deployment is required initially.

## 5. Frontend foundation

The eventual public navigation is:

- Home
- Films
- Actors
- Series
- Awards
- Oscars
- Country
- News
- Box Office

Other page groups include:

- Search and search results.
- Film details and related-film pages.
- Actor/person profiles and filmography.
- Series, seasons, and episode pages.
- Country, award, and nominee/winner pages.
- News article pages.
- User registration, login, and profiles.
- Admin-only management pages.

Part 1 creates only the application root, route foundation, shared layout placeholder, error/loading states, and an initial page. The final classic black design belongs to Part 2. Detailed pages and working feature flows belong to their respective later parts.

### Frontend rules

- Internal navigation should not trigger unnecessary full-page reloads.
- Each public content page must have a stable, shareable URL.
- Direct navigation to a URL must work, not only navigation from the homepage.
- Use SSR for crawlable public content pages.
- Use semantic HTML, sensible heading order, image alternative text, and keyboard-accessible controls.
- Keep CSS in project-controlled files; no paid UI kit is required.
- Prefer system fonts or appropriately licensed open fonts. Check each font's licence before bundling it.

## 6. Backend module boundaries

| Module | Responsibility |
|---|---|
| `config` | Environment parsing and validated settings |
| `server` | Axum server, router, shared state |
| `middleware` | Request IDs, security headers, rate limits, request handling |
| `auth` | Authentication foundation; full feature later |
| `users` | User/profile operations |
| `films` | Film catalogue operations |
| `people` | Actors, directors, writers, and other people |
| `series` | Series, seasons, and episodes |
| `search` | Search interfaces and later search implementation |
| `awards` | Award, category, nomination, and winner operations |
| `news` | Editorial content and approval workflows |
| `images` | Image discovery, provider adapters, rights metadata |
| `box_office` | Box-office records and reporting |
| `admin` | Admin-only operations and moderation |
| `database` | Pool, repositories, models, migration integration |
| `errors` | Typed application errors and safe HTTP responses |
| `logging` | Structured logs and redaction helpers |
| `utils` | Small shared helpers; avoid dumping unrelated logic here |

Part 1 creates only the common foundation and the interfaces needed for later modules. It does not implement every module's business functionality.

## 7. Database architecture

PostgreSQL is the central structured data store. Proposed future data groups are:

| Area | Planned records/tables |
|---|---|
| Accounts | users, profiles, sessions, roles |
| Films | films, genres, languages, film_genres |
| People | people, person_details |
| Credits | credits, cast/crew roles, film_credits |
| Series | series, seasons, episodes, episode_credits |
| Geography | countries and country relationships |
| Awards | awards, categories, ceremonies, nominations, winners |
| News | articles, article_sources, approval_records |
| Box office | box_office_records, markets/territories |
| Community | ratings, reviews, follows, watchlists |
| Images and rights | images, image_sources, image_permissions, attribution records |
| System | audit_logs, application_settings, migration history |

### Database rules

- Use stable internal primary keys.
- Preserve external provider identifiers in dedicated source/mapping fields or tables; do not use a provider's ID as the only internal identity.
- Use foreign keys for real relationships.
- Add unique constraints and indexes based on actual query patterns.
- Use transactions for multi-record changes.
- Use UTC timestamps consistently.
- Keep private user/session data out of public queries.
- Introduce all schema changes with numbered SQLx migrations.
- Avoid creating the complete content catalogue schema prematurely; implement feature tables alongside Parts 5–11 after their detailed requirements are reviewed.

### Part 1 database scope

Part 1 creates the connection pool, safe configuration, migration runner, a minimal system/health migration if needed, and integration tests. It does not populate the full film/people catalogue.

## 8. Free hosting and deployment strategy

The project must not require a paid plan to build or run locally. Hosted free tiers are candidates, not permanent guarantees.

### 8.1 Local development

Use the PostgreSQL installation already available on the owner's Windows laptop, creating a **separate CineWiki development database**. Do not alter other project databases. Rust, Cargo, Git, and VS Code are free development tools.

Local environment values live in an ignored `.env` file. Commit only `.env.example` with placeholder values.

### 8.2 Neon Free — hosted PostgreSQL candidate

Neon is the selected candidate for an initial hosted PostgreSQL database because it offers a $0 Free plan. The reviewed plan information in December 2026 lists quotas including 100 CU-hours per project per month, 1 GB storage per project, and 5 GB monthly public network transfer per project; quotas and features can change, so verify the live dashboard and official plan page before creating a project.

Neon Free is suitable for development, testing, and a small early workload within quota. It is not unlimited database hosting, and no uptime/SLA or long-term suitability should be assumed. Add data-export/backup procedures and monitor storage, compute, and transfer use.

Official plan details:
- https://neon.com/pricing
- https://neon.com/docs/introduction/plans

### 8.3 Render Free — preview only

Render currently offers a free web-service tier for testing and hobby projects. Important restrictions include:
- Services spin down after 15 minutes without inbound traffic and may take about a minute to wake.
- The filesystem is ephemeral; local uploaded files and local databases must not be stored there.
- 750 free instance hours are granted per workspace per calendar month.
- Free services have bandwidth/build-pipeline limits.
- Render explicitly says its Free instances should not be used for production applications.

Therefore, Render Free may be used for a preview/demo deployment if the Rust build and runtime are verified. **It is not approved as CineWiki's dependable production host.**

Official details:
- https://render.com/docs/free
- https://render.com/docs/faq

### 8.4 Production hosting decision is deliberately open

A genuinely free, reliable, persistent, always-on host for a conventional Rust + Tokio/Axum application is not guaranteed. Do not claim otherwise. Keep the application portable and, before a public production launch, evaluate only currently available $0 hosting options that explicitly support the required Rust runtime, database connectivity, HTTPS, persistent external database access, and adequate quotas.

Cloudflare's free edge platform may be evaluated separately, but it has a different WebAssembly/Fetch runtime model. Do not assume a native Tokio/Axum binary can be deployed there unchanged. Any edge adapter or architecture change must be tested before adoption.

### 8.5 Domain

Do not buy a custom domain in Part 1. Use a provider subdomain for previews if needed. If the owner already controls a domain, DNS can be evaluated later. A domain is not required to compile or develop CineWiki.

### 8.6 No accidental charges

- Do not enable paid upgrades or paid add-ons.
- Do not enter a payment method unless strictly required and explicitly approved.
- Monitor quotas and configure usage alerts where the free plan supports them.
- If a free limit is reached, pause or optimise; do not silently switch to paid service.
- No paid service is a mandatory dependency of the source code.

## 9. Free data and image source strategy

CineWiki uses a free-first, rights-aware, commercially flexible source strategy. Images are not approved merely because a search engine can display them.

### Selected discovery/reference sources

| Source | Intended role | Conditions |
|---|---|---|
| Wikimedia Commons | Primary image discovery | Verify each file's own licence, author, source page, attribution, and restrictions |
| Openverse | Secondary openly licensed image discovery | Free API access; respect authentication/rate limits and the original source's licence |
| Wikidata | Structured identifiers and metadata references | Structured data is CC0; linked images have separate licences |
| Library of Congress | Supplementary historical material | Review the item-level rights/advisory statement; do not assume every item is unrestricted |
| Studio/distributor press material | Selected official posters, key art, stills, portraits | Use only after written permission covering the actual CineWiki use |

### Licence policy

Normally acceptable after individual verification:
- Public Domain
- CC0
- CC BY, with all required credit and licence information

Requires case-by-case review:
- CC BY-SA and any licence with share-alike or other additional conditions
- Institutional/government collections with item-level restrictions
- Studio press-kit assets with written conditions

Do not use by default:
- CC BY-NC or other non-commercial-only licences, because the project's future advertising/sponsorship model is not closed
- CC BY-ND where the intended use may require modification/adaptation
- Images with missing or contradictory licence information
- Google Images thumbnails, Pinterest posts, fan-site images, or scraped links without a valid rights basis
- External image URLs where hotlinking/embedding is prohibited

An open licence does not automatically settle privacy, publicity/personality, trademark, or third-party rights. If the rights position is unclear, reject the image.

### Provider-specific implementation rules

**Wikimedia Commons**
- Use the MediaWiki API and ImageInfo/ExtMetadata to retrieve file metadata where available.
- Send a meaningful User-Agent that identifies CineWiki and provides a contact method.
- Keep concurrency at or below the published limit (currently no more than three concurrent requests in the reviewed guidance).
- Honour HTTP 429 and Retry-After responses.
- Cache results and avoid repeated queries for the same file.
- Treat machine-readable licence metadata as a starting point; open the file description page for verification.

**Openverse**
- Use its documented API; anonymous access is available, and registered application credentials can provide higher standard limits.
- If registered, keep client secrets on the server and out of Git.
- Read rate-limit response headers and back off on 429 responses.
- Do not scrape Openverse or bypass pagination/search limits.
- Verify the original provider's licence record for each candidate image.

**Wikidata**
- Use structured identifiers and carefully bounded SPARQL queries.
- Set a descriptive User-Agent.
- Avoid relying on live SPARQL requests for every visitor page view.
- Cache imported metadata and respect query timeouts, processing limits, and 429/Retry-After.

**Library of Congress**
- Use the documented public API and item records.
- Use only records whose rights statements permit the intended reuse; retain a link to the item record.

**Studio permission**
- Store the approval email or licence reference, specific assets/titles covered, permitted placement, credit wording, territories, term, and restrictions.
- No blanket permission is inferred from an acknowledgement, redirection, request for more information, or automatic reply.

### Current email permission status

The connected Gmail review found 80 CineWiki-related sent threads and 12 relevant incoming threads. The reviewed responses did **not** grant blanket or asset-specific permission to publish posters or portraits.

- mk2 Films asked for more context; no approval.
- Warner Bros. Clip & Still Licensing directed the request to Feature Publicity/MediaPass; no approval.
- NBCUniversal said film assets require licensing and actor/music rights may need separate clearance.
- Lucasfilm declined the requested Star Wars and Indiana Jones material.
- Sony Pictures redirected the inquiry to its publicity portal; no approval from the replying department.
- HBO Licensing said that team does not handle the request; no approval.
- Netflix Legal supplied general routing information; no approval.
- FilmOn messages to the group address were undeliverable.

**Confirmed permissions in the reviewed correspondence: 0.** Review future replies individually before adding any asset to CineWiki.

### Image record fields

Every candidate/approved image should store:
- `image_id`
- `entity_type` and `entity_id`
- `provider`
- `source_url` (original file/landing page)
- `image_url` (direct URL, only where use/hotlinking is allowed)
- `creator` / photographer
- `license_name` and `license_url`
- `attribution_text`
- `rights_notes`
- `rights_status`
- `verified_at`
- `reviewed_by`
- `permission_reference` (when applicable)

Suggested statuses:
- `pending`
- `verified_open_license`
- `written_permission`
- `rejected`
- `expired_or_unavailable`

Only `verified_open_license` and `written_permission` records may be displayed. If no suitable image exists, show a CineWiki-created placeholder. Do not copy an unlicensed poster to fill a gap.

Do not download/re-host third-party images unless the licence and provider terms expressly allow it. Prefer source URLs and authorised remote delivery. Build provider adapters so a source can be replaced without rewriting the UI.

Full policy:
- [IMAGE_SOURCING_POLICY.md](../IMAGE_SOURCING_POLICY.md)

## 10. Authentication and security foundation

Part 1 defines and establishes shared security primitives; full account features are implemented later.

Planned controls:
- Password hashing with Argon2id when local password authentication is implemented.
- Server-managed sessions stored in a persistent database, not solely in process memory.
- Cookies configured with HttpOnly, Secure in production, and an appropriate SameSite setting.
- Role-based authorization for admin routes.
- Server-side validation for all untrusted input.
- SQLx bound parameters; never concatenate user input into SQL.
- CSRF protection for state-changing cookie-authenticated requests.
- Explicit CORS allow-list; no wildcard credentialed CORS.
- Sensible request/body size limits.
- Rate limits for login, search abuse, and sensitive endpoints.
- Security headers and a considered Content Security Policy.
- Structured logs with credentials, tokens, passwords, session IDs, and sensitive user data redacted.
- Generic public error responses; detailed diagnostics stay in server logs.
- No secrets, private keys, database URLs, or OAuth client secrets in the public repository.

Do not introduce an external paid authentication provider. Authentication implementation and any email-verification delivery provider must be evaluated in the relevant later part; Part 1 does not depend on a paid email/SMS service.

## 11. Error handling, logging, health, and resilience

Part 1 should create:
- A central typed error model.
- Safe mapping from internal errors to HTTP responses.
- Structured tracing/logging with request IDs.
- Health endpoint for application liveness.
- Readiness/database health check that does not expose credentials or internal details.
- Graceful shutdown handling.
- Timeouts for outbound API calls.
- Bounded concurrency for external providers.
- Retry with backoff only for retryable responses; respect Retry-After.
- A fallback UI when third-party data or image providers are unavailable.

Do not make public page rendering fail completely just because an optional image provider is unavailable.

## 12. Proposed repository structure

The final exact layout will follow the compatible official Leptos/Axum project template selected during implementation. The intended logical structure is:

```text
mark16/
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── .gitignore
├── .env.example
├── README.md
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── policies/
├── migrations/
├── public/
│   └── assets/
├── style/
│   └── main.css
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── app.rs
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   ├── server/
│   │   ├── routes/
│   │   ├── middleware/
│   │   └── state.rs
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── films/
│   │   ├── people/
│   │   ├── series/
│   │   ├── search/
│   │   ├── awards/
│   │   ├── news/
│   │   ├── images/
│   │   ├── box_office/
│   │   └── admin/
│   ├── database/
│   │   ├── connection.rs
│   │   ├── models/
│   │   └── repositories/
│   ├── config/
│   ├── errors/
│   ├── logging/
│   └── utils/
└── .github/
    └── workflows/
        └── ci.yml
```

Do not create empty folders/modules just to match a diagram. Add files when they have a real responsibility. Use `.gitattributes` to keep consistent line endings for SQL migrations where needed.

## 13. Part 1 execution stages

Implementation is split into small, verifiable stages:

1. **Specification and decisions:** add this document, link it from the README, and record material decisions.
2. **Rust environment:** verify stable Rust, Cargo, rustfmt, Clippy, target support, and cargo-leptos.
3. **Cargo foundation:** create the Leptos/Axum project using a compatible official starter/template; commit Cargo.lock.
4. **Leptos frontend:** establish app root, SSR/hydration setup, base route, and error/loading boundaries.
5. **Axum server:** establish router, state, health endpoint, request ID, graceful shutdown, and server configuration.
6. **PostgreSQL/SQLx:** create the separate local database, connection pool, migration runner, minimal system schema, and database integration test.
7. **Configuration:** parse environment variables, validate required values, create .env.example, and confirm .env is ignored.
8. **Shared services:** central errors, tracing, validation helpers, outbound HTTP client policy, and baseline security middleware.
9. **Application shell:** create a minimal working CineWiki page and placeholder navigation; final visual design is Part 2.
10. **Image foundation:** define provider interfaces, image/rights record model, placeholder fallback, and documentation. Full discovery/import workflow is not required in Part 1.
11. **Testing and CI:** configure GitHub Actions with format, Clippy, build, and tests; use a temporary PostgreSQL service for DB integration tests.
12. **Documentation and verified backup:** document local setup, environment values, build/test commands, and the limits of any preview deployment.

### Working method

- Implement one logical change/file at a time where practical.
- Fetch/review the current GitHub file before editing it.
- Commit a new or changed file with a descriptive commit message.
- Run relevant local checks after code changes.
- Do not mark a stage complete without its verification result.
- Do not commit secrets, generated database contents, private image downloads, or user data.

## 14. Required tests and completion criteria

Part 1 is complete only when all applicable checks pass:

| Check | Acceptance condition |
|---|---|
| `cargo check --all-targets` | Successful |
| `cargo fmt --check` | Successful |
| `cargo clippy --all-targets --all-features -- -D warnings` | Successful, or any justified exception documented |
| `cargo test` | All unit tests pass |
| Release build | Successful |
| Leptos SSR | Initial page returns rendered HTML |
| Hydration | Browser-side interactive Rust/WASM code loads without fatal errors |
| Axum | Server starts and serves the app |
| Health endpoint | Returns expected healthy status |
| PostgreSQL | Local connection succeeds |
| Migrations | Apply successfully to a clean test database |
| Database test | Basic read/write integration test passes |
| Configuration | Missing/invalid required configuration fails safely with useful diagnostics |
| Secrets | No real secrets committed |
| GitHub Actions | Required CI workflow is green |
| Documentation | Fresh setup and run instructions are complete |
| Preview deployment | Only if a free compatible host passes verification; Render Free is not considered production approval |

If a check cannot run because a required local tool or account is unavailable, record the exact blocker; do not claim it passed.

## 15. Explicit exclusions from Part 1

The following complete features are not part of Part 1:

- Final black/classic UI and full design system — Part 2.
- Complete homepage and discovery sections — Part 3.
- Full search engine — Part 4.
- Complete film catalogue and detail pages — Part 5.
- Actor/person profiles and filmographies — Part 6.
- Series/seasons/episodes — Part 7.
- Awards/Oscars/country catalogue — Part 8.
- News publication and box-office module — Part 9.
- Full registration, profile, follow, rating, review, and watchlist experience — Part 10.
- Full admin dashboard and content workflows — Part 11.
- Production launch, performance hardening, and long-term hosting decision — Part 12.

No AI assistant or AI feature is planned as part of the CineWiki product. ChatGPT is used only as a development assistant.

## 16. Cost-control rules

- Keep the application buildable and testable locally without paid services.
- No paid API is required for the core app foundation.
- No paid stock image subscription.
- No paid hosting/database upgrade without explicit approval.
- No custom domain purchase in Part 1.
- Use public GitHub Actions runners for the public repository's CI; review GitHub's current usage rules before enabling additional products or paid features.
- Use provider quotas carefully and provide a graceful fallback when a provider is unavailable.
- Keep backups under the owner's control; do not treat GitHub as a database backup system.
- Do not store large media collections in a free ephemeral application filesystem.
- If all currently available free production hosts fail the required checks, keep the project locally runnable and use only a clearly labelled preview until a suitable no-cost hosting option is verified.

## 17. Relationship to the overall CineWiki roadmap

| Part | Main scope |
|---|---|
| 1 | Project foundation and architecture |
| 2 | Classic black UI design system |
| 3 | Homepage and navigation |
| 4 | Search engine |
| 5 | Films database and pages |
| 6 | Actors and people |
| 7 | Series, seasons, and episodes |
| 8 | Awards, Oscars, and countries |
| 9 | News and box office |
| 10 | Accounts and community |
| 11 | Admin panel and content management |
| 12 | Testing, security hardening, deployment, and launch |

Parts may share infrastructure, but each part must have its own acceptance criteria and must not silently expand the scope of Part 1.

## 18. Research references

The following official documentation was consulted for this plan. Product limits and policies can change; re-check the linked official pages before implementation or account creation.

### Rust and application framework
- Rust: https://www.rust-lang.org/
- The Leptos Book: https://book.leptos.dev/
- Leptos-Axum integration: https://docs.rs/leptos_axum/latest/leptos_axum/
- Axum: https://docs.rs/axum/latest/axum/
- Tokio: https://tokio.rs/
- SQLx: https://github.com/launchbadge/sqlx
- SQLx migrations: https://docs.rs/sqlx/latest/sqlx/macro.migrate.html
- PostgreSQL: https://www.postgresql.org/

### Free hosting and database plan limits
- Render Free services and limitations: https://render.com/docs/free
- Render FAQ: https://render.com/docs/faq
- Neon pricing: https://neon.com/pricing
- Neon plan documentation: https://neon.com/docs/introduction/plans

### Free CI
- GitHub Actions runner selection and public-repository runner policy: https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job

### Images and metadata
- Wikimedia API access policy: https://www.mediawiki.org/wiki/Wikimedia_APIs/Access_policy
- Wikimedia API rate limits: https://www.mediawiki.org/wiki/Wikimedia_APIs/Rate_limits
- Wikimedia ImageInfo API: https://www.mediawiki.org/wiki/API:Imageinfo
- Wikimedia Commons machine-readable metadata: https://commons.wikimedia.org/wiki/Commons:Machine-readable_data
- Openverse API: https://api.openverse.org/v1/
- Openverse API documentation: https://docs.openverse.org/
- Wikidata Query Service manual: https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual/en
- Wikidata licensing: https://www.wikidata.org/wiki/Wikidata:Licensing
- Library of Congress API: https://www.loc.gov/apis/
- Library of Congress Free to Use and Reuse: https://www.loc.gov/free-to-use/

### Project's own media policy
- [CineWiki Image Sourcing Policy](../IMAGE_SOURCING_POLICY.md)

---

## 19. Final decision summary

The approved Part 1 architecture baseline is:

**Rust + Leptos + Axum + Tokio + PostgreSQL + SQLx**, implemented as a modular monolith with SSR and WebAssembly hydration.

Development and tests use the owner's local tools and local PostgreSQL. Neon Free is the candidate hosted PostgreSQL service, within its current quotas. Render Free is allowed only for preview/hobby testing, not approved as dependable production hosting. The production hosting destination remains an open decision until a compatible, genuinely no-cost option is verified.

Image discovery uses Wikimedia Commons, Openverse, Wikidata references, and selected Library of Congress records, subject to item-level licensing and rights checks. Studio assets require written permission. No unverified image is published.

**Part 1 remains in planning status until the implementation stages and all required completion tests have been completed.**


---

## 20. Part 1 task board

This task board is the working checklist for Part 1. Complete tasks in order unless a task is explicitly marked independent. Normally keep only one task active at a time.

### Status definitions

- [ ] **Not started** — work has not begun.
- [~] **In progress** — work is actively being completed.
- [!] **Blocked** — a named blocker prevents progress.
- [x] **Done** — acceptance criteria passed and evidence was checked.

A task must not be marked Done merely because files were written or committed. The build, test, or manual evidence specified in its acceptance criteria must be checked first.

### Task overview

| Task ID | Task name | Depends on | Status | Completion evidence |
|---|---|---|---|---|
| P1-T01 | Confirm and link project specification | None | Done | README links to this plan and image policy |
| P1-T02 | Audit local development environment | T01 | Tool/version audit recorded |
| P1-T03 | Prepare Rust toolchain and WASM target | T02 | Stable Rust, Cargo, rustfmt, Clippy and target verified |
| P1-T04 | Establish repository hygiene and CI baseline | T01 | Ignore rules and CI baseline checked |
| P1-T05 | Create compatible Leptos/Axum Cargo scaffold | T03, T04 | Clean Cargo build |
| P1-T06 | Build Leptos SSR and hydration foundation | T05 | Initial route renders and hydrates |
| P1-T07 | Build Axum server and health endpoints | T05 | Server starts and health checks respond |
| P1-T08 | Add configuration, errors, logging and security baseline | T05, T07 | Config/error/security tests pass |
| P1-T09 | Prepare isolated local PostgreSQL database | T02 | Separate CineWiki DB connection succeeds |
| P1-T10 | Add SQLx pool and migration foundation | T05, T08, T09 | Clean migration and DB integration test pass |
| P1-T11 | Add image-source and rights foundation | T05, T08 | Rights model and safe placeholder fallback tested |
| P1-T12 | Assemble initial CineWiki application shell | T06, T07, T08 | Browser displays working initial app shell |
| P1-T13 | Complete automated checks and CI | T06–T12 | Required checks pass locally and in GitHub Actions |
| P1-T14 | Complete setup documentation and Part 1 review | T13 | Fresh setup instructions verified; Part 1 acceptance signed off |

Current status: P1-T01 is Done after the README links were added and verified. P1-T02 through P1-T14 are Not started. The Rust application foundation is not yet implemented.

### P1-T01 — Confirm and link project specification

**Goal:** Make the Part 1 plan easy to find and keep the project documentation consistent.

Subtasks:
- [x] Keep this document as the Part 1 source of truth.
- [x] Confirm the Image Sourcing Policy link resolves.
- [x] Add the README link to this Part 1 plan and the image policy.
- [x] Update the README technology/development summary and planning status.

Acceptance criteria:
- README links to this plan and the image policy. **Verified.**
- The Part 1 plan and README do not claim the application has already been built. **Verified.**
- Both documentation links open on GitHub. **Verified by fetching the files.**

### P1-T02 — Audit local development environment

**Goal:** Check what is already installed before asking the owner to install anything.

Subtasks:
- [ ] Check Windows version and architecture.
- [ ] Check Git installation and version.
- [ ] Check VS Code availability.
- [ ] Check Rust/Cargo availability without changing existing installations.
- [ ] Check whether the WebAssembly target is installed.
- [ ] Check local PostgreSQL availability and version.
- [ ] Check available disk space and project folder location.
- [ ] Record missing tools and exact versions in setup notes.

Acceptance criteria:
- A short environment audit is recorded.
- Existing PostgreSQL databases belonging to other projects are not changed.
- No duplicate installation is performed unnecessarily.

### P1-T03 — Prepare Rust toolchain and WASM target

**Goal:** Make the laptop ready to build the selected stable Rust/Leptos application.

Subtasks:
- [ ] Install or select the stable Rust toolchain only if required.
- [ ] Verify rustc and Cargo.
- [ ] Verify rustfmt and Clippy components.
- [ ] Add the wasm32-unknown-unknown target.
- [ ] Install/verify cargo-leptos using current compatible official instructions.
- [ ] Record toolchain selection in rust-toolchain.toml when the project scaffold exists.

Acceptance criteria:
- All required tools report expected versions.
- A minimal test target build works.
- No nightly toolchain is introduced without a documented reason.

### P1-T04 — Establish repository hygiene and CI baseline

**Goal:** Protect the public repository and prepare repeatable build checks.

Subtasks:
- [ ] Review the existing .gitignore.
- [ ] Ensure .env, local databases, build output, logs, and private uploads are excluded.
- [ ] Create .env.example later with placeholders only; never store real secrets.
- [ ] Add .gitattributes if line-ending consistency needs it.
- [ ] Create a minimal GitHub Actions workflow after the Cargo project exists.
- [ ] Use standard public-repository runners and avoid paid CI products.

Acceptance criteria:
- A test secret placed in a local .env file is not included in Git changes.
- CI workflow syntax is valid.
- CI does not require paid credentials or paid services.

### P1-T05 — Create compatible Leptos/Axum Cargo scaffold

**Goal:** Create the smallest supported Rust full-stack application using mutually compatible stable dependencies.

Subtasks:
- [ ] Check current official Leptos/Axum starter documentation.
- [ ] Select and document compatible crate versions.
- [ ] Create the Cargo package and target structure.
- [ ] Add Leptos, leptos_axum, Axum, Tokio, and only dependencies actually needed.
- [ ] Generate and commit Cargo.lock.
- [ ] Confirm the project compiles before adding more features.

Acceptance criteria:
- A clean checkout can resolve dependencies.
- cargo check --all-targets passes.
- No unrelated or unnecessary framework is added.

### P1-T06 — Build Leptos SSR and hydration foundation

**Goal:** Establish server-rendered pages and browser hydration.

Subtasks:
- [ ] Create the Leptos application root.
- [ ] Configure the selected SSR mode.
- [ ] Configure browser hydration and WASM build target.
- [ ] Add a minimal route and not-found state.
- [ ] Add loading/error boundary foundations.
- [ ] Confirm internal route navigation does not require an unnecessary full reload.

Acceptance criteria:
- The initial page HTML is rendered by the server.
- Browser hydration completes without fatal errors.
- A direct URL request renders the expected page.
- No final visual design from Part 2 is required yet.

### P1-T07 — Build Axum server and health endpoints

**Goal:** Create the native HTTP server that hosts the Leptos application.

Subtasks:
- [ ] Create shared server state.
- [ ] Configure Axum routes and Leptos integration.
- [ ] Add a liveness endpoint.
- [ ] Add a readiness endpoint that can later include database status.
- [ ] Configure graceful shutdown.
- [ ] Add request identifiers to requests/logs.

Acceptance criteria:
- The application starts on the configured address/port.
- Liveness returns the documented healthy response.
- Readiness does not expose secrets or internal stack traces.
- Server shutdown is handled cleanly.

### P1-T08 — Add configuration, errors, logging and security baseline

**Goal:** Make the application configuration predictable and safe.

Subtasks:
- [ ] Parse environment variables into typed configuration.
- [ ] Fail early with clear diagnostics when required values are missing or invalid.
- [ ] Create an ignored local .env and a safe .env.example.
- [ ] Add structured tracing/logging.
- [ ] Redact secrets and sensitive values from logs.
- [ ] Add central typed error handling.
- [ ] Add baseline security headers, body-size limits, timeouts, and explicit CORS policy.
- [ ] Document how production cookies and secrets differ from local development.

Acceptance criteria:
- Invalid configuration fails safely.
- No passwords, tokens, cookies, or database URLs appear in logs.
- Public error responses do not expose internal implementation details.
- No wildcard credentialed CORS is configured.

### P1-T09 — Prepare isolated local PostgreSQL database

**Goal:** Use the installed local PostgreSQL server without affecting other projects.

Subtasks:
- [ ] Verify PostgreSQL service status.
- [ ] Create a separate database named cinewiki_dev if it does not already exist.
- [ ] Use a dedicated local development role where practical.
- [ ] Store the connection string only in local environment configuration.
- [ ] Verify connection using a simple client command.
- [ ] Do not modify or reuse another project's database.

Acceptance criteria:
- A connection to cinewiki_dev succeeds.
- The database is separate from all other project databases.
- No password or connection secret is committed.

### P1-T10 — Add SQLx pool and migration foundation

**Goal:** Connect the Rust application safely to PostgreSQL and make schema changes repeatable.

Subtasks:
- [ ] Add SQLx with PostgreSQL and Tokio-compatible runtime features.
- [ ] Create the connection-pool module.
- [ ] Add connection timeout and pool configuration.
- [ ] Create the migrations directory and first minimal migration only where necessary.
- [ ] Add a migration runner.
- [ ] Add a basic database read/write integration test.
- [ ] Configure CI to run integration tests against a temporary PostgreSQL service.

Acceptance criteria:
- The application can connect to the isolated local database.
- Migrations apply to a clean database.
- A basic integration test passes.
- SQL is parameterized; user input is not concatenated into SQL.

### P1-T11 — Add image-source and rights foundation

**Goal:** Make future image integration auditable and safe before displaying third-party images.

Subtasks:
- [ ] Define a provider-neutral image source interface.
- [ ] Define image metadata and rights status models.
- [ ] Preserve original source URL, direct image URL (when permitted), creator, licence, attribution, verification date, and permission reference.
- [ ] Define allowed approval states.
- [ ] Add a safe placeholder when an asset is unavailable or unapproved.
- [ ] Add provider policy notes for Commons, Openverse, Wikidata, and Library of Congress.
- [ ] Do not publish an image whose rights are unclear.

Acceptance criteria:
- Rights metadata is representable without tying the model to one image provider.
- Pending, rejected, and unverified images cannot be displayed as approved assets.
- Missing images fall back to a placeholder.
- No paid image API is required.

### P1-T12 — Assemble initial CineWiki application shell

**Goal:** Make the foundation visible in a browser.

Subtasks:
- [ ] Add the initial CineWiki page.
- [ ] Add temporary shared layout and placeholder navigation labels.
- [ ] Add basic responsive behaviour without implementing the final Part 2 design.
- [ ] Add a sample loading state and not-found state.
- [ ] Confirm the liveness/readiness endpoints remain available.

Acceptance criteria:
- The application opens in a browser.
- The page identifies the project as CineWiki.
- Links/routes behave as intended.
- Final colours, typography, poster grids, and homepage content remain deferred to later parts.

### P1-T13 — Complete automated checks and CI

**Goal:** Prove that the foundation can be checked repeatedly.

Subtasks:
- [ ] Add unit tests for configuration and error mapping.
- [ ] Add server/health endpoint tests.
- [ ] Add database integration tests.
- [ ] Configure formatting checks.
- [ ] Configure Clippy checks.
- [ ] Configure Cargo build and tests.
- [ ] Use a temporary PostgreSQL service for CI database tests.
- [ ] Review workflow logs for accidentally exposed secrets.

Acceptance criteria:
- All required local checks pass.
- GitHub Actions completes successfully on the current branch.
- No secrets are exposed in workflow logs.
- Any skipped check has a clearly documented blocker and is not counted as passed.

### P1-T14 — Complete setup documentation and Part 1 review

**Goal:** Ensure the project can be understood and rebuilt from the repository.

Subtasks:
- [ ] Write Windows local setup instructions.
- [ ] Document toolchain and dependency requirements.
- [ ] Document environment variables without real values.
- [ ] Document database creation and migrations.
- [ ] Document run, build, format, lint, and test commands.
- [ ] Document preview hosting limitations and free quotas.
- [ ] Review every Part 1 acceptance criterion.
- [ ] Update task states with test evidence.
- [ ] Record the final Part 1 completion review.

Acceptance criteria:
- A fresh setup can follow the documentation without relying on undocumented steps.
- No task is marked Done without evidence.
- All required Part 1 completion tests pass.
- The next part can begin without unresolved Part 1 blockers.

## 21. Change notes, comments, and update procedure

The Part 1 plan file is the single source of truth for Part 1 scope, task status, technical decisions, and changes.

### When the plan changes

Whenever the owner and ChatGPT agree to change a Part 1 plan item:

1. Identify the affected section and task IDs.
2. Update this same file in the GitHub repository.
3. Add a dated entry to the Change Log below describing what changed, why it changed, and which task IDs are affected.
4. If the change modifies technical architecture, cost, security, licensing, or deployment, explain its impact and update the relevant decision section.
5. Commit the change with a descriptive Git commit message.
6. Fetch the file again from GitHub and verify that the update is present.
7. Tell the owner the exact changed section and commit result.

Do not silently change the plan only in chat. If GitHub update fails, report that clearly and do not claim the repository is synchronized.

### Code comments and implementation notes

- Add useful comments for non-obvious logic, security-sensitive decisions, tricky async behaviour, database constraints, and provider/licence handling.
- Explain why a special rule exists, not merely restate what the next line of code does.
- Add Rust documentation comments (///) to public modules, public functions, and important types when they need explanation.
- Add SQL comments for non-obvious constraints or migration decisions where useful.
- Avoid noisy comments on self-explanatory code.
- Every meaningful code change must have a descriptive Git commit message.
- When a code change affects a task or architecture decision, add a short implementation note to that task or the Change Log.

### Change Log

| Date | Change | Reason | Affected tasks | Commit |
|---|---|---|---|---|
| 2026-12-03 | Created the initial Part 1 technical foundation plan | Establish the Rust-first architecture, free-first service strategy, image rights policy, and Part 1 completion criteria | All Part 1 tasks | Initial plan commit |
| 2026-12-03 | Broke Part 1 into task IDs P1-T01 through P1-T14; added task dependencies, checklists, acceptance criteria, task status rules, code-comment policy, and plan synchronization procedure | Work will proceed one small verified task at a time, and future plan changes must be reflected in this GitHub document | P1-T01 through P1-T14 | Task-board update |
| 2026-12-03 | Updated README with links to the Part 1 plan and image policy, Rust-first stack summary, free-first rule, and accurate implementation status; marked P1-T01 Done after verification | Make the task plan discoverable from the repository home page and keep project documentation consistent | P1-T01 | README commit adebc1a; plan status update |

## 22. Current working position

- Planning document: present in GitHub.
- Image sourcing policy: present in GitHub.
- Task board: created; all implementation tasks are Not started.
- Rust application code: not yet created.
- Local CineWiki database: not yet created or modified.
- Render/Neon accounts: not assumed to exist.
- Part 1 completion: **not achieved yet**.

**Next task:** P1-T02 — audit the local Windows development environment before installing or changing any tools.
