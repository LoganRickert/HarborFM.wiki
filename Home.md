# HarborFM Wiki & User Guide

This wiki helps you get started with HarborFM and find answers for specific tasks. HarborFM is an open-source podcast creation tool: you build episodes from segments (record or upload clips, add intros and bumpers from your library), then export a final audio file and RSS feed.

Screenshots referenced in the guides live in the repository’s [`screenshots/`](../blob/main/screenshots/) folder. For installation, API reference, and environment variables, see the main [README](../blob/main/README.md).

---

## Table of contents

### Getting started

- **[Getting started](getting-started.md)** - First-time setup, creating your admin account, first show and episode, and next steps.

### Account & auth

- **[Account](account/README.md)** - Sign in, registration, two-factor auth, password reset, profile, and API keys.

### Podcasts & episodes

- **[Podcasts](podcasts/README.md)** - Creating a show, settings and artwork, collaborators and permissions.
- **[Episodes](episodes/README.md)** - Creating episodes, the episode editor, and publishing.
- **[Segments](segments/README.md)** - Recording, uploading, library inserts, trim/split/silence, transcripts and LLM, making the final episode.
- **[Library](library/README.md)** - Managing reusable audio (intros, outros, bumpers).

### Recording & delivery

- **[Group calls](group-calls/README.md)** - WebRTC remote recording: starting and joining calls, settings and recordings.
- **[Export and delivery](export-and-delivery/README.md)** - Podcast delivery (RSS + audio): overview, S3/R2, FTP/SFTP/WebDAV/IPFS/SMB.
- **[Public feeds and embed](public-feeds-and-embed/README.md)** - Public feeds and embedding the episode player.

### Admin & deployment

- **[Admin and settings](admin-and-settings/README.md)** - Global settings, user management, SSO (OIDC/SAML), troubleshooting.
- **[Deployment](deployment/README.md)** - Docker and Compose, Terraform (AWS/Vultr), environment variables.
