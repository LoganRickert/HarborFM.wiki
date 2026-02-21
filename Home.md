# HarborFM Wiki & User Guide

This wiki helps you get started with HarborFM and find answers for specific tasks. HarborFM is an open-source podcast creation tool: you build episodes from segments (record or upload clips, add intros and bumpers from your library), then export a final audio file and RSS feed.

Screenshots referenced in the guides live in the repository’s [`screenshots/`](../blob/main/screenshots/) folder. For installation, API reference, and environment variables, see the main [README](../blob/main/README.md).

---

## Table of contents

### Getting started

- **[Getting started](getting-started.md)** - First-time setup, creating your admin account, first show and episode, and next steps.

### Account & auth

- **[Account](Account.md)** - Sign in, registration, two-factor auth, password reset, profile, and API keys.

### Podcasts & episodes

- **[Podcasts](Podcasts.md)** - Creating a show, settings and artwork, collaborators and permissions.
- **[Episodes](Episodes.md)** - Creating episodes, the episode editor, and publishing.
- **[Segments](Segments.md)** - Recording, uploading, library inserts, trim/split/silence, transcripts and LLM, making the final episode.
- **[Library](Library.md)** - Managing reusable audio (intros, outros, bumpers).

### Recording & delivery

- **[Group calls](Group-calls.md)** - WebRTC remote recording: starting and joining calls, settings and recordings.
- **[Export and delivery](Export-and-delivery.md)** - Podcast delivery (RSS + audio): overview, S3/R2, FTP/SFTP/WebDAV/IPFS/SMB.
- **[Public feeds and embed](Public-feeds-and-embed.md)** - Public feeds and embedding the episode player.

### Admin & deployment

- **[Admin and settings](Admin-and-settings.md)** - Global settings, user management, SSO (OIDC/SAML), troubleshooting.
- **[Deployment](Deployment.md)** - Docker and Compose, Terraform (AWS/Vultr), environment variables.
