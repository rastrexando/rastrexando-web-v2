# Calendars Specification

## Purpose

Describe the existing archive directory and annual event-calendar pages, including year selection, event grouping, and navigation. This baseline records observable behaviour without extending the calendar catalogue.

## Requirements

### Requirement: Calendar archive directory

The calendar directory SHALL present configured years as links to their annual calendar pages, in reverse order from the configured year list. Each year entry SHALL show its year and the corresponding published event count, using singular `evento` for one event and plural `eventos` otherwise. A configured year-cover image SHALL be used when available; the link SHALL remain usable without one.

#### Scenario: Multiple configured years
- **WHEN** configured years are listed in ascending order
- **THEN** `/calendarios/` shows them in reverse configured order
- **AND** each entry links to `/calendarios/<year>/` and shows that year's event count

#### Scenario: Year without a cover image
- **WHEN** a configured year has no cover image
- **THEN** its year entry still links to its annual calendar page without an image background

### Requirement: Annual calendar year and event scope

Each configured year SHALL generate an annual page at `/calendarios/<year>/`. The page SHALL show that year's event count and SHALL include only events from that year in its event list and annual map. The year page SHALL provide breadcrumbs to `Inicio` and `Calendarios` as well as the current year.

#### Scenario: Open a configured year
- **WHEN** a visitor opens an annual calendar page
- **THEN** its heading identifies the configured year and shows its event count
- **AND** its list and annual map are scoped to that year's events
- **AND** its breadcrumbs link to `Inicio` and `/calendarios/`

### Requirement: Annual event grouping

The annual event list SHALL group its events by calendar month, with each month presented as a section containing that month's event cards and a count. When there is more than one month group, the page SHALL show a `Meses con eventos` index whose links target the corresponding month sections. The month section for the current build-local month and year SHALL be marked current and its index link SHALL carry `aria-current="date"` when that month is represented.

#### Scenario: Events span multiple months
- **WHEN** a year's events fall in more than one month
- **THEN** the page shows a month index linking to each represented month section
- **AND** each section shows the month name, event count, and its event cards

#### Scenario: Events fall in one month
- **WHEN** all listed events fall in one month
- **THEN** no month index is shown

### Requirement: Annual calendar navigation

Annual pages SHALL provide `Anterior` and `Seguinte` navigation based on the configured year pagination order. A direction without a neighbouring configured year SHALL be rendered as unavailable rather than as a link. The shared site navigation SHALL link `Calendario` to the active year page; the archive directory SHALL be reachable at `/calendarios/`.

#### Scenario: Navigate between configured years
- **WHEN** an annual page has a previous or next configured year
- **THEN** the corresponding control links to that year's annual page

#### Scenario: Boundary year
- **WHEN** an annual page is at either end of the configured year sequence
- **THEN** the unavailable direction is shown as non-link text

## Evidence and verification

- `calendarios/index.njk`: archive heading and description, breadcrumbs, reversed `collections.yearCovers` directory, year-cover cards.
- `_data/years.json`, `_data/yearCoverImages.json`, `.eleventy.js` (`yearCovers`, `findYearCover`, `renderYearCoverItem`, `renderYearHero`): configured year data, post count, URL, optional cover and singular/plural count label.
- `calendario.njk`: one-year pagination and permalink `calendarios/<year>/`.
- `_includes/layouts/calendar.njk`: year breadcrumbs and hero, year-scoped map and events, previous/next controls, month index conditional, month sections and event cards.
- `.eleventy.js` (`groupEventsByMonth`, `renderPrevNextButtons`): month grouping and current-month detection use `new Date()` and local `getMonth()` / `getFullYear()` at build time; pagination neighbours and unavailable boundary text.
- `_includes/layouts/base.njk`: shared `Calendario` link resolves to the last configured year cover; archive link appears in footer.
- `scripts/check-build.js`: checks directory output, breadcrumbs, one card per configured year and links; checks active-year breadcrumbs and representative annual-map year scoping. It does not assert archive ordering, counts, cover fallback, the annual page's event grouping, month-index behaviour, or year-navigation targets.
- Coverage gaps: checks do not prove all configured years are generated or that event cards in every annual page are correctly scoped and ordered. No fixture tests current-month behaviour across time zones or builds near a month/year boundary. Whether year pagination order is intended as prior/next chronology rather than configured-list adjacency is not explicitly stated beyond the implementation; this draft documents configured pagination adjacency, not a calendar-date-derived rule.
