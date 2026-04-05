# Zune 30 Play Tracking — Claude Code Task

## Context

I have a **Zune 30** (codename "keel", firmware v3.3). My goal is **accurate scrobbling** — I need to know which tracks were played, when, and for how long, so I can submit them to Last.fm or ListenBrainz.

### What MTP already gives me

The Zune exposes these per-track WPD properties over MTP/USB:
- **Play count** (cumulative)
- **Skip count** (cumulative)  
- **Use count** (cumulative — this is the WPD property name for play count)
- **Last accessed timestamp** (last play or skip interaction)

### What I need beyond that

MTP gives me counters, not events. If I sync once a week and a song went from 5 plays to 8 plays, I know it was played 3 times but not *when* each play happened. For scrobbling I need individual play events with timestamps.

### The approach

Build a **Windows service/daemon** (or tray app) in **Rust** that:

1. **Detects Zune connection** via Windows Portable Devices (WPD) API
2. **Snapshots all track metadata + play stats** on connect (and periodically while connected)
3. **Diffs against previous snapshot** to detect new plays/skips
4. **Records scrobble events** — when play count increments for a track, log: artist, album, title, timestamp (use the "last accessed" field from the device, or interpolation if multiple plays happened between polls)
5. **Persists state** to a local SQLite database so diffs survive app restarts
6. **Exports scrobble events** in a standard format (ideally submits to Last.fm/ListenBrainz API, or at minimum writes a .scrobble JSON log)

### Technical details for WPD on Windows

- Use the `windows` crate (`windows-rs`) for COM interop with WPD
- Key WPD interfaces: `IPortableDeviceManager`, `IPortableDevice`, `IPortableDeviceContent`, `IPortableDeviceProperties`
- The Zune shows up as a WPD device when connected via USB
- WPD property keys for music:
  - `WPD_MEDIA_USE_COUNT` — play count
  - `WPD_MEDIA_SKIP_COUNT` — skip count  
  - `WPD_MEDIA_LAST_ACCESSED_TIME` — last interaction timestamp
  - `WPD_MEDIA_ARTIST`, `WPD_MEDIA_ALBUM_ARTIST`, `WPD_MEDIA_TITLE`, `WPD_MEDIA_ALBUM`, `WPD_MEDIA_DURATION`
- Enumerate content by walking the object hierarchy: device root → storage → folders → tracks
- Each track has a persistent object ID that can be used as a stable key

### Project structure

Create a new Rust project in this repo at `tools/zune-scrobble/` with:
```
tools/zune-scrobble/
  Cargo.toml
  src/
    main.rs          — CLI entry, connect/poll loop
    wpd.rs           — WPD COM wrapper (device discovery, property reads)
    snapshot.rs       — Track snapshot and diff logic
    db.rs            — SQLite persistence (track state, scrobble events)
    scrobble.rs      — Scrobble event types and export/submission
```

### Dependencies to use
- `windows` crate with features for `Win32_Devices_PortableDevices`, `Win32_System_Com`, etc.
- `rusqlite` for local state
- `serde`/`serde_json` for serialization
- `chrono` for timestamps
- `reqwest` (optional, for Last.fm/ListenBrainz API submission later)

### Polling strategy

- On device connect: do a full snapshot immediately
- While connected: poll every 30-60 seconds for changes
- On device disconnect: do a final snapshot, then go back to waiting for connection
- Between snapshots: diff play counts and skip counts per track
  - If play_count increased by 1 and we have `last_accessed`, use that as the scrobble timestamp
  - If play_count increased by N > 1, we only have one `last_accessed` — log the most recent one with accurate time, and estimate the others (spread them backwards using track duration)

### Scrobble rules (Last.fm standard)
- A track should be scrobbled if: played for >50% of duration OR >4 minutes, whichever comes first
- We can't know exact play duration from MTP, but if play_count incremented (vs skip_count), assume it was a valid play
- If skip_count incremented instead, don't scrobble

### What to build first (priority order)
1. WPD device discovery — detect when a Zune is connected
2. Content enumeration — walk the object tree and read track metadata + play stats
3. Snapshot + diff — detect play count changes between polls
4. SQLite persistence — store snapshots and scrobble events
5. Scrobble log output — write detected plays to a JSON log file
6. (Later) Last.fm/ListenBrainz API submission

### Important notes
- This runs on the **Windows host PC**, not on the Zune device
- No on-device exploit is needed — this is pure MTP/WPD
- The Zune 30 has no WiFi, USB is the only connection
- The Zune desktop software does NOT need to be running (WPD works independently)
- Test with the Zune connected via USB dock or cable
- Target Windows 10/11 x86_64

Start by scaffolding the project and implementing WPD device discovery + content enumeration. Get a full track listing with play counts printing to stdout before moving to the diff/persistence layer.
