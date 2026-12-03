# CineWiki Image Sourcing & Rights Policy

**Project:** MARK 16 — CineWiki  
**Decision status:** Initial policy adopted  
**Last reviewed:** 2026-12-03

## 1. Product decision

CineWiki will use a **free-first, rights-aware, commercially flexible** image strategy.

The project should not depend on paid image APIs or paid stock subscriptions for its normal operation. It should also avoid making its future business model depend on non-commercial-only licences. The website may remain free to visitors; advertisements or sponsorship are not ruled out for the future.

No image is automatically approved merely because it appears in a search result or is publicly accessible.

## 2. Preferred sources

### A. Wikimedia Commons — primary image source

Use the Commons API and file-description pages to discover candidate images. For each image, record and review:
- Original file-description page URL
- Direct image URL, where allowed by the source
- Creator / photographer
- Exact licence and licence version
- Required attribution and licence link
- Any stated restrictions or rights concerns

Commons hosts files under different licences. Review each file individually; never assume one licence applies to the entire repository.

### B. Openverse — secondary discovery source

Use the Openverse API to discover openly licensed images. Prefer public-domain, CC0, and CC BY results that explicitly allow commercial reuse. Store the source landing-page URL and attribution/licence metadata. Verify the original provider's record before an image is approved.

Openverse is a discovery index, not a rights guarantee.

### C. Wikidata — metadata and image references

Use Wikidata structured data for identifiers and relationships. Wikidata structured data is CC0. Where a person or film entity references an image on Wikimedia Commons, treat the linked image as a separate asset and verify its own licence and rights.

### D. Library of Congress — supplementary historical collection

Use only individual items or curated sets explicitly identified as free to use and reuse, and still inspect the specific item record for rights, donor, privacy, publicity, and other restrictions. Do not assume every item on loc.gov is unrestricted.

### E. Studio / distributor materials — only after written approval

Use official publicity stills, posters, key art, and portraits only when the relevant rights holder has granted written permission covering CineWiki's actual use. Keep the approval email or licence reference and record the asset-specific conditions.

## 3. Licence policy

### Normally acceptable after individual verification
- Public Domain
- CC0
- CC BY, with required attribution and licence link

### Requires a separate review before use
- CC BY-SA (especially if an image is modified or adapted)
- Government or institutional records with item-specific terms
- Studio press-kit material with stated conditions

### Not accepted as a default source
- CC BY-NC or other non-commercial-only licences
- CC BY-ND where the intended use requires edits or adaptation
- Images with missing, contradictory, or unclear licensing information
- Search-engine thumbnails without an authoritative source record
- Pinterest, random social posts, fan sites, or scraped image URLs without permission
- Images whose hotlinking or embedding is disallowed by the source

## 4. Special care for posters and actor photographs

Film posters, key art, production stills, and publicity portraits are often protected by copyright and may involve publicity/personality rights. A free-to-access image is not automatically free to reuse.

CineWiki must not assume that an image licence clears every third-party right. When the rights status is uncertain, do not publish the image.

For titles without a verified poster, display an original CineWiki placeholder rather than copying an unlicensed poster. For people without a verified portrait, display a neutral initials/avatar placeholder.

## 5. Image records

Every approved asset should have an auditable record with at least:
- Entity type and entity ID (film, person, series, award, or news item)
- Provider name
- Original source/landing-page URL
- Direct image URL, if permitted
- Creator / photographer
- Exact licence name and version
- Licence URL
- Required attribution text
- Rights notes / restrictions
- Verification status and reviewer
- Date checked
- Permission reference, if supplied by a studio or distributor

Suggested rights states:
- `pending`
- `verified_open_licence`
- `written_permission`
- `rejected`
- `expired_or_unavailable`

Only `verified_open_licence` and `written_permission` assets may be displayed.

## 6. Website display and technical rules

- Prefer HTTPS image URLs and authoritative source landing pages.
- Respect provider API rate limits, robots rules, hotlink policies, and terms.
- Do not scrape sites or bypass access restrictions.
- Do not bulk-download or re-host images unless the relevant licence and provider terms allow it.
- Keep source and attribution links accessible on the relevant page.
- Provide a fallback placeholder when an external image is unavailable or withdrawn.
- Re-check external links and rights metadata periodically.
- Build provider integrations as replaceable Rust modules; do not hard-code one provider into the UI.
- Keep API credentials, where required, on the server and out of public source code.

## 7. API and service choices

- Wikimedia Commons API: preferred discovery source; no paid subscription is required for ordinary API use, but comply with its policies and request etiquette.
- Openverse API: preferred secondary discovery source; access is free but rate limits and API terms apply.
- Wikidata: preferred structured metadata reference; structured data is CC0.
- Library of Congress: supplementary historical source, subject to item-level rights review.
- TMDB: **not a default dependency**. Its developer API is free for non-commercial use, but commercial projects require a separate commercial licence. Do not build CineWiki's core image or metadata pipeline around it unless the applicable licence is confirmed.
- IMDb / OMDb: not default image sources for this project.

## 8. Email permission review (as of 2026-12-03)

The connected Gmail search found 80 CineWiki-related sent threads and 12 relevant incoming threads. The incoming correspondence reviewed does not establish any blanket or asset-specific permission to publish third-party posters or actor photographs.

Notable replies:
- **mk2 Films:** asked for more context; no permission granted.
- **Warner Bros. Clip & Still Licensing:** directed the project to Feature Publicity / MediaPass access; no permission granted.
- **NBCUniversal:** said film assets must be licensed and actor/music rights may require separate clearance.
- **Lucasfilm:** declined the requested use of Star Wars and Indiana Jones proprietary material.
- **Sony Pictures:** directed the request to Sony Pictures Publicity; no permission granted by the replying department.
- **HBO Licensing:** said its team does not handle this request; no permission granted.
- **Netflix Legal:** provided general inquiry routing information; no permission granted.
- **FilmOn:** messages to the group address were rejected as undeliverable.

**Confirmed permissions from the reviewed correspondence: 0.** Any later approval must be reviewed separately and recorded with its scope and conditions.

## 9. Cost commitment

The application should not require a paid image API or paid image subscription to operate. Use free/open discovery sources and original placeholders where no approved image is available.

Free public APIs and free hosting tiers can have rate, storage, traffic, or availability limits. CineWiki must remain functional when a provider is rate-limited or unavailable. No paid upgrade or service purchase may be introduced without the project owner's explicit approval.

## 10. Official policy references

- Wikimedia Commons reuse guidance: https://commons.wikimedia.org/wiki/Commons:Reusing_content_outside_Wikimedia/en
- Openverse API: https://api.openverse.org/v1/
- Wikidata licensing: https://www.wikidata.org/wiki/Wikidata:Licensing
- Library of Congress Free to Use and Reuse: https://www.loc.gov/free-to-use/
- Library of Congress rights FAQ: https://ask.loc.gov/faq/305466
- TMDB API FAQ: https://developer.themoviedb.org/docs/faq

This document is an engineering and content-governance policy, not legal advice. If an asset's rights are unclear, the default decision is not to publish it.
