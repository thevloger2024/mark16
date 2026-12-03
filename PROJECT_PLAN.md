# MARK 16 — CineWiki: Initial Project Plan

## 1. Product vision

Build an India-first movie and entertainment information platform where visitors can discover films, actors, series, awards, country-specific cinema, verified news, and box-office information.

The product should feel like a classic cinema reference destination: restrained, black-led, readable, and content-focused. Avoid a generic modern admin-dashboard look.

## 2. Main navigation

1. Home
2. Films
3. Actors
4. Series
5. Awards
6. Oscars
7. Country
8. News
9. Box Office

## 3. Experience principles

- **Search-first home:** the main discovery action should be searching.
- **India-first presentation:** surface Indian cinema and relevant Indian context first, without presenting this as a quality ranking.
- **No full-page reloads:** navigation and key interactions should feel like a single-page application.
- **Editorial trust:** news submissions require administrator verification before publication.
- **Community features:** user profiles, following, and ratings are planned.
- **Classic visual identity:** black aesthetic, cinematic atmosphere, clear typography, and practical layouts.

## 4. Initial platform areas

- Film catalogue and film detail pages
- Actor / person profiles
- Series catalogue and detail pages
- Awards and Oscars information
- Country browsing
- Admin-reviewed news
- Box-office information
- Search and discovery
- User accounts, profiles, follows, and ratings
- Admin tools for content review and management

## 5. Development phases

### Phase 0 — Decisions and foundation

- Confirm the application framework and supported deployment target.
- Define repository structure, coding conventions, and environment configuration.
- Establish a working application shell and navigation.
- Add documentation for setup, development, and deployment.

### Phase 1 — Core browsing experience

- Implement the classic black visual system.
- Build the search-first homepage and navigation.
- Create the initial page and detail-page structures for films, actors, and series.
- Add country and awards browsing foundations.

### Phase 2 — Data and administration

- Decide data sources and usage permissions before importing external content.
- Build a maintainable content model.
- Add administrator workflows for reviewing and publishing news.
- Add safe validation and error handling.

### Phase 3 — Accounts and community

- Add user registration and profiles.
- Add follow functionality.
- Add ratings with clear rules and abuse controls.

### Phase 4 — News, box office, and launch

- Add verified news and box-office views.
- Test responsiveness, accessibility, performance, and security.
- Configure free-tier hosting where practical.
- Document deployment and maintenance.

## 6. Technical and operational principles

- Prefer free/open-source tools and free tiers where practical; verify limits before relying on them.
- Never commit API keys, passwords, tokens, or private credentials.
- Keep secrets in environment variables and provide an example environment file without real secrets.
- Respect copyright, licensing, source terms, and attribution requirements for all imported media and data.
- Do not present unverified news as confirmed.
- Keep changes small, reviewable, and documented.

## 7. Current status

This is an initial planning document, not a claim that the application has already been implemented. Framework, database, data providers, authentication approach, and deployment provider remain to be selected and validated before implementation.
