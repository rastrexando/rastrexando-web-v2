# Homepage Specification

## Purpose

Describe the existing homepage: featured events, the active-year calendar, recent
videos and routes into historical calendars and help. This baseline records current
behaviour without introducing a redesign or changing content-publication rules.

## Requirements

### Requirement: Build-time featured event selection

The homepage SHALL select featured items from events tagged `post` at build time.
An event SHALL be considered future only when its event timestamp is strictly later
than the build-time reference instant. When future events exist, the featured
collection SHALL contain all future events in ascending event-date order, without
restricting them to the active calendar year.

#### Scenario: Future events are available
- **WHEN** a build has five future events and several past events
- **THEN** the featured collection contains the five future events in ascending event-date order
- **AND** no past events are included

#### Scenario: Exact timestamp boundary
- **WHEN** the build-time reference instant is `2026-12-08T12:00:00Z`
- **THEN** an event at `2026-12-08T12:00:00Z` is not considered future
- **AND** an event at `2026-12-08T13:00:00Z` is considered future
- **AND** an event earlier that same day is not considered future

#### Scenario: Viewing the site after the build
- **WHEN** time passes without a new build
- **THEN** the generated featured selection remains unchanged

### Requirement: Recent-event fallback

When no future events exist, the featured collection SHALL contain at most the four
most recent catalogue events, ordered by descending event date. It SHALL NOT become
empty merely because all events are in the past.

#### Scenario: More than four historical events
- **WHEN** no events are future and the catalogue contains six events with distinct dates
- **THEN** the featured collection contains only the four most recent events, newest first

#### Scenario: Small historical catalogue
- **WHEN** no events are future and the catalogue contains two events
- **THEN** both events are featured, newest first

### Requirement: Featured presentation and pagination

A non-empty featured collection SHALL be presented under the H1 `Destacados`, with
at most four event cards per page. Pagination SHALL preserve the collection order.
Numbered page navigation labelled `Máis:` SHALL appear only when more than one page
is needed. The featured section SHALL be followed by a divider.

#### Scenario: Five future events
- **WHEN** five future events are featured
- **THEN** the first page contains the first four events and the second page contains the fifth
- **AND** numbered navigation provides access to both pages

#### Scenario: A single page of featured events
- **WHEN** the featured collection contains between one and four events
- **THEN** the homepage displays their cards under `Destacados`
- **AND** numbered page navigation is omitted

### Requirement: Empty event catalogue

The site SHALL generate `/` even when the event catalogue is empty. In that case,
the homepage SHALL omit the featured heading, cards and associated divider, and
SHALL use the active calendar heading as its H1. Configured calendar years remain
a prerequisite for this baseline.

#### Scenario: No events but configured calendar years
- **WHEN** there are no events tagged `post` and calendar years are configured
- **THEN** `/index.html` is generated
- **AND** there is no featured section or featured divider
- **AND** `Calendario <active year>` is the H1

### Requirement: Active calendar selection and hierarchy

The homepage SHALL use the last entry in the configured calendar-year list as the
active year, rather than deriving it from the current date. It SHALL show that
year's calendar summary and map, with a `Ver calendario` link to
`/calendarios/<active year>/`. The calendar heading SHALL be an H2 when featured
events are present, and an H1 otherwise.

#### Scenario: Active year differs from the current year
- **WHEN** the final configured year is 2026 and the current year is 2027
- **THEN** the active calendar remains 2026 until configuration is updated and the site is rebuilt
- **AND** `Ver calendario` links to `/calendarios/2026/`

#### Scenario: Non-empty featured section
- **WHEN** featured events are displayed
- **THEN** `Destacados` is the H1 and `Calendario <active year>` is an H2

### Requirement: Recent video selection

The homepage SHALL show at most three videos in descending publication-date order,
selected from both event-associated videos across all event years and standalone
videos. Selection SHALL use the video's publication date, not its associated event
date. A video SHALL be eligible only when it has an ID, title, channel and a
parseable publication date.

#### Scenario: A video from an older event is newly published
- **WHEN** a video associated with an older event has a later publication date than videos from newer events
- **THEN** it ranks ahead of those videos in the homepage selection

#### Scenario: A standalone video is among the most recent
- **WHEN** a standalone video is among the three most recently published eligible videos
- **THEN** it appears on the homepage without requiring an associated event or event year

#### Scenario: Fewer than three eligible videos
- **WHEN** exactly two eligible videos exist
- **THEN** the homepage displays both in descending publication-date order

#### Scenario: Incomplete video metadata
- **WHEN** a video lacks an ID, title, channel or parseable publication date
- **THEN** it does not appear in the recent-video selection

### Requirement: Recent video presentation

When eligible videos exist, the homepage SHALL display an H2 `Últimos vídeos`
after the active calendar, with a `Ver todos` link to `/videos/`. Video cards SHALL
show their channel and publication date including the year, and provide access to
the video on YouTube. An event-associated video's title SHALL link to the event;
a standalone video's title SHALL link directly to YouTube.

#### Scenario: Event-associated and standalone cards
- **WHEN** the homepage includes one event-associated video and one standalone video
- **THEN** both cards show the channel and publication date including the year
- **AND** the event-associated title links to its event page
- **AND** the standalone title links to its YouTube watch page

#### Scenario: No eligible videos
- **WHEN** no eligible videos exist
- **THEN** the `Últimos vídeos` section and its `Ver todos` link are omitted

### Requirement: Homepage section order and archive access

The homepage SHALL place its main content in this order: featured events when
present, the active calendar, recent videos when present, `Arquivo`, and the help
card. The archive SHALL list configured years other than the active year in
reverse configuration order. The help card SHALL provide access to `/axuda/`.

#### Scenario: Full homepage
- **WHEN** featured events and eligible videos exist
- **THEN** featured events precede the active calendar, which precedes recent videos
- **AND** `Arquivo` follows recent videos, with the help card after the archive

#### Scenario: Historical calendars
- **WHEN** the configured years are 2024, 2025 and 2026 in that order
- **THEN** the active calendar is 2026 and the archive lists 2025 followed by 2024
- **AND** the archive does not repeat 2026

## Evidence and verification

This section records evidence and coverage, not additional product requirements.

- `index.njk`: four-item pagination, empty-data generation, conditional sections,
  headings, links, archive order and help card.
- `.eleventy.js`, collections `featured`, `latestVideos` and `yearCovers`, and
  `collectVideos`: event timestamp comparison, fallback selection, eligible-video
  filtering and publication-date ordering. The active year is the final configured
  entry in `_data/years.json`; the current list is ascending, but the code does not
  independently calculate its maximum.
- `_includes/components/video-card.njk`: channel, publication date, YouTube access
  and different title destinations for event-associated and standalone videos.
- `AGENTS.md`, Home page and video guidance: agreed selection, headings and ordering.
- Existing `scripts/check-build.js` checks homepage output existence and the
  `generatePageOnEmptyData` setting, compares homepage video IDs with the first
  three catalogue IDs, checks publication-date formatting, and checks active-year
  map data. These are build checks, not exhaustive tests of all scenarios above.
- Coverage gaps: no controlled fixtures currently exercise every featured-selection
  branch, exact timestamp equality, empty event catalogue, zero or two eligible
  videos, alternative configured years, and the complete section/heading sequence.
  The existing video comparison shares its ordering implementation with the
  catalogue, so it is not an independent proof of correct publication-date sorting.
- Equal event dates and equal video publication dates have no product-level
  tie-break requirement in this baseline; current stable input order is not promoted
  to a promised ranking rule. Responsive layout and interactive map behaviour are
  outside this initial specification.
