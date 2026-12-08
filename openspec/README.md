# Rastrexando specifications

These main specifications document the current public website. They are a reviewed
behavioural baseline, not a feature proposal, an exhaustive record of implementation
details or proof that every scenario has an automated test.

## Specification index

| Capability | Scope |
| --- | --- |
| [Homepage](specs/homepage/spec.md) | Featured-event selection, pagination, active year, recent videos and archive order |
| [Event pages](specs/event-pages/spec.md) | Event information, notices, attribution, related events, embeds, sharing, navigation and reusable event cards |
| [Organisations](specs/organisations/spec.md) | Directory, local logos and fallback identity, profiles, associated events and videos |
| [Calendars](specs/calendars/spec.md) | Calendar archive, configured annual pages, month groups and year navigation |
| [Maps](specs/maps/spec.md) | Approximate coordinates, annual markers and clusters, browser-date status, controls and navigation lifecycle |
| [Video catalogue](specs/video-catalogue/spec.md) | Combined catalogue, card destinations, URL-synchronised filters and static fallback |
| [Shared interface](specs/site-interface/spec.md) | Header/footer, theme, enhanced navigation, floating controls and loading feedback |
| [Information and discovery](specs/information-and-discovery/spec.md) | Help/about/contact, 404 document, canonical/social metadata, JSON-LD, sitemap, robots and explicit historical aliases |

## Reading and changing specs

- Read [AGENTS.md](../AGENTS.md) for repository and content-publication conventions.
  The specs describe behaviour; they do not replace those working instructions.
- Write artifacts in British English, retaining literal Galician interface strings
  and existing identifiers such as `organizers` and `organizationsForVideos`.
- Plan substantial behavioural changes under `changes/` before implementation;
  review and archive the completed change to keep these main specs aligned.
- Routine event, video and organisation content edits do not require proposals.
- Workflow skills, including the custom `create-event` skill, are versioned in
  [`.agents/skills/`](../.agents/skills/). Do not edit generated OpenSpec skills to
  hold project-specific policy; use `config.yaml` and repository guidance.

## Validation and verification

```sh
openspec validate --all --strict --no-interactive
npm test
```

OpenSpec validates document structure. `npm test` builds the site and checks its
output and selected script/source contracts. Neither command by itself establishes
full browser interaction correctness. Every spec ends with evidence and specific
coverage gaps. No new behavioural fixtures or browser tests were added for this
baseline, and the website's functionality was not changed.

Important boundaries:

- Featured events use a strict build-time timestamp comparison; map status uses
  browser-local calendar dates at initialisation. Month highlighting is build-local,
  and relative-date labels use elapsed-time calculations. These are intentionally
  documented separately, not silently harmonised.
- Annual-map coordinate resolution uses nullish fallback and numeric checks;
  event-page markup uses truthy fallback. Invalid, null or zero values are not
  assumed to behave identically across these paths.
- The unused `data-geo-url`/geo-app handoff helper is documented as an implementation
  note under maps, not a public capability currently available in the templates.
- Existing event pages do not provide dedicated on-site registration, calendar
  downloads or user accounts. Source URLs may lead to external registration.
- No new rich-result guarantees, exact departure-point coordinates, automatic
  midnight refresh, global accessibility certification or HTTP redirect status is
  implied by these specs.

The baseline is for public behaviour, not deployment internals, external-service
availability or a separate specification for every historical event. `.agents/`
and `openspec/` must remain excluded from Eleventy's published output.
