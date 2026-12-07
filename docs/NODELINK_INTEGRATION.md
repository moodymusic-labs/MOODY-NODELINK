# NodeLink Integration & Protocol Reference

## Lifecycle Mapping

1. `isLinkMatch(identifier)` matches `mdsearch:`, `mdrec:`, `/track/:id`, `/playlist/:uuid`, and `/playlists/shared/:slug`.
2. `resolve(identifier)` maps MOODY responses into Lavalink v4 `loadType` payloads (`search`, `track`, `playlist`, `empty`) with `sourceName: 'moodymusic'`.
3. `getTrackUrl(decodedTrack)` calls `GET /api/v1/tracks/:id/play` right before playback so expired `mm_s_*` tokens (`15m` TTL) are refreshed automatically even after sitting in a long Discord queue.
4. `loadStream(decodedTrack, urlInfo, opts)` forwards `X-Moody-Api-Key` and optional HTTP `Range` headers with `redirect: 'manual'`.

## Cluster Worker Compatibility

`MoodyNodeLinkSource` stores no per-socket mutable state inside `search` or `resolve`, and returns explicit `headers` inside `getTrackUrl`, allowing NodeLink specialized source workers and playback workers to communicate cleanly.
