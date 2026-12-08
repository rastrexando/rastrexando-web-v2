# Video Catalogue Specification

## Purpose

Describe the existing `/videos/` catalogue: its combined event and standalone video entries, displayed metadata, and client-side filtering. This baseline records current behaviour without duplicating the homepage's latest-video selection rules.

## Requirements

### Requirement: Combined catalogue and video metadata

The catalogue SHALL combine event-associated and standalone videos with an ID, title, channel and parseable publication date, newest publication first. Cards SHALL show channel and publication date including the year, with YouTube playback access. Titles SHALL link to the associated event, or directly to YouTube for standalone videos. Recognised organisations SHALL link to their profiles.

#### Scenario: Event video with organisation
- **WHEN** an eligible video belongs to an event with a known organisation
- **THEN** it appears in the catalogue in publication-date order
- **AND** its card shows the channel and publication date including the year
- **AND** its title links to the event, its media links to YouTube, and the organisation name links to the organisation profile

#### Scenario: Standalone video
- **WHEN** an eligible standalone video is included
- **THEN** it appears in publication-date order without an event-year filter value or organisation association
- **AND** its title and media link to YouTube

#### Scenario: Ineligible metadata
- **WHEN** a video lacks an ID, title, channel, or parseable publication date
- **THEN** it is omitted from the catalogue

### Requirement: Catalogue filters

The catalogue SHALL derive `Canal`, `Organización` and `Ano do evento` options from its videos and combine active filters conjunctively. Counts SHALL reflect visible cards; no matches SHALL show the no-match message. Standalone videos SHALL NOT contribute event-year options. `Limpar filtros` SHALL reset selections and URL parameters and focus the channel control. Controls SHALL remain hidden until initialisation.

#### Scenario: One filter
- **WHEN** a visitor selects a channel, organisation, or event year
- **THEN** only cards matching that selected value remain visible
- **AND** the visible-video count is updated

#### Scenario: Multiple filters
- **WHEN** a visitor selects more than one filter
- **THEN** only cards matching every selected filter remain visible

#### Scenario: No matching videos
- **WHEN** the selected filters match no cards
- **THEN** the count reports zero videos
- **AND** `Non hai vídeos que coincidan con estes filtros.` is shown

#### Scenario: Clear filters
- **WHEN** a visitor activates `Limpar filtros`
- **THEN** all filter controls return to their empty selection
- **AND** all cards are shown, the URL filter parameters are removed, and focus moves to `Canal`

### Requirement: URL-synchronised filter state

The catalogue SHALL read `canal`, `organizacion`, and `ano` from the current URL on initialization and keep those parameters synchronised when filters change. Empty filter values SHALL be removed from the URL while unrelated query parameters and the URL fragment are preserved. Browser back/forward navigation SHALL reapply filter selections from the current URL.

#### Scenario: Open a filtered catalogue URL
- **WHEN** the catalogue loads with supported filter parameters in its URL
- **THEN** corresponding controls are selected and matching cards are displayed

#### Scenario: Change a filter
- **WHEN** a visitor changes a filter
- **THEN** the URL is updated with the selected filter values without a full-page navigation

#### Scenario: Browser history navigation
- **WHEN** the visitor uses browser back or forward navigation to an existing catalogue history entry
- **THEN** the filter controls and visible cards reflect the current URL parameters
- **AND** changing filters alone replaces the current history entry rather than adding an entry for each selection

#### Scenario: Preserve unrelated URL state
- **WHEN** a filter changes while the URL includes unrelated query parameters or a fragment
- **THEN** those unrelated values remain in the URL

### Requirement: Unfiltered static catalogue

Without JavaScript, the catalogue SHALL retain its complete set of rendered video cards and total count, while filter controls remain hidden. When there are no eligible videos, the page SHALL report zero videos without revealing unusable filter controls.

#### Scenario: JavaScript is unavailable
- **WHEN** the visitor loads a non-empty catalogue without JavaScript
- **THEN** all eligible videos remain visible in publication-date order
- **AND** filter controls remain hidden

#### Scenario: No eligible catalogue videos
- **WHEN** no eligible videos exist
- **THEN** the count reports `0 vídeos publicados`
- **AND** the card grid is empty and the filter form remains hidden

### Requirement: Filtering across page lifecycle

The video-filtering behaviour SHALL initialise on `DOMContentLoaded` and after HTMX content settles. Reinitialising an already initialised catalogue SHALL NOT attach duplicate change or clear handlers. The filter form SHALL only be revealed when its required controls and catalogue elements are available.

#### Scenario: Catalogue reached through HTMX
- **WHEN** HTMX inserts and settles the video catalogue
- **THEN** the controls become available and URL-synchronised filtering works

#### Scenario: Catalogue initialisation repeats
- **WHEN** the initialisation routine encounters an already initialised catalogue
- **THEN** it does not bind duplicate filter handlers

## Evidence and verification

- `.eleventy.js`: `normalizeVideo` and `collectVideos` enrich event videos with event URL/year/organisation slugs, include standalone entries, discard ineligible records, and sort descending by publication date. `videoChannels`, `videoYears`, and `organizationsForVideos` derive options.
- `videos.njk`: catalogue headings, filter controls, card list, and no-match status. Literal Galician labels are retained.
- `_includes/components/video-card.njk`: YouTube media link, date/channel, event-versus-standalone title destination, organisation links, and filter data attributes.
- `recursos/js/video-filters.js`: conjunctive matching, count and empty-state updates, URL parameter read/write, reset/focus, `popstate`, `DOMContentLoaded`, and `htmx:afterSettle` handling.
- `scripts/check-build.js`: checks the catalogue output exists; checks filter names, reset button, card data count, script inclusion, sample filter metadata, and compact metadata/link output. It does not execute browser interactions.
- Coverage gaps: there are no observed automated runtime scenarios for conjunctive filtering, malformed/unknown URL values, empty catalogue behaviour, matching zero results, reset focus, preservation of unrelated query/hash values, back/forward synchronisation, or HTMX reinitialisation. The build check compares the homepage's three video IDs with the catalogue's first three, but catalogue sorting is not independently verified by a controlled fixture. Equal publication-date ordering has no separate guaranteed tie-break rule.
- Homepage selection and presentation of the latest videos are specified separately in `openspec/specs/homepage/spec.md` and are intentionally not repeated here.
