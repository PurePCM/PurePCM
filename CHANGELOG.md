# Changelog

All notable releases of PurePCM will be documented in this file.

## [1.2.0] - 2026-12-30

### Added
- Native in-process ALAC (`.m4a`) decoder (Apple Apache-2.0 ALAC) for bit-exact 16/24-bit playback and sample-exact seeking on all Android devices without vendor MediaCodec support.
- Personal playlists: create, delete, add any track from Library, Now Playing, or any track menu, and remove tracks from your playlists.

### Fixed
- Fixed next-track playback deadlock when switching tracks while paused or on USB Exclusive DAC (ring-buffer flush now applies immediately while paused).
- Fixed USB Exclusive DAC release on pause so Android's `snd-usb-audio` kernel driver re-attaches cleanly (`USBDEVFS_CONNECT`) and other apps can play audio without unplugging the DAC.
- Sanitized native audio codec errors so raw technical messages are replaced with user-friendly descriptions.

## [1.1.0] - 2026-12-21

### Added
- Dedicated Profile screen with display name editing, password updates, audio gear management, Now Playing visibility toggle, featured badges, and Log out with confirmation.
- Community upgrades: markdown formatting & spoiler tags, bookmarks (saved messages), Album Club, channel notification preferences & muting, thread following & forum tags, collaborative Listening Party queue with skip votes and host transfer, edit history viewer, image attachments gated by `SEND_IMAGES` permission, and appeal submission.
- Cross-addon track and album resolution for Listening Parties and shared music cards (4-tier fallback matching across installed addons by ID, metadata, and normalized search).

### Improved
- Redesigned app dialogs with a crisp, flat Obsidian Charcoal `AppDialog` replacing generic Material dialogs across Community, Profile, and announcements.
- User-friendly error messages across API, authentication, catalog, and community screens (hiding raw hostnames and technical exception details).
- Faster community performance with D1 query/index optimizations, batched API hydration, and debounced read-state syncing.

## [1.0.0] - 2026-12-20

### Added
- Initial public APK release of PurePCM for Android.
- Hi-res lossless audio playback with HTTP byte-range seeking.
- HTTP Addon Protocol v1 plugin host (`catalog`, `search`, `meta`, `stream`).
- Secure per-plugin authentication (`configSchema`).
- Optional local LAN HTTP plugin toggle for self-hosted testing.
