# Work Intelligence

Public landing page and release distribution location for Work Intelligence. See [site requirements](REQUIREMENTS.md) for audience, scope and release acceptance.

The site is plain HTML and CSS with no build step, tracking, third-party scripts, or server dependencies. Serve the repository root as static files; GitHub Pages can publish this root directly using branch deployment and `.nojekyll`.

The public [Releases page](https://github.com/specdest-org/work-intelligence-lp/releases) is the distribution location for approved installers. This repository contains website source only; application source, signing keys, activity data, and installer binaries must not be committed here. An installer is available only when a real public release contains it. macOS is the first target; Windows is planned.
