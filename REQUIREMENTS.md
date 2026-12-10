# Work Intelligence LP — requirements

## Purpose and audience

Public landing page and installer distribution for Work Intelligence. Initial audience is the owner and personal pilot users; future audience is consulting-client decision makers and authorized employees. Position the product as local-first work activity intelligence that helps users understand work patterns and AI-assisted outcomes, not as surveillance or a proven productivity scoring system. Internal product requirements and roadmap are maintained separately in the private application repository.

## Public site scope

- Explain the purpose, local-first privacy model, user-controlled capture and actual supported platforms in plain language. Distinguish implemented capabilities from planned features; avoid unsupported time-saving, security or customer claims.
- Provide a clear download path to approved public GitHub Releases once artifacts exist. Before release, display availability honestly; no fake download, public pilot artifact or Windows availability claim. macOS first, Windows planned.
- Explain installation prerequisites, permissions, update behavior and support/contact route when approved. No invented contact, pricing, testimonials or customer data. Commercial inquiry CTA and conversion goals require owner approval before launch.
- Keep plain HTML/CSS, GitHub Pages and GitHub Releases; responsive, accessible, fast and usable without a backend. No tracking, third-party scripts, forms or analytics by default. Public download needs no GitHub account.

## Release boundary and acceptance

Private Agent CI owns build, tests, signing and allowlisted release assets. LP owns static pages and public release links, never application source, signing keys, user data or committed binaries. Public downloads and signed updater metadata must match approved version/platform assets; verify anonymous HTTPS access, signatures and update/recovery in the Agent release process before announcing availability. Check mobile/desktop rendering, keyboard navigation, readable contrast, metadata and links. Keep website claims consistent with verified product status.

Recorded baseline (2026-12-10): static site documented as live; no confirmed public installers or signed updates. Private personal pilot builds are not commercial releases. Commercial messaging, support channel, conversion targets and any analytics remain pending decisions; do not activate them by implication.
