# MP3 Quran for Home Assistant

![MP3 Quran](icon.png)

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/release/modestpharaoh/hass-mp3quran.svg)](https://github.com/modestpharaoh/hass-mp3quran/releases)
[![License](https://img.shields.io/github/license/modestpharaoh/hass-mp3quran.svg)](LICENSE)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow.svg?logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/modestpharaoh)

Browse and play Quran recitations from [mp3quran.net](https://mp3quran.net) in Home Assistant — similar to the built-in Radio Browser integration.

Play any of the 114 surahs by many reciters on any media player (VLC, Cast, browser, Music Assistant, etc.).

## Features

- **Media source** — appears in **Media** as **MP3 Quran**
- **Live catalog** — reciters and moshafs loaded from the mp3quran.net API on setup/reload
- **Display language** — show and sort reciter / moshaf / surah names in English or Arabic
- **IDs in Media Browser** — reciter and moshaf titles include their mp3quran.net IDs for easy service calls
- **Surah details** — number, localized name, Makki/Madani, ayah count
- **Incomplete moshafs** — only available surahs are listed
- **Continuous playback** — optional auto-advance via `mp3quran.play` (defaults **off**)
- **Surah repeat** — play each surah N times before advancing
- **Session visibility** — `sensor.mp3quran_active_sessions` plus per-player stop buttons
- **HACS ready** — install as a custom repository

## Install (HACS)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=modestpharaoh&repository=hass-mp3quran&category=integration)

1. Click the button above, or open **HACS → Integrations**, search for **MP3 Quran**, and install it (if not yet in the default store, add `https://github.com/modestpharaoh/hass-mp3quran` via **⋮ → Custom repositories** as category **Integration**).
2. Restart Home Assistant.
3. Click the button below to add the integration, or go to **Settings → Devices & services → Add integration → MP3 Quran**.

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=mp3quran)

## Usage

### Media Browser

1. Open **Media**
2. Choose **MP3 Quran**
3. Pick a reciter (then a moshaf if the reciter has more than one)
4. Pick a surah and send it to any media player

Examples:

- Reciter: `Maher Al Meaqli [102]`
- Moshaf: `Murattal [102]`
- Surah (English): `001 · Al-Fatihah · Makki · 7 ayahs`
- Surah (Arabic): `001 · الفاتحة · مكية · 7 آية`

### Options

Configure under the integration’s **Configure** menu:

| Option | Description | Default |
|--------|-------------|---------|
| Display language | `english` or `arabic` (names + sort order) | english |
| Default surah repeat | Times to play each surah when using `mp3quran.play` (1–20) | 1 |
| Favorite reciters | Pinned to the top of the media source with a star | none |

Auto-advance is **not** an integration option. Enable it per call on `mp3quran.play` (defaults to off).

### Continuous play service

Media Browser alone plays one URL. For continuous listening, use:

```yaml
action: mp3quran.play
target:
  entity_id: media_player.living_room
data:
  reciter_id: 102
  moshaf_id: 102
  surah: 1
  auto_advance: true
  loop: false
  surah_repeat: 1
```

You can also target a **device** that includes a `media_player` entity; the integration resolves it to media players.

Stop a session **and** the current audio:

```yaml
action: mp3quran.stop
target:
  entity_id: media_player.living_room
```

Or press the matching **Stop MP3 Quran (...)** button entity created when a session starts on that player.

Skip within the active session:

```yaml
action: mp3quran.next_surah
target:
  entity_id: media_player.living_room
```

`mp3quran.previous_surah` plays the previous surah in that moshaf. Both keep the session’s repeat count and auto-advance setting. Previous stops at the first available surah. Next stops at the last one unless loop is on.

Change loop, auto-advance, or the repeat count on a session that is already playing:

```yaml
action: mp3quran.update_session
target:
  entity_id: media_player.living_room
data:
  auto_advance: true
  loop: true
  surah_repeat: 3
```

The current audio keeps playing. The new repeat count applies to the surah that is already playing and to the surahs after it.

### Session status

- `sensor.mp3quran_active_sessions` — count of active continuous sessions; attributes list each player’s reciter/moshaf/surah.
- Per-player stop buttons remain available after a session ends for that Home Assistant run.

### Dashboard card

![MP3 Quran card](docs/mp3quran-card.png)

The integration registers a Lovelace card and adds it under **Settings → Dashboards → Resources**. You do not create that resource yourself. After a restart, add **MP3 Quran** from the card picker, or paste:

```yaml
type: custom:mp3quran-card
entity: media_player.living_room
reciter_id: 102
moshaf_id: 102
surah: 1
surah_repeat: 1
auto_advance: false
loop: false
```

Every field except `type` is an optional starting value. The card language follows the integration display language, Arabic or English, rather than the Home Assistant language. It shows the MP3 Quran icon, the current surah, and the reciter and moshaf. While the player is playing or paused and reports track progress, the card shows the elapsed time, the duration, and a progress bar. Dragging the bar seeks when that player supports seek. Players that do not report progress, such as many ESPHome speakers, keep the bar hidden. Playback settings (auto-advance and loop) sit above the media player. Below that are the player, volume, reciter, moshaf (only when that reciter has more than one), surah, and repeat count. While a session is running, those three selectors show the session’s reciter, moshaf, and surah, and the settings show the session’s loop, auto-advance, and repeat count. Changing those settings calls `mp3quran.update_session` and does not restart the audio. When the session ends, the selectors return to the values saved on the card. **Play** calls `mp3quran.play`. **Stop** calls `mp3quran.stop`. In the track panel, **Pause** and **Resume** call the media player when it supports them, and the previous and next buttons call `mp3quran.previous_surah` and `mp3quran.next_surah` for the active session. Names follow the integration display language, and favorite reciters stay at the top.

### Metadata

When playing via `mp3quran.play`, the integration sends Cast-style `extra.metadata` (title/artist) and uses `media_content_type: audio/mpeg` (same as Media Browser).

| Player | Metadata display | Notes |
|--------|------------------|-------|
| Chromecast / Cast | Usually works | Title/artist via Cast metadata |
| VLC | **Not supported** | VLC HA integration ignores `extra` and shows the MP3 filename |
| ESPHome speaker | **Not supported** | No metadata path for URL streams |

### Mid-track stop vs auto-advance

- Players that report `media_position` / `media_duration` (e.g. VLC): mid-track stop clears the session and does **not** advance.
- Stopping via Home Assistant (`media_player.media_stop` / turn off / pause) marks the session interrupted even when progress is unavailable.
- Players with **no** progress reporting (many ESPHome speakers): if you stop outside HA (device button / other path) with no stop service call, the integration cannot reliably tell mid-stop from end-of-track, so auto-advance may still continue. Use `mp3quran.stop` or the stop button for a guaranteed stop.

## Example automation

Play Al-Mulk every night after Isha on a Chromecast:

```yaml
alias: Nightly Al-Mulk
triggers:
  - trigger: time
    at: "21:30:00"
actions:
  - action: mp3quran.play
    target:
      entity_id: media_player.bedroom_cast
    data:
      reciter_id: 102
      surah: 67
      auto_advance: false
      surah_repeat: 1
```

## Changelog

### 2.0.0

- The dashboard card uses the newer playback layout: auto-advance and loop are toggle chips, Stop comes before Play, and the media player, volume, reciter, moshaf, surah, and repeat count follow. The surah field is labeled Surah / السورة.
- The card follows the integration display language, including right-to-left layout in Arabic, instead of the Home Assistant language.
- Reciter, moshaf, and surah selectors follow the active session, and return to the values saved on the card when that session ends.
- Changing loop, auto-advance, or the repeat count updates the current session through `mp3quran.update_session` without restarting playback. The new repeat count applies to the surah already playing.
- The integration is listed for the HACS catalog as a music and radio service.

### 1.4.6

- The dashboard card can pause and resume players that support it. Those controls sit in the track panel with previous and next surah. Resume keeps auto-advance available when the surah ends.
- `mp3quran.next_surah` and `mp3quran.previous_surah` move the active session to the neighboring surah in that moshaf.
- `mp3quran.play` and the dashboard card can loop back to the first surah after the last one. Loop is off unless you turn it on.

### 1.4.5

- The dashboard card shows the current track position, duration, and a progress bar while the selected media player is playing or paused. Dragging that bar seeks when the player supports it.

### 1.4.4

- The dashboard card is added to **Settings → Dashboards → Resources** when Home Assistant finishes starting, as `/mp3quran/mp3quran-card.js`.

### 1.4.1

Changes since [1.1.0](https://github.com/modestpharaoh/hass-mp3quran/releases/tag/v1.1.0).

- **Dashboard card** — pick a media player, reciter, moshaf, starting surah, repeat count, and auto-advance. The card shows the MP3 Quran icon, the current surah, and the reciter and moshaf, and it can raise or lower that player’s volume.
- **Favorite reciters** — pin reciters in the integration options. They sort to the top of the media source and are marked with a star.
- **Auto-advance** — defaults to off, and is chosen on each `mp3quran.play` call.
- **Targets** — `mp3quran.play` and `mp3quran.stop` accept a media player entity, or a device or area that includes one.
- **Stop** — `mp3quran.stop` clears the session and stops the audio. Stopping mid-surah does not advance.
- **Sessions** — `sensor.mp3quran_active_sessions` counts continuous sessions. A stop button is added for each player that has had a session. The sensor icon is a book.
- **Players** — Chromecast shows the surah, reciter, and moshaf, and it advances when the surah ends. VLC’s playlist is cleared before each surah.

The same notes are in [CHANGELOG.md](CHANGELOG.md).

## Development

```bash
python -m pip install pytest pytest-asyncio aiohttp voluptuous
pytest tests/ -q
```

## Attribution

Audio streams and catalog data are provided by [mp3quran.net](https://mp3quran.net). This project is not affiliated with mp3quran.net.

## Support My Work

If you find this integration helpful, please consider giving the repository a ⭐ star on GitHub and supporting its development:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow.svg?logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/modestpharaoh)

## License

MIT
