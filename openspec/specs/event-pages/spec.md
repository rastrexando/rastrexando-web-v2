# Event Pages Specification

## Purpose

Describe the current behaviour of individual event pages, including event information, notices, attribution, related organisations, videos, approximate locations, sharing and event-to-event navigation. This baseline records behaviour supported by the templates and code; it does not prescribe registration or calendar-download controls that are not rendered by the event layout.

## Requirements

### Requirement: Event identity and date

An event page SHALL present the event title as its H1, identify its type when tags are present, and show its event date in Galician with a machine-readable ISO date. When a relative-date label is available at page generation, the page SHALL show it alongside the event type; the browser SHALL refresh relative-date labels from their event timestamps when the relevant script runs. Labels describe elapsed-time proximity and SHALL NOT promise calendar-day semantics.

#### Scenario: Event with a recognised type
- **WHEN** an event tagged `andaina` has a title and date
- **THEN** its page shows the title as H1, the `Andaina` type label and the full Galician date

#### Scenario: Relative date outside the supported range
- **WHEN** the build-time elapsed-day calculation yields a negative value or a value of at least 365
- **THEN** no relative-date label is initially rendered
- **AND** the full event date remains visible

#### Scenario: Relative date updates in the browser
- **WHEN** the page's relative-date script runs for an element carrying an event timestamp
- **THEN** it refreshes the label using elapsed-time calculations from that timestamp
- **AND** labels such as `Hoxe` and `Mañá` are not a guarantee of matching local calendar-day boundaries
- **AND** the script updates existing timestamp elements; it does not create labels omitted at build time

### Requirement: Event image and description

When an event has an image, its page SHALL show the image with the event title as alternative text and provide a link to the original local image in a new tab. When the event body contains non-whitespace content, the page SHALL display that content as the event description.

#### Scenario: Event has an image and description
- **WHEN** an event has an `image` and non-empty body content
- **THEN** the page displays the image and description
- **AND** the image can be opened at its local image URL

#### Scenario: Event has no image or description
- **WHEN** image or body content is absent
- **THEN** the corresponding image or description block is omitted

### Requirement: Event notices

When event `notices` are present, the page SHALL render each notice in an `Avisos do evento` region after the event description and before organisation/source attribution and the map.

#### Scenario: Event has multiple notices
- **WHEN** an event has multiple notices with ISO dates and messages
- **THEN** each notice is rendered in the notices region in supplied order
- **AND** each includes its supplied message and a `DD-MM-YYYY` date with a machine-readable ISO value

#### Scenario: Event has no notices
- **WHEN** an event has no notices
- **THEN** the notices region is omitted

### Requirement: Organisation and source attribution

The page SHALL attribute recognised `organizers` under `Organiza`, with available configured links and organisation-profile access. Without recognised organisers it SHALL use legacy `source_name` when available, or otherwise show a lone `source_url` under `Fonte`. With neither identity nor source, attribution SHALL be omitted.

#### Scenario: Resolved organisation and direct source
- **WHEN** an event resolves an organisation and has a `source_url`
- **THEN** its organisation name and available external links appear under `Organiza`
- **AND** `Ver todos os eventos` links to the organisation profile
- **AND** `Ver a publicación orixinal` links to the event source

#### Scenario: Legacy source name without a resolved organisation
- **WHEN** an event has `source_name` and no resolved organisation
- **THEN** the name is shown under `Organiza`
- **AND** it links to `source_url` only when that URL exists

#### Scenario: Source URL only
- **WHEN** an event has a `source_url` but neither a resolved organisation nor `source_name`
- **THEN** the page shows `Fonte` and a `Ver a publicación orixinal` link

#### Scenario: No attribution data
- **WHEN** the event has no resolved organisation, `source_name` or `source_url`
- **THEN** no attribution section is rendered

### Requirement: Related events for an organisation

For each resolved event organisation, the page SHALL show up to three other events associated with that organisation, excluding the current event, ordered by descending event date. It SHALL provide access to the full organisation profile and show the total number of associated events.

#### Scenario: Organisation has other associated events
- **WHEN** an organisation has more than three other associated events
- **THEN** the event page shows the three most recent other events and their dates
- **AND** `Ver todos os eventos (N)` reports the full associated-event count and links to the organisation profile

#### Scenario: No other associated events
- **WHEN** the organisation has no other associated event
- **THEN** the `Outros eventos` list is omitted
- **AND** the profile link remains available

### Requirement: Event videos

When event `videos` are present, the page SHALL embed each video from YouTube and show its channel and, when present, its publication date. When there are no videos, the `Vídeos` section SHALL be omitted.

#### Scenario: Event has a video
- **WHEN** an event has a video ID, title and channel
- **THEN** the page shows a YouTube embed titled with the video title and identifies its channel
- **AND** multiple supplied videos retain their front-matter order on the detail page, independently of catalogue publication-date sorting

### Requirement: Approximate event location

When both event coordinates are available directly or resolved from the location catalogue, the page SHALL show a map labelled with the event location and disclose that the location is approximate, advising visitors to consult the organisation for the departure point. Without both coordinates, the page SHALL show the location in the event information and omit the map.

#### Scenario: Coordinates are available
- **WHEN** both event map coordinates resolve
- **THEN** the location is shown on an event map with an approximation notice
- **AND** a no-script link to the approximate location on OpenStreetMap is available

#### Scenario: Coordinates are unavailable
- **WHEN** either coordinate is unavailable
- **THEN** the location appears in the event information
- **AND** no event map is rendered

### Requirement: Event breadcrumbs, sharing and adjacent-event navigation

The page SHALL provide breadcrumbs to `Inicio`, `Calendarios`, the event's calendar year and the event date. It SHALL provide WhatsApp and Facebook sharing links. It SHALL show `← Anterior` and `Seguinte →` controls for adjacent items in `collections.post`; a control without an adjacent item SHALL be rendered as unavailable rather than as a link.

#### Scenario: Event has both adjacent collection items
- **WHEN** the event has a previous and a next item in `collections.post`
- **THEN** both controls link to those event pages

#### Scenario: Event is at a collection boundary
- **WHEN** the event has no previous or no next collection item
- **THEN** the corresponding control is displayed as unavailable

### Requirement: Reusable event cards

Event cards on the homepage, calendars and organisation profiles SHALL link to the event page and show its title, full event date and type. They SHALL show a locality and recognised organiser names when available, without substituting a source label for an unconfirmed organiser. Without a poster, the card SHALL use its day and month as the visual fallback.

#### Scenario: Event card with a poster
- **WHEN** an event with an image is rendered as a card
- **THEN** its card uses a local thumbnail and shows the type, title and full date
- **AND** if thumbnail generation fails, the original local image is used instead

#### Scenario: Event card without confirmed organisers or an image
- **WHEN** an event has no recognised organisers and no poster image
- **THEN** the card shows the day and month instead of a poster
- **AND** it does not invent an organiser label from the source or locality

## Evidence and verification

- `_includes/layouts/post.njk`: event detail rendering, notices, attribution/fallback branches, videos, map, sharing, navigation and Event JSON-LD (specified under `information-and-discovery`).
- `.eleventy.js`: `resolveOrganizations`, `relatedOrganizationEvents`, date filters and `renderPost`; the related-event filter excludes the current URL, sorts descending by event date and limits the display to three.
- `_data/locations.json`: location-derived map coordinates and province; event front matter can supply coordinate/province overrides.
- `recursos/js/calendar-map.js`: event map initialisation and controls; `scripts/check-build.js` checks selected map markup and resources.
- `scripts/check-build.js`: checks one representative event's breadcrumbs, map presence, date markup, organisation/profile/source links and another event's content ordering; checks selected metadata and generated-site local links/JSON-LD validity.
- Coverage gaps: checks inspect a small number of generated examples, not controlled fixtures for every attribution branch, missing/present notices, all event types, map-coordinate combinations, or collection boundaries. `recursos/js/relative-dates.js` updates visible relative-date labels in the browser; it calculates elapsed days with `Math.ceil`, so no calendar-day boundary is promised. No evidence in the event layout or `.njk` templates of registration, add-to-calendar or downloadable event-file controls; event-source links may point to external announcements or registration pages, but the site does not render a dedicated registration action. The adjacent-item functions' collection ordering is delegated to Eleventy; this spec promises adjacency in `collections.post`, not a user-facing sort intent beyond that.
