# MOODY MUSIC NodeLink Source (`@moodymusic/nodelink-source`)

[![Release v1.0.0](https://raw.githubusercontent.com/moodymusic-labs/.github/main/profile/assets/badge-release-v1.svg)](https://github.com/moodymusic-labs/MOODY-NODELINK/releases/tag/v1.0.0)
[![License: MIT](https://raw.githubusercontent.com/moodymusic-labs/.github/main/profile/assets/badge-license-mit.svg)](LICENSE)

Official **NodeLink** (`PerformanC/NodeLink`) custom music source plugin powered directly by **MOODY MUSIC (`MOODY_MEDIA_CORE`)** using `X-Moody-Api-Key`. Enables Discord music bots running NodeLink v4 APIs to search and stream MOODY tracks, playlists, and EQ radio mixes.

> This repository publishes official release packages (`.tgz`) and integration documentation. Download versioned bundles from [Releases](https://github.com/moodymusic-labs/MOODY-NODELINK/releases).

---

## Features

- **Native Search & Radio Prefixes:**
  - `mdsearch:<query>` searches MOODY catalog tracks (`GET /api/v1/search?type=songs`).
  - `mdrec:<trackId>` resolves MOODY Radio Mix suggestions (`GET /api/v1/recommendations/next`).
- **Canonical URL Resolution:**
  - `https://player.moodymusic.xyz/track/<id>`
  - `https://player.moodymusic.xyz/playlist/<uuid>`
  - `https://player.moodymusic.xyz/playlists/shared/<slug>`
- **Secure Streaming:**
  - Consumes `MOODY_MEDIA_CORE` signed proxy URLs (`mm_s_*`, 15-minute TTL) and `mm_a_*` artwork URLs.
  - Sends `X-Moody-Api-Key` headers inside `getTrackUrl` / `loadStream` and blocks unexpected `3xx` redirects (`redirect: 'manual'`).
- **Zero External Dependencies:** Pure ESM (`Node >= 18`).

---

## Partner & Legal Requirement (`playback:stream`)

> Audio streaming (`GET /api/v1/tracks/:id/play` + `/api/v1/stream/proxy`) requires an Admin-approved **`LABS_PARTNER`** API key via `https://labs.moodymusic.xyz` with the `playback:stream` scope granted. Standard self-service sandbox keys on `https://labs.moodymusic.xyz` support metadata lookup, lyrics, 10-band EQ curves, and Web embeds.

---

## Installation (From GitHub Release)

### 1. Install from npm

```bash
npm install @moodymusic/nodelink-source
```

Or download `moodymusic-nodelink-source-1.0.0.tgz` from [GitHub Releases](https://github.com/moodymusic-labs/MOODY-NODELINK/releases/tag/v1.0.0) and install locally:

```bash
npm install ./moodymusic-nodelink-source-1.0.0.tgz
```

### 2. Register in NodeLink Plugin Hook

```js
import registerMoodyNodeLinkPlugin from '@moodymusic/nodelink-source';

export default function initPlugins(nodelink) {
  registerMoodyNodeLinkPlugin(nodelink, {
    apiBaseUrl: 'https://api.moodymusic.xyz/api/v1',
    apiKey: process.env.MOODY_API_KEY,
  });
}
```

### 3. Direct Usage

```js
import { MoodyNodeLinkSource } from '@moodymusic/nodelink-source';

const moodySource = new MoodyNodeLinkSource({
  apiBaseUrl: 'https://api.moodymusic.xyz/api/v1',
  apiKey: process.env.MOODY_PARTNER_API_KEY,
});

const results = await moodySource.resolve('mdsearch:Lambiyaan Si Judaiyaan');
const firstTrack = results.data[0];

const urlInfo = await moodySource.getTrackUrl(firstTrack.info);
const audio = await moodySource.loadStream(firstTrack.info, urlInfo);
// Pipe audio.stream (audio.type = 'audio/mp4') to your voice encoder
```

---

## Documentation

- [NodeLink Integration & Protocol Guide (`docs/NODELINK_INTEGRATION.md`)](docs/NODELINK_INTEGRATION.md)
- [AI Agent Integration Guide (`AGENTS.md`)](AGENTS.md)
- [Changelog (`CHANGELOG.md`)](CHANGELOG.md)
- [MOODY MUSIC Labs Portal](https://labs.moodymusic.xyz)

## License

[MIT](LICENSE)
