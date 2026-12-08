# Interactive Maps Specification

## Purpose

Describe the existing interactive annual and event maps, including coordinate resolution, event grouping, status presentation, map controls, navigation, and lifecycle. This baseline does not promise precise event venues where only approximate locality coordinates are available.

## Requirements

### Requirement: Annual map scope and coordinate resolution

The homepage and annual calendar pages SHALL generate map data scoped to the year shown. For each event, coordinates SHALL be resolved from its `map_lat` and `map_lng` front matter overrides when supplied, or from the matching entry in `_data/locations.json` otherwise. Events SHALL be omitted from map data when either resolved coordinate is not finite. This is a finite-number check; the current implementation does not enforce geographic latitude/longitude ranges.

#### Scenario: Event has explicit coordinate overrides
- **WHEN** an event supplies finite numeric `map_lat` and `map_lng`
- **THEN** the map data uses those values instead of the location catalogue coordinates

#### Scenario: Event uses catalogue coordinates
- **WHEN** an event has no coordinate override and its `location` matches an entry in `_data/locations.json`
- **THEN** its map position uses that entry's coordinates

#### Scenario: Coordinates are unavailable or non-finite
- **WHEN** either resolved coordinate is not finite
- **THEN** the event is omitted from the annual map data

#### Scenario: Annual map is rendered
- **WHEN** a homepage or annual page displays a map for a year
- **THEN** its embedded data declares that year and contains only events from that year

### Requirement: Location grouping and map presentation

The annual map SHALL combine events whose resolved coordinates round to the same six-decimal coordinate pair into one location marker. Events within a location popup SHALL be ordered by ascending ISO event date. Nearby markers SHALL be clustered at lower zoom levels, with clustering disabled at zoom 15. The map SHALL show an event/location summary, a state legend, and a notice that locations are approximate; visitors can zoom or select a marker to see its events.

#### Scenario: Several events share coordinates
- **WHEN** multiple events resolve to the same coordinate pair at six decimal places
- **THEN** the map data contains one location group with those events
- **AND** its popup lists those events in ascending date order

#### Scenario: Nearby locations are viewed zoomed out
- **WHEN** multiple location markers are close together below zoom 15
- **THEN** MarkerCluster presents them as clusters with aggregate event counts and state

### Requirement: Event status uses browser-local calendar date

Annual maps SHALL classify events using the browser-local calendar date at initialisation: earlier dates are past; today and later dates are upcoming. A location with both states SHALL be mixed, and clusters SHALL combine the states of their child markers. Classification SHALL be recalculated on map initialisation, including after HTMX navigation, rather than frozen at build time.

#### Scenario: Event date is today in the browser
- **WHEN** an event's ISO date equals the browser's local ISO date
- **THEN** it is classified as `upcoming` and shown with the `Hoxe ou próximos` legend category

#### Scenario: Location groups past and upcoming events
- **WHEN** a location has at least one event before the browser-local date and at least one event on or after it
- **THEN** its marker status is `mixed`

#### Scenario: Visitor views a stale static page on a later date
- **WHEN** the page was built earlier but the map is initialised after the browser-local date changes
- **THEN** map event status uses the browser's current local date, not the build-time date

### Requirement: Map controls and event-map counterpart

Annual maps SHALL provide zoom controls, a reset control labelled `Centrar os marcadores`, and an expand control labelled `Ampliar mapa`. Expanded maps SHALL enable scroll-wheel zoom, provide a close control labelled `Pechar mapa`, and collapse on Escape. Event detail maps SHALL use the event's resolved coordinates, show a single marker, and provide `Centrar a localización` and the same expand/close interactions. Both map types SHALL use OpenStreetMap tiles and include attribution.

#### Scenario: Reset map view
- **WHEN** a visitor selects the reset control
- **THEN** the annual map returns to its marker bounds (or its sole marker at zoom 12)
- **AND** an event map returns to its event coordinate at zoom 14

#### Scenario: Expand and close map
- **WHEN** a visitor expands a map
- **THEN** it enters the expanded presentation and enables scroll-wheel zoom
- **AND** selecting close or pressing Escape collapses it and returns focus to the expand control
- **AND** opening another map in expanded mode closes the previously expanded map

### Requirement: Empty annual map state

An annual map with no locations SHALL show the summary with zero events and zero locations, hide its map canvas, and show `Non hai eventos con localización dispoñible neste calendario.`. If annual map JSON cannot be parsed, the canvas SHALL be hidden and the error message `Non foi posible cargar os datos do mapa.` SHALL be shown.

#### Scenario: No events have usable coordinates
- **WHEN** the annual map has no location entries
- **THEN** it does not initialise Leaflet and shows the no-location message

#### Scenario: Embedded map data cannot be parsed
- **WHEN** the annual map's embedded JSON is malformed
- **THEN** its canvas is hidden and `Non foi posible cargar os datos do mapa.` is shown

### Requirement: Map lifecycle across page navigation

Maps SHALL initialise on `DOMContentLoaded` and after `htmx:afterSettle`. Before an HTMX swap, all registered map instances SHALL be removed; before a map-owning element is cleaned up, its map SHALL be removed. This prevents old Leaflet instances from remaining attached across content swaps.

#### Scenario: Navigate between pages using HTMX
- **WHEN** an HTMX swap replaces the current content
- **THEN** registered map instances are removed before the swap
- **AND** maps in the settled content are initialised afterwards

## Evidence and verification

- `.eleventy.js`: `renderCalendarMap` coordinate override/catalogue resolution, finite-number check, six-decimal grouping, date sorting, JSON escaping, year data, annual map labels, legend, empty state; `mapEmbedUrl`, `mapLinkUrl`, `geoUrl` filters.
- `_data/locations.json`: approximate locality coordinates and labels; `AGENTS.md` documents the convention that catalogue coordinates are approximate and must not be assumed to be event departure points.
- `calendario.njk`, `_includes/layouts/calendar.njk`: annual map receives `collections[year.name]`; homepage map receives the active year's collection in `index.njk`.
- `recursos/js/calendar-map.js`: Leaflet and MarkerCluster setup; local-date status calculation; marker/cluster aggregation and popups; OpenStreetMap tiles; reset and expanded controls; event maps; initialisation and HTMX cleanup hooks.
- `_includes/layouts/post.njk`: event coordinate fallback and event map markup; only emits the event map when both resolved values are truthy, and provides a `<noscript>` OpenStreetMap link. The map fallback uses the `mapLinkUrl` filter but does not currently attach `data-geo-url`, so it is not intercepted by the mobile app-attempt script.
- `_includes/layouts/skeleton.njk`: loads local Leaflet/MarkerCluster resources and both map scripts on site pages. `.eleventy.js` passes the vendor distributions through from pinned npm dependencies; tiles require an external OpenStreetMap connection.
- Resolution caveat: annual-map overrides use nullish fallback and numeric coercion before finite checks. Event-page markup instead uses Nunjucks truthy fallback and only emits its map when both resolved values are truthy. Empty/null/zero or malformed coordinate inputs therefore need a deliberate future policy; this baseline does not promise identical handling of invalid input across both paths.
- `recursos/js/map-links.js`: attempts geo URL only for `a[data-geo-url]` on detected mobile user agents, then uses link `href` as delayed fallback if page remains visible. Repository search finds no current template/data-attribute usage of `data-geo-url`; `geoUrl` is defined as a filter but is not used in the inspected templates. Therefore, do not claim the geo handoff is currently available to visitors; its intended link placement is uncertain.
- `scripts/check-build.js`: checks local Leaflet/MarkerCluster/map script assets exist; checks map data on homepage, active year, and historical 2018 declares correct year, has events, and every event date/URL belongs to that year; checks homepage and active-year map data match; checks one shared-coordinate group in active year; checks past and today/future date cases in 2026 data; performs source-string assertions for expanded controls and reset/zoom labels. These are build-output/source assertions, not browser interaction tests.
- Coverage gaps and exact-date discrepancy: no browser-level tests exercise Leaflet rendering, marker grouping/cluster zoom interaction, popup links, focus/accessibility, date changes, HTMX teardown/reinitialisation, malformed JSON state, or no-coordinate state. The map script treats an event dated today in the browser's local zone as upcoming, while `.eleventy.js`'s homepage featured selection uses a build-time `Date` timestamp with strict `>` comparison; these are distinct semantics and are not unified by this spec. The Nunjucks event card relative-date labels are also computed at build time (with separate JavaScript re-evaluation in `recursos/js/relative-dates.js`); no equivalence between those labels and map status is promised. Existing check-build fixture dates are hard-coded, so they cannot prove correct local-day behaviour in all time zones or at midnight boundaries.
