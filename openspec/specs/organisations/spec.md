# Organisations Specification

## Purpose

Describe the current organisation directory and organisation profile pages: organisation listing, identity and links, associated events, and event-associated videos. This baseline does not duplicate homepage behaviour.

## Requirements

### Requirement: Organisation directory

The `/organizacions/` page SHALL identify itself as `Organizacións`, explain that it lists entities behind events published on Rastrexando, and list configured organisations in Galician alphabetical order by name. Each entry SHALL show the organisation name, a count of associated events and a link to its profile.

#### Scenario: Directory with configured organisations
- **WHEN** organisations are configured
- **THEN** the directory lists each organisation alphabetically by name
- **AND** each entry links to `/organizacions/<slug>/` and shows its associated-event count

#### Scenario: Organisation has no events
- **WHEN** an organisation has no matching published event
- **THEN** its directory entry shows a count of zero events
- **AND** its profile link remains available

### Requirement: Organisation avatar fallback

The directory and profiles SHALL show a local organisation logo when `logo` is configured. Otherwise, they SHALL show initials derived from the organisation name with a deterministic colour style derived from its slug; generated initials and colours SHALL not depend on a remote avatar service.

#### Scenario: Organisation has a logo
- **WHEN** the organisation has a `logo` path
- **THEN** its local logo is displayed

#### Scenario: Organisation has no logo
- **WHEN** no logo is configured
- **THEN** the organisation name's initials and generated avatar colours are displayed

### Requirement: Organisation profile identity and external links

Each organisation profile SHALL show breadcrumbs to `Inicio` and `Organizacións`, an `Organización` eyebrow and the organisation name as its H1. It SHALL show each configured website, Facebook and Instagram link using the corresponding visible label, and omit links that are not configured.

#### Scenario: Organisation has several external links
- **WHEN** website, Facebook and Instagram URLs are configured
- **THEN** the profile offers `Web`, `Facebook` and `Instagram` links to those destinations

#### Scenario: Organisation has no external links
- **WHEN** `links` is absent or contains no supported URLs
- **THEN** no external-link list is displayed

### Requirement: Organisation profile events

A profile SHALL list all published events whose `organizers` includes the organisation's slug, ordered by descending event date. The `Eventos publicados` section SHALL show the matching event count with singular/plural Galician wording and render each matching event as an event card.

#### Scenario: Organisation has multiple events
- **WHEN** an organisation is associated with events on different dates
- **THEN** its profile lists those events newest first
- **AND** the section reports the total using `evento relacionado` or `eventos relacionados` as appropriate

#### Scenario: Organisation has no events
- **WHEN** no published event references the organisation's slug
- **THEN** the profile shows an empty event grid and reports zero `eventos relacionados`

### Requirement: Organisation profile videos

When event-associated videos are attributed to the organisation through its events, the profile SHALL show a `Vídeos` section after the events section, with the related video count and video cards. It SHALL provide a `Ver todos` link to the video catalogue with the organisation filter in the URL. When no such videos exist, the video section SHALL be omitted.

#### Scenario: Organisation has associated videos
- **WHEN** one or more eligible collected videos belong to an event referencing the organisation
- **THEN** the profile lists those videos and reports the count with singular or plural Galician wording
- **AND** `Ver todos` links to `/videos/?organizacion=<slug>`

#### Scenario: Organisation has no associated videos
- **WHEN** no collected video belongs to an event referencing the organisation
- **THEN** the profile omits the `Vídeos` section

## Evidence and verification

- `organizacions.njk`: directory heading/description, alphabetic organisation iteration, avatar rendering, event counts and profile links.
- `organizacion.njk`: profile breadcrumbs, metadata, avatar and external links, event and video sections, counts and filtered catalogue link.
- `.eleventy.js`: `sortOrganizations` (Galician locale, base sensitivity), `eventsForOrganization` (slug membership and descending event-date order), `videosForOrganization` (event organizer-slug membership), and deterministic `organizationInitials` / `organizationAvatarStyle` filters.
- `_data/organizations.json` and `_data/standalone-videos.json`: data sources; standalone videos have no event association and therefore are not attributed to organisation profiles by `videosForOrganization`.
- `scripts/check-build.js`: checks directory and profile generation/link inclusion, alphabetic directory order, generated avatar markup/no remote-avatar services, that associated events appear in profiles, and that associated video thumbnails appear after events with the filtered-catalogue link. It also checks organisation slug/name uniqueness, canonical-link uniqueness and local-logo/source integrity.
- Coverage gaps: existing checks validate the current generated catalogue rather than controlled fixtures for an empty organisation/event/video set, equal-date ordering, each external-link permutation or each fallback identity. Profile text/count formatting and link destinations are not exhaustively asserted for every organisation.
- Ambiguity: the current directory template renders an empty grid if there are no configured organisations and has no explicit empty-state message; no additional empty-state behaviour is specified. Sorting ties have no explicit product-level tie-break rule.
