# AGENTS.md

Guidelines for coding agents integrating `@moodymusic/nodelink-source` from official GitHub Releases.

## Pointers
- Release package install: `npm install https://github.com/moodymusic-labs/MOODY-NODELINK/releases/download/v1.0.0/moodymusic-nodelink-source-1.0.0.tgz`
- Protocol reference: [docs/NODELINK_INTEGRATION.md](docs/NODELINK_INTEGRATION.md)
- Developer Portal: `https://labs.moodymusic.xyz`

## Rules
1. Require Node >= 18 built-in `fetch` with zero runtime dependencies.
2. Never follow `3xx` redirects on stream requests (`redirect: 'manual'`), and always attach `X-Moody-Api-Key`.
3. Keep all identifiers and documentation branded to MOODY MUSIC (`MOODY_MEDIA_CORE`).
