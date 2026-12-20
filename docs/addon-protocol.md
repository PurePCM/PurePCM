# Building a PurePCM Plugin (HTTP Addon Protocol v1)

PurePCM uses a **declarative HTTP JSON Addon Protocol**. By default, the PurePCM app is purely a hi-res audio player and plugin host. Anyone can build and publish a plugin that provides **catalogs**, **search**, **metadata**, and/or **audio stream URLs**.

Users install a plugin by pasting its public `manifest.json` URL into **PurePCM → Home → Plugins → Add Plugin**.

---

## Table of Contents

1. [How Plugins Work](#1-how-plugins-work)
2. [Plugin Capabilities (`resources`)](#2-plugin-capabilities-resources)
3. [Manifest Specification (`manifest.json`)](#3-manifest-specification-manifestjson)
4. [Required & Optional Endpoints](#4-required--optional-endpoints)
5. [Data Object Schemas](#5-data-object-schemas)
6. [Stream Resolution & Multi-Source Matching](#6-stream-resolution--multi-source-matching)
7. [Authentication (`configSchema`)](#7-authentication-configschema)
8. [Security, Limits & Rules](#8-security-limits--rules)
9. [Static-Hosted Plugins (No Server)](#9-static-hosted-plugins-no-server)
10. [Minimal Working Example (Cloudflare Worker)](#10-minimal-working-example-cloudflare-worker)
11. [Testing Your Plugin Checklist](#11-testing-your-plugin-checklist)

---

## 1. How Plugins Work

Every plugin is defined by a `manifest.json` URL. All other endpoints are resolved **relative to the directory containing `manifest.json`** (the plugin's **base URL**).

For example, if a user installs:
```text
https://my-addon.example.com/v1/manifest.json
```
then the base URL is `https://my-addon.example.com/v1/`, and PurePCM calls:
- `https://my-addon.example.com/v1/catalog/{catalogId}.json`
- `https://my-addon.example.com/v1/search.json?q=...`
- `https://my-addon.example.com/v1/meta/{type}/{id}.json`
- `https://my-addon.example.com/v1/stream/track/{id}.json`

Relative artwork URLs (`logo`, `cover_url`, `image_url`) and stream URLs are resolved against the same base URL (e.g., `/logo.png` → `https://my-addon.example.com/logo.png`, `covers/1.jpg` → `https://my-addon.example.com/v1/covers/1.jpg`).

> **CORS:** Include `Access-Control-Allow-Origin: *` and allow `GET, POST, OPTIONS` plus `Range`, `X-App-Client`, and any custom header from your `configSchema`.

---

## 2. Plugin Capabilities (`resources`)

Declare only the resources your plugin implements:

| Resource | Purpose | Enables |
|---|---|---|
| `catalog` | Home screen shelves (`hero`, `carousel`, `grid`, `list`) | Browsing on Home |
| `search` | Keyword search across your catalog | Search tab & community share picker |
| `meta` | Full detail for a `track`, `album`, `artist`, or `playlist` | Album/Artist/Playlist pages & shared track playback |
| `stream` | Resolves playable HTTP(S) audio URLs for a track | Audio playback, quality switching & offline download |

### Three Common Plugin Types
1. **All-in-one Plugin**: `["catalog", "search", "meta", "stream"]` (e.g., Navidrome/Jellyfin bridge, Internet Archive FLAC addon).
2. **Catalog / Discovery-only Plugin**: `["catalog", "search", "meta"]` (e.g., MusicBrainz charts, curated playlists).
3. **Stream-only Plugin**: `["stream"]` with `idPrefixes: ["isrc:", "mbid:"]` (provides lossless streams for tracks from *other* plugins!).

---

## 3. Manifest Specification (`manifest.json`)

```json
{
  "protocolVersion": 1,
  "id": "com.example.myaddon",
  "name": "My Lossless Addon",
  "version": "1.0.0",
  "description": "High-resolution 16/24-bit FLAC catalog.",
  "author": "Your Name",
  "homepage": "https://example.com",
  "logo": "/logo.png",
  "resources": [
    { "name": "catalog" },
    { "name": "search", "types": ["tracks", "albums", "artists", "playlists"] },
    { "name": "meta", "types": ["track", "album", "artist", "playlist"] },
    { "name": "stream", "idPrefixes": ["trk_", "isrc:", "mbid:"] }
  ],
  "catalogs": [
    {
      "id": "featured-albums",
      "title": "Featured Albums",
      "subtitle": "24-bit masters",
      "itemType": "albums",
      "layout": "hero",
      "pageSize": 10
    },
    {
      "id": "fresh-tracks",
      "title": "Fresh Tracks",
      "subtitle": null,
      "itemType": "tracks",
      "layout": "list",
      "pageSize": 12
    }
  ],
  "idPrefixes": ["trk_", "alb_", "art_", "pl_"],
  "behaviorHints": {
    "requiresAuth": false,
    "supportsScrobble": false,
    "supportsRange": true,
    "maxConcurrentStreams": 2
  },
  "configSchema": [
    {
      "key": "accessToken",
      "label": "Access Token (optional)",
      "type": "secret",
      "required": false,
      "injectAs": { "header": "X-Plugin-Token" }
    }
  ]
}
```

### Manifest Fields

| Field | Required | Type | Notes |
|---|---|---|---|
| `protocolVersion` | **Yes** | `number` | Must be `1`. |
| `id` | **Yes** | `string` | Unique identifier matching `^[a-zA-Z0-9._-]+$` (reverse-DNS recommended). |
| `name` | **Yes** | `string` | Display name shown in the Plugins Manager. |
| `version` | No | `string` | Semantic version (defaults to `"1.0.0"`). |
| `description` | No | `string` | Short summary shown in the Plugins Manager. |
| `author` | No | `string` | Creator/maintainer name. |
| `homepage` | No | `string` | Optional link to repo or site. |
| `logo` | No | `string` | Absolute HTTPS URL or path relative to manifest base URL. |
| `resources` | **Yes** | `array` | String names (`"catalog"`) or objects (`{ "name": "stream", "types": [...], "idPrefixes": [...] }`). |
| `catalogs` | If `catalog` | `array` | Home shelves. `itemType`: `tracks \| albums \| artists \| playlists`. `layout`: `hero \| carousel \| grid \| list`. `pageSize`: `1..50` (default `12`). |
| `idPrefixes` | No | `string[]` | Default ID prefixes handled by your plugin. |
| `behaviorHints` | No | `object` | `requiresAuth` (bool), `supportsScrobble` (bool), `supportsRange` (bool, default `true`), `maxConcurrentStreams` (`1..8`, default `2`). |
| `configSchema` | No | `array` | User-configurable inputs/secrets (see [Section 7](#7-authentication-configschema)). |

---

## 4. Required & Optional Endpoints

All endpoints return `Content-Type: application/json` with HTTP `200`.

### 4.1 `GET /manifest.json`
Returns the manifest object above.

### 4.2 `GET /catalog/{catalogId}.json`
Query parameters:
- `limit` (optional integer, defaults to manifest `pageSize`)
- `cursor` (optional string for pagination)

Response:
```json
{
  "id": "fresh-tracks",
  "title": "Fresh Tracks",
  "subtitle": null,
  "itemType": "tracks",
  "layout": "list",
  "items": [ /* Track, Album, Artist, or Playlist objects matching itemType */ ],
  "nextCursor": null
}
```
> Empty shelves are automatically hidden in the app.

### 4.3 `GET /search.json`
Query parameters:
- `q` (required string, trimmed, max 120 chars)
- `type` (optional: `all | tracks | albums | artists | playlists`, default `all`)
- `limit` (optional integer, default `24`)

Response:
```json
{
  "tracks": [],
  "albums": [],
  "artists": [],
  "playlists": []
}
```

### 4.4 `GET /meta/{type}/{id}.json`
Supported `type` values: `track`, `album`, `artist`, `playlist`.

- **`GET /meta/track/{id}.json`**
  ```json
  { "track": { /* Track object */ } }
  ```
- **`GET /meta/album/{id}.json`**
  ```json
  {
    "album": { /* Album object */ },
    "tracks": [ /* Track objects */ ]
  }
  ```
- **`GET /meta/artist/{id}.json`**
  ```json
  {
    "artist": { /* Artist object */ },
    "albums": [ /* Album objects */ ],
    "tracks": [ /* Track objects */ ]
  }
  ```
- **`GET /meta/playlist/{id}.json`**
  ```json
  {
    "playlist": { /* Playlist object */ },
    "tracks": [ /* Track objects */ ]
  }
  ```

### 4.5 `GET /stream/track/{id}.json`
Query parameters passed automatically by PurePCM (when available):
- `isrc`: International Standard Recording Code (best for cross-plugin matching)
- `mbid`: MusicBrainz Recording ID
- `artist`: artist name
- `title`: track title
- `duration`: duration in seconds

Response:
```json
{
  "streams": [
    {
      "id": "src_24_96",
      "url": "https://cdn.example.com/audio/trk_123.flac?token=...",
      "headers": {
        "X-Custom-Header": "optional-value"
      },
      "expiresAt": "2026-12-19T15:00:00Z",
      "format": "FLAC",
      "sampleRateHz": 96000,
      "bitDepth": 24,
      "bitrateKbps": 3200,
      "fileSizeBytes": 84213000,
      "qualityLabel": "24-bit / 96kHz FLAC",
      "providerName": "Edge CDN",
      "seekable": true
    }
  ]
}
```
> **Note:** Stream objects accept both camelCase and snake_case (`sampleRateHz`/`sample_rate_hz`, `bitDepth`/`bit_depth`, `bitrateKbps`/`bitrate_kbps`, `fileSizeBytes`/`file_size_bytes`, `qualityLabel`/`quality_label`).
> Return HTTP `404` if your plugin doesn't have the track.

### 4.6 `POST /scrobble.json` *(Optional)*
Called only if `behaviorHints.supportsScrobble` is `true` (best-effort, 4s timeout):
```json
{
  "trackId": "trk_123",
  "title": "Song Title",
  "artist": "Artist Name",
  "durationSeconds": 245
}
```
Return `{ "ok": true }`.

---

## 5. Data Object Schemas

PurePCM assigns plugin metadata automatically, so you don't need to include `pluginId`, `pluginName`, `manifestUrl`, or `baseUrl`.

### Track
```json
{
  "id": "trk_123",
  "title": "Midnight Signal",
  "artist_id": "art_1",
  "artist_name": "Velvet Signal",
  "album_id": "alb_1",
  "album_title": "Analog Dreams",
  "duration_seconds": 245,
  "cover_url": "/covers/alb_1.jpg",
  "format": "FLAC",
  "sample_rate_hz": 96000,
  "bit_depth": 24,
  "file_size_bytes": 84213000,
  "play_count": 42,
  "isrc": "USRC17607839",
  "mbid": "b1a9c0e6-0000-0000-0000-000000000000",
  "sources": [
    {
      "id": "src_24_96",
      "source_number": 1,
      "format": "FLAC",
      "sample_rate_hz": 96000,
      "bit_depth": 24,
      "file_size_bytes": 84213000,
      "quality_label": "24-bit / 96kHz FLAC"
    }
  ]
}
```
*Only `id` is strictly required; provide as many metadata fields as you have for best UI and DAC quality selection.*

### Album
```json
{
  "id": "alb_1",
  "title": "Analog Dreams",
  "artist_name": "Velvet Signal",
  "release_year": 2024,
  "genre": "Electronic",
  "cover_url": "/covers/alb_1.jpg",
  "audio_quality": "24-bit / 96kHz FLAC"
}
```

### Artist
```json
{
  "id": "art_1",
  "name": "Velvet Signal",
  "image_url": "/covers/art_1.jpg",
  "bio": "Analog synthwave duo.",
  "verified": 1
}
```

### Playlist
```json
{
  "id": "pl_1",
  "title": "Late Night Hi-Res",
  "description": "24-bit downtempo picks",
  "cover_url": "/covers/pl_1.jpg",
  "track_count": 18
}
```

---

## 6. Stream Resolution & Multi-Source Matching

When playing a track, PurePCM:
1. Queries the **originating plugin** (if enabled and it declares `stream`).
2. Queries any **other enabled `stream` plugin** whose `idPrefixes` match `isrc:` (if the track has an `isrc`), `mbid:` (if it has an `mbid`), or the track's `id`.
3. Merges all returned `streams` and picks the highest quality matching the user's connected DAC / output device (`sampleRateHz` and `bitDepth`).
4. On stream failure or expired signed token, automatically re-calls `/stream/track/{id}.json` once to get a fresh URL and resumes from the exact playback position.

**Audio URL requirements:**
- Support **HTTP byte-range requests (`Range: bytes=start-end` → `206 Partial Content`, `Accept-Ranges: bytes`, `Content-Range`, `Content-Length`)** so seeking and hi-res FLAC playback work properly.
- Set an accurate `Content-Type` (`audio/flac`, `audio/wav`, `audio/mp4`, etc.).
- **Namespace safety:** Inside PurePCM, favorites and offline cache keys are hashed per plugin and track ID, so two plugins using `"id": "1"` never collide.

---

## 7. Authentication (`configSchema`)

If your plugin needs an API key, token, or self-hosted credential, declare `configSchema`:

```json
"behaviorHints": {
  "requiresAuth": true
},
"configSchema": [
  {
    "key": "accessToken",
    "label": "Plugin Access Token",
    "type": "secret",
    "required": true,
    "injectAs": { "header": "X-Plugin-Token" }
  }
]
```

- `type`: `"text"`, `"secret"`, or `"password"` (`secret`/`password` are obscured in the UI).
- `injectAs`: either `{ "header": "Header-Name" }` or `{ "query": "paramName" }`.
- **Exact app behavior:**
  - If **any** field has `"required": true`, the app opens the configuration dialog during install and requires it before saving.
  - If **no** field is required (`"required": false`), the plugin installs immediately with no prompt. Users can still add an optional token later via **Configure** on the plugin card.
- All values are stored in secure device storage and sent **only** to that plugin's own origin. PurePCM's core account credentials are **never** sent to any plugin.

---

## 8. Security, Limits & Rules

- **HTTPS required** by default for manifests, endpoints, and stream URLs. Plain `http://` is only allowed if the user explicitly enables **"Allow local LAN HTTP plugins"** in the Plugins Manager, and only for private hosts (`localhost`, `127.0.0.1`, `10.x.x.x`, `192.168.x.x`, `172.16-31.x.x`).
- **Same-origin enforcement:** Relative endpoint paths must resolve to the same origin as the manifest URL.
- **No unsafe URL schemes:** `javascript:`, `file://`, and `content://` URLs are rejected.
- **Timeouts:** `8s` for `manifest.json` and `/stream/*`, `5s` for `/catalog/*`, `/search.json`, `/meta/*`, `4s` for `/scrobble.json`.
- **Response size limits:** `1 MB` max for `manifest.json`, `5 MB` max for data endpoints.
- **Partial failure isolation:** If your plugin is slow or returns `5xx`, other installed plugins continue working normally.

---

## 9. Static-Hosted Plugins (No Server)

If you have a small curated catalog with permanent direct `https://` audio links, you can host static JSON files on GitHub Pages, Cloudflare Pages, or an object storage bucket with no backend needed. Omit `"search"` from `resources`:

```text
https://example.com/my-addon/
├── manifest.json
├── catalog/
│   └── featured.json
├── meta/
│   ├── album/alb_1.json
│   └── track/trk_1.json
└── stream/
    └── track/trk_1.json
```

---

## 10. Minimal Working Example (Cloudflare Worker)

```js
export default {
  async fetch(request) {
    const url = new URL(request.url)
    const cors = {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Headers': 'Content-Type, Range, X-Plugin-Token',
      'Content-Type': 'application/json',
    }
    if (request.method === 'OPTIONS') return new Response(null, { status: 204, headers: cors })

    const track = {
      id: 'trk_demo1',
      title: 'Demo Lossless Track',
      artist_id: 'art_demo1',
      artist_name: 'Demo Artist',
      duration_seconds: 180,
      format: 'FLAC',
      sample_rate_hz: 44100,
      bit_depth: 16,
      file_size_bytes: 20000000,
    }

    if (url.pathname === '/manifest.json') {
      return Response.json({
        protocolVersion: 1,
        id: 'com.example.demo',
        name: 'Demo Hi-Res Addon',
        version: '1.0.0',
        resources: ['catalog', 'search', 'meta', 'stream'],
        catalogs: [{ id: 'featured', title: 'Featured', itemType: 'tracks', layout: 'list', pageSize: 10 }],
        idPrefixes: ['trk_'],
      }, { headers: cors })
    }

    if (url.pathname === '/catalog/featured.json') {
      return Response.json({ items: [track], nextCursor: null }, { headers: cors })
    }

    if (url.pathname === '/search.json') {
      const q = (url.searchParams.get('q') || '').toLowerCase()
      return Response.json({
        tracks: track.title.toLowerCase().includes(q) ? [track] : [],
        albums: [], artists: [], playlists: [],
      }, { headers: cors })
    }

    if (url.pathname === '/meta/track/trk_demo1.json') {
      return Response.json({ track }, { headers: cors })
    }

    if (url.pathname === '/stream/track/trk_demo1.json') {
      return Response.json({
        streams: [{
          id: 'cd_flac',
          url: 'https://cdn.example.com/demo.flac',
          format: 'FLAC',
          sampleRateHz: 44100,
          bitDepth: 16,
          fileSizeBytes: 20000000,
          qualityLabel: '16-bit / 44.1kHz FLAC',
          seekable: true,
        }],
      }, { headers: cors })
    }

    return Response.json({ error: 'Not found' }, { status: 404, headers: cors })
  },
}
```

---

## 11. Testing Your Plugin Checklist

1. `GET /manifest.json` returns `200`, valid JSON, `protocolVersion: 1`, valid `id`, and non-empty `name`.
2. Installing the manifest URL in **PurePCM → Plugins → Add Plugin** succeeds (and prompts for auth only if a `configSchema` field has `required: true`).
3. Home displays each non-empty shelf declared in `manifest.catalogs`.
4. Search returns matching `tracks`, `albums`, `artists`, and `playlists`.
5. Opening an album/artist/playlist loads `/meta/{type}/{id}.json`.
6. Playing a track returns a playable URL from `/stream/track/{id}.json`, and seeking works (`Range` → `206 Partial Content`).
7. Tapping **Check** on the plugin card in PurePCM shows healthy status and latency.
