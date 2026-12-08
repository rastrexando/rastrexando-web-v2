# Rastrexando Web V2

## Overview
- Eleventy static site, Galician language
- Catalogs "rastrexos" (treasure hunts) and "andainas" (walking events) across Galicia
- Requires Node.js 24.x and npm; install dependencies with `npm ci`
- Dev: `npx @11ty/eleventy --serve`
- Build: `npm run build` (cleans `_site/` before running Eleventy)
- Checks: `npm test` (builds the site and runs `scripts/check-build.js`)

## Structure
- `calendarios/<year>/<slug>.njk` — event files
- `recursos/imaxes/<year>/` — event images
- `_includes/layouts/` — Nunjucks layouts (post, base, calendar, skeleton)
- `_data/` — site data (years.json, site.js)
- `.eleventy.js` — config (filters, collections, shortcodes)

## Event Frontmatter
```yaml
layout: post
tags: ["post", "<year>", "<rastrexo|andaina|orientacion|outro>"]
title: "<event title>"
date: <YYYY-MM-DD>
organizers:
  - <organization-slug>
source_url: <optional original announcement or registration URL>
location: "<city>, <municipality>"
province: "<optional province>"
map_lat: <optional approximate latitude>
map_lng: <optional approximate longitude>
image: <year>/<image-filename>
```

Approximate coordinates and province are resolved from `_data/locations.json` when the `location` text matches an entry. Use front matter fields only to override a catalogue entry. Catalogue coordinates represent the locality centre or general event area; never replace them with exact coordinates printed on a poster or assume those coordinates are a departure point.

For a new location, first run `npm run geocode -- "<location>"`. Validate the candidate manually, then add it with `npm run geocode -- "<location>" --add --lat <latitude> --lng <longitude> --province <province>`. The script returns the existing catalogue entry without a network request when available; otherwise, it returns up to three OpenStreetMap/Nominatim candidates. The script never writes during lookup and must not be run in batches or in parallel, in accordance with Nominatim usage limits.

When a poster contains a QR code, decode and validate it. Add useful, publicly available event-specific destinations directly to the event page so visitors do not need to scan the poster themselves. Do not publish destinations that return errors or are not public yet; preserve the poster's QR instruction and revisit the URL later. Classify ambiguous related activities as `outro` rather than defaulting to `rastrexo`.

Organizations are stored in `_data/organizations.json` and referenced by stable slugs in the `organizers` array. Reuse an existing organization before creating one. Only assign an organizer when the source explicitly identifies it as responsible for the event; do not infer it from the venue, locality, prior editions, the account sharing a post, or collaborator logos. When no organizer is confirmed, omit `organizers` and preserve the announcement as `source_url`. Organization profile URLs belong in the organization entity; `source_url` is reserved for an event-specific original announcement, registration page, or other direct source. Omit `source_url` when no direct source exists. Historical events may still use `source_name` and `source_url` as a compatibility fallback. The `organizers` array supports multiple organizations. The site generates the `/organizacions/` directory, a profile for each organization, and links between events sharing an organization.

Organization avatars use a local `logo` path under `recursos/imaxes/organizacions/` plus an official HTTP(S) `logo_source`. The logo filename must match the organization slug. Do not hotlink remote images or use event posters as organization logos. Organizations without a verified logo automatically receive deterministic initials and colors generated from their name and slug.

```yaml
videos: # optional
  - id: <youtube-video-id>
    title: "<video title>"
    published: <YYYY-MM-DD upload date>
    channel: "<YouTube channel name>"

notices: # optional; rendered between event information and the map
  - date: <YYYY-MM-DD>
    message: "<notice text>"
```

Notices support multiple entries, each with a `YYYY-MM-DD` date and a message in Galician. Use frontmatter `notices` for corrections and important information; the layout renders them after the event information card and before the map. Do not insert the `renderNotice` shortcode directly into the event body: it would appear after the map and videos.

Video `channel` is required and identifies the YouTube publisher, whether it is an organization, team, or individual; it must not be inferred from the event organizers. `published` is also required and must contain the real YouTube publication date. Videos are ordered by `published`, and displayed publication dates always include the year. The home page features the three most recently published videos regardless of event year. The full catalogue lives at `/videos/`, supports client-side filtering by channel, organization, and event year with filters preserved in the URL, and organization profiles list videos from their events.

Compilations and other videos that cannot be assigned to exactly one event belong in `_data/standalone-videos.json`, using the same `id`, `title`, `published`, and `channel` fields. Standalone videos appear in the main catalogue and latest-video ordering but have no event year, organization association, or event detail link; their titles link directly to YouTube. Never duplicate one YouTube ID across multiple events; use a standalone entry for multi-event videos.

## Home page

`index.njk` paginates `collections.featured`, labelled «Destacados»: future events in ascending event-date order (4 per page), or the 4 most recent events in descending event-date order when no future events exist. Do not reverse pagination: the collection already sets the intended order. Selection is evaluated at build time; avoid labels promising upcoming events on a static page. Keep `pagination.generatePageOnEmptyData: true` so an empty catalogue cannot cause `/` to return 404. Only when the entire catalogue is empty, omit the featured section and divider, and start with the active-year calendar as H1; otherwise «Destacados» is H1 and the calendar is H2. Latest videos follow the calendar.

## Interactive calendar maps

The home page and annual pages reuse the `renderCalendarMap` shortcode defined in [`.eleventy.js`](.eleventy.js). It receives the collection for the visible year, resolves coordinates using the same rules as event pages (`map_lat`/`map_lng` overrides and [`_data/locations.json`](_data/locations.json) as the catalogue), and generates JSON only for that year. Events without valid coordinates are omitted.

[`recursos/js/calendar-map.js`](recursos/js/calendar-map.js) renders the data with Leaflet, groups events with identical coordinates into one marker, and uses MarkerCluster for nearby points. It also initializes individual event maps with Leaflet. Past/upcoming status is calculated from local dates in the browser, so it does not require rebuilding the site. Maps initialize on `DOMContentLoaded` and after `htmx:afterSettle`; all active map instances are removed before each swap to prevent residual layers.

Leaflet and MarkerCluster versions are pinned in [`package.json`](package.json). Eleventy copies their distributions from `node_modules` to `/recursos/vendor/`; no CDN is used. To update them, change versions with npm, run `npm test`, and check the home page, active-year and historical-year maps. Map tiles come from OpenStreetMap and require a network connection in the browser.

## Conventions
- Filenames: lowercase, hyphenated, preserve Roman numerals (e.g., `ix-rastrexo-camos.njk`)
- Images stored in `recursos/imaxes/<year>/` and referenced as `<year>/filename.ext`
- Tags must include: "post", year, and type (`rastrexo`, `andaina`, `orientacion`, or `outro`)
- Year directories must exist in both `calendarios/` and `recursos/imaxes/`
- Year must be listed in `_data/years.json`

## Behavioural specifications (OpenSpec)

- [`openspec/specs/`](openspec/specs/) records agreed product behaviour; this file remains the source for repository conventions. See [`openspec/README.md`](openspec/README.md) for the specification index, scope and verification limits. The baseline covers current public-page behaviour, not individual event content or every implementation detail.
- Write OpenSpec artifacts in clear British English; preserve literal Galician UI strings and existing identifiers.
- For substantial behavioural changes, review the relevant specs and propose updates under `openspec/changes/` before implementation. Routine event, video and organisation content edits do not require a change proposal.
- Repository-local workflow skills live in `.agents/skills/` (universal agents target). OpenSpec CLI 2.2.0 was used for initial setup. Refresh generated skills with `openspec update`; keep project guidance in `openspec/config.yaml`, not generated skills.
- Validate with `openspec validate --all --strict --no-interactive` and run `npm test` for website checks. Specification validation does not establish implementation correctness; report coverage gaps and discrepancies explicitly.
- `.agents/` and `openspec/` must remain excluded in `.eleventyignore` so internal Markdown never becomes public pages.

## Skills
- [Create Event](.agents/skills/create-event/SKILL.md) — create new rastrexos/andainas. Custom skills share `.agents/skills/` with generated OpenSpec skills; keep custom names distinct from OpenSpec's built-ins.
