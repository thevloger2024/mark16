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
