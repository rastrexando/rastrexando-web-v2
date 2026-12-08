# Information and Discovery Specification

## Purpose

Describe the existing help and about pages, recovery from missing pages, and the
metadata and discovery endpoints generated with the static site. This baseline does
not promise search-engine indexing, rich-result eligibility or server-side redirects.

## Requirements

### Requirement: Participation help

The site SHALL provide `/axuda/` in Galician, explaining what a rastrexo is and
presenting participation guidance as native expandable questions and answers. The
page SHALL direct visitors to the event organiser for event-specific rules rather
than presenting general guidance as guaranteed conditions of every event.

#### Scenario: Reading common questions
- **WHEN** a visitor opens `/axuda/`
- **THEN** the page has an `Axuda` H1 and a `Que é un rastrexo?` introduction
- **AND** expandable questions cover participation, minors, prior experience, types of challenge, route finding and equipment
- **AND** the questions and answers remain usable without custom JavaScript

#### Scenario: Event-specific conditions
- **WHEN** a visitor reads participation guidance
- **THEN** the help page explains that the organiser supplies registration instructions and event-specific requirements
- **AND** age, equipment and difficulty guidance does not replace the organiser's conditions

### Requirement: About and public contact

Both `/sobre/` and the about section within `/axuda/` SHALL explain that Rastrexando
collects and publicises events rather than organising them. They SHALL provide a
Facebook link and a public email contact at `rastrexando@carlosg.eu`.

#### Scenario: About page
- **WHEN** a visitor opens `/sobre/`
- **THEN** the page identifies Rastrexando as a catalogue of rastrexos and andainas in Galicia
- **AND** states that Rastrexando does not organise the events
- **AND** provides a `mailto:rastrexando@carlosg.eu` link and access to its Facebook page

#### Scenario: Asking for help
- **WHEN** a visitor needs assistance after reading `/axuda/`
- **THEN** the page offers `Enviar un correo` using the public email address
- **AND** also advises contacting the event organiser

### Requirement: Missing-page recovery document

The site SHALL generate `/404.html` with a Galician missing-page message and links
to the homepage, active-year calendar and help page. The document SHALL request
`noindex, nofollow` and SHALL NOT be included in the sitemap. The active calendar
SHALL use the last configured calendar year, as on the homepage.

#### Scenario: Opening the recovery document
- **WHEN** `/404.html` is served
- **THEN** the H1 reads `Perdiches o rastro?`
- **AND** `Volver ao inicio` links to `/`
- **AND** `Ver o calendario` links to the active-year calendar
- **AND** a help link leads to `/axuda/`
- **AND** the document contains `<meta name="robots" content="noindex, nofollow">`

### Requirement: Canonical and sharing metadata

Pages using the shared document layout SHALL declare Galician as the document
language, a page title, a description and one absolute canonical URL formed from
the configured site origin and page path. They SHALL include Open Graph and
large-image Twitter Card metadata using the page title and description. A supplied
page image SHALL be used for sharing; otherwise the site landing image SHALL be
used. Pages without a custom description SHALL use the site description.

#### Scenario: Event with an image
- **WHEN** an event page supplies a title and an image path
- **THEN** its canonical and Open Graph URL use `https://rastrexando.eu` and its page path
- **AND** its sharing image is the absolute URL below `/recursos/imaxes/` for that image
- **AND** the document language is `gl` and Open Graph locale is `gl_ES`

#### Scenario: Page without a custom image or description
- **WHEN** a shared-layout page has no page-specific image or description
- **THEN** its sharing image is `https://rastrexando.eu/recursos/landing.jpg`
- **AND** its description falls back to the site's description
- **AND** its Twitter Card type is `summary_large_image`

### Requirement: Structured site and event metadata

Shared-layout pages SHALL include JSON-LD describing the WebSite and Rastrexando
organisation. Event detail pages SHALL additionally include Event JSON-LD with the
event name, absolute event URL, `YYYY-MM-DD` start date and a Place based on the
published locality. Available event images, province information, resolved map
coordinates and identified organisers SHALL be represented when present. Metadata
SHALL NOT imply that approximate coordinates are an exact departure point.

#### Scenario: Event with confirmed organisers
- **WHEN** an event references two recognised organisation slugs
- **THEN** its Event metadata contains both organisations with their names and internal profile URLs
- **AND** each includes its selected official external URL as `sameAs` when available

#### Scenario: Legacy attribution
- **WHEN** an event has no resolved organisers but has a historical `source_name`
- **THEN** its legacy attribution is represented in Event metadata, with `source_url` when present

#### Scenario: Absent attribution
- **WHEN** neither a resolved organiser nor `source_name` exists
- **THEN** Event metadata omits the organiser rather than naming Rastrexando as the organiser

#### Scenario: Optional location details
- **WHEN** province and resolved map coordinates are available for an event
- **THEN** its Place metadata includes those coordinates and a Spanish regional address
- **AND** its start date remains date-only, without an invented start time

### Requirement: Crawl discovery endpoints

The build SHALL emit `/robots.txt` allowing general crawling and declaring the
absolute URL of `/sitemap.txt`. The sitemap SHALL use absolute site URLs and include
the calendar directory, organisation directory and every configured organisation
profile. Excluded redirect pages, the 404 document and internal agent/specification
documents SHALL NOT be advertised as public sitemap entries.

#### Scenario: Organisation profiles are discoverable
- **WHEN** an organisation is present in the organisation catalogue
- **THEN** its `/organizacions/<slug>/` URL appears once in `/sitemap.txt`
- **AND** `https://rastrexando.eu/organizacions/` is also present

#### Scenario: Robots and internal documentation
- **WHEN** the site is built
- **THEN** `/robots.txt` contains `User-agent: *`, `Allow: /` and `Sitemap: https://rastrexando.eu/sitemap.txt`
- **AND** `/sitemap.txt` does not list `/404.html`, `.agents/` or `openspec/` documents

### Requirement: Historical event URL compatibility

The site SHALL preserve its explicit historical event URL aliases using static
redirect documents with a canonical destination and a fallback link. The aliases
SHALL be excluded from event collections and sitemap entries so they do not become
duplicate catalogue events. These documents SHALL NOT be described as HTTP 301
redirects; the current implementation uses HTML meta refresh.

#### Scenario: Historical Coruxo spelling
- **WHEN** `/calendarios/2026/iv-rsatrexo-coruxo/` is opened
- **THEN** its redirect document points to `/calendarios/2026/iv-rastrexo-coruxo/`
- **AND** a visible fallback link leads to the same destination

#### Scenario: Historical Camos capitalisation
- **WHEN** the site is built for a case-sensitive filesystem
- **THEN** `/calendarios/2026/IX-rastrexo-camos/` is generated as an alias of `/calendarios/2026/ix-rastrexo-camos/`
- **AND** the alias declares the lowercase canonical destination and an HTML redirect
- **AND** the sitemap advertises only the lowercase event URL

## Evidence and verification

This section records evidence and coverage, not additional product requirements.

- `axuda.njk`, `sobre.njk` and `404.njk`: public content, native FAQ disclosures,
  email, Facebook and recovery links. Serving unknown URLs with this document and
  the correct HTTP status depends on hosting; generating it alone does not test
  GitHub Pages routing.
- `_includes/layouts/skeleton.njk`, `_data/site.js`: language, canonical URLs,
  fallback descriptions/images, social metadata and site-level JSON-LD.
- `_includes/layouts/post.njk`, `.eleventy.js` (`toISODate`,
  `organizationPrimaryUrl`): Event JSON-LD and optional metadata. This baseline
  does not assert search-engine rich-result acceptance or add missing registration,
  prices, start times or detailed status handling. The current template emits
  `EventScheduled` even for historical events; that constant is not promoted to a
  requirement for future status behaviour.
- `sitemap.njk`, `recursos/robots.njk`, organisation pagination exclusions,
  `.eleventyignore` and the two redirect templates in `calendarios/2026/`: discovery,
  omitted internal documentation and explicit URL compatibility.
- `scripts/check-build.js`: verifies robots/sitemap existence and references,
  organisation profile sitemap inclusion/uniqueness, Camos canonical handling,
  404 metadata and recovery links, valid JSON-LD syntax, date-only `startDate`,
  canonical URLs and local HTML resource destinations. It checks `.agents/` and
  `openspec/` are not published.
- Coverage gaps: browser interaction with FAQ disclosures, live email/Facebook
  destinations, sharing previews, Event schema semantics, real crawler indexing,
  live 404 HTTP responses and redirect behaviour on case-sensitive hosting are not
  comprehensively exercised by those build checks. The Camos source redirect is
  checked separately because case-insensitive local filesystems can merge outputs.
