# Shared Site Interface Specification

## Purpose

Describe the existing shared Rastrexando site interface: its principal and footer navigation, theme selection, HTMX navigation enhancement, and global loading feedback. This baseline records implemented behaviour without specifying page-specific event destinations or responsive styling details.

## Requirements

### Requirement: Shared principal navigation

The shared header SHALL provide the Rastrexando home link and a principal navigation landmark labelled `Navegación principal`, with links labelled `Inicio`, `Calendario`, and `Vídeos`. `Calendario` SHALL link to the active calendar, which is the final configured calendar year. The current page's matching principal navigation link SHALL expose `aria-current="page"`; any calendar route SHALL be represented by `Calendario` as current.

#### Scenario: Principal navigation on a calendar page
- **WHEN** a visitor is on a calendar route
- **THEN** the header provides links to `/`, the configured active calendar, and `/videos/`
- **AND** `Calendario` is marked `aria-current="page"`

#### Scenario: Principal navigation on a non-calendar page
- **WHEN** a visitor is on the home page or video catalogue
- **THEN** the matching `Inicio` or `Vídeos` link is marked `aria-current="page"`

### Requirement: Shared footer navigation

The shared footer SHALL provide a secondary navigation landmark labelled `Navegación secundaria` with links to `/`, `/calendarios/`, `/videos/`, `/organizacions/`, `/axuda/`, and `/sobre/`, plus Facebook and email contact links. The external Facebook link SHALL open in a new tab with appropriate `noopener noreferrer` relationship values.

#### Scenario: Footer destinations
- **WHEN** a visitor reaches the shared footer
- **THEN** all six internal destinations, the Facebook page, and the contact email are available
- **AND** the Facebook link uses `target="_blank"` and `rel="noopener noreferrer"`

### Requirement: Theme preference and system scheme

The shared interface SHALL resolve its theme before the main stylesheet loads, using a valid `light` or `dark` choice in `localStorage` key `rastrexando-theme`, or otherwise following `prefers-color-scheme`. The toggle SHALL switch themes, save the choice when possible and update its accessible state. Without a stored override, system changes SHALL update the theme. Storage failure SHALL NOT prevent an immediate theme change.

#### Scenario: System-derived initial theme
- **WHEN** no valid theme preference is stored
- **THEN** the initial rendered theme follows the operating-system colour-scheme preference before the main stylesheet loads

#### Scenario: Explicit preference
- **WHEN** a valid light or dark preference is stored
- **THEN** that theme is applied instead of the system preference

#### Scenario: Toggle theme
- **WHEN** a visitor activates the theme toggle
- **THEN** the interface switches to the opposite theme and stores that explicit choice when possible
- **AND** a dark theme sets `aria-pressed="true"` and the action label `Activar tema claro`
- **AND** a light theme sets `aria-pressed="false"` and the action label `Activar tema escuro`

#### Scenario: System preference changes without an override
- **WHEN** the operating-system colour scheme changes and no valid stored choice exists
- **THEN** the interface updates to follow the new system preference

### Requirement: Progressive HTMX navigation

Shared internal navigation links that are enhanced for HTMX SHALL retain their ordinary `href` destinations and use HTMX to fetch the destination, replace `#main-container` with the fetched `#main-container`, and push the destination URL into browser history. The shared header SHALL update its current-page marker after HTMX swaps/settles and browser history navigation.

#### Scenario: Enhanced internal navigation
- **WHEN** a visitor activates an HTMX-enhanced shared internal link
- **THEN** its destination remains represented by a normal `href`
- **AND** the main content is replaced and the destination is pushed into browser history

#### Scenario: Header state after navigation
- **WHEN** HTMX navigation settles or browser history changes the current route
- **THEN** `aria-current="page"` reflects the route in the principal header navigation

### Requirement: Shared floating previous and next controls

On event and annual calendar pages, previous/next controls SHALL float near the bottom of the viewport and dock when the footer becomes visible. Without `IntersectionObserver`, the controls SHALL use the docked presentation. The observer SHALL be refreshed when content settles after HTMX navigation. Destination and boundary rules are specified separately for events and calendars.

#### Scenario: Footer enters and leaves the viewport
- **WHEN** the footer enters the viewport on a page with previous/next controls
- **THEN** the controls switch to the docked presentation
- **AND** when the footer leaves the viewport, they return to the floating presentation

#### Scenario: Intersection observation is unavailable
- **WHEN** `IntersectionObserver` is unavailable
- **THEN** previous/next controls use the docked presentation

### Requirement: Global HTMX loading feedback

HTMX requests within the shared layout SHALL activate a global loading indicator. The indicator SHALL expose a polite status to assistive technology and include decorative imagery with empty alternative text.

#### Scenario: HTMX request is in progress
- **WHEN** an HTMX request is active within the shared layout
- **THEN** the global loading indicator is shown with the text `Cargando…`
- **AND** its status is available through `role="status"` and `aria-live="polite"`

## Evidence and verification

- `_includes/layouts/base.njk`: shared header, principal navigation, current-page server-rendered state, active-calendar target, footer destinations, HTMX attributes, global indicator, and accessible theme control.
- `_includes/layouts/skeleton.njk`: `lang="gl"`, pre-stylesheet theme resolution, local script loading, and page shell.
- `recursos/js/theme.js`: preference validation, toggle, storage error handling, system preference change, `pageshow` and `DOMContentLoaded` lifecycle.
- `recursos/js/header-navigation.js`: route-aware `aria-current` updates on HTMX swap/settle and `popstate`.
- `scripts/check-build.js`: static generated-output checks for global indicator and accessible status, theme control and pre-stylesheet theme resolution, principal and footer link sets, and theme script's system/storage implementation. It also checks the event-page bottom-navigation resource and its use of `IntersectionObserver`.
- `recursos/js/bottom-navigation.js`, `recursos/bundle.css`, `_includes/layouts/post.njk` and `_includes/layouts/calendar.njk`: floating navigation on both event and annual calendar pages docks when the footer intersects the viewport. Destination rules are specified separately for each page type.
- Coverage gaps: checks inspect generated markup and script source but do not simulate keyboard or screen-reader use, actual HTMX request success/failure, network latency or indicator visibility timing, browser history integration, storage-denied execution, or live operating-system theme changes. A footer landmark is present, but there is no evidence here of a skip link or broader accessibility audit; neither is claimed as a requirement.
