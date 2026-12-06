# SmartThings Find Integration for Home Assistant

Adds Samsung **SmartThings Find** to Home Assistant: SmartTags, and also the phones, tablets,
watches, earbuds and PCs registered in *Find My Mobile*.

> **Open call to experienced developers:** If you know Home Assistant internals, async Python,
> OAuth/PKCE, or custom Lovelace/MapLibre frontend development, **code reviews, architecture
> audits, advice, and suggestions are warmly welcomed in
> [GitHub Issues](https://github.com/excprocess/HA-SmartThings-Find/issues) and Pull Requests!**
>
> **Transparency note:** Starting from version 8.0.0, this fork was written with AI assistance
> (Claude Sonnet 5, Anthropic) directed and tested by the maintainer (`excprocess`) against a real
> Samsung account and real devices. Please review the code before trusting it with your account,
> and see [Contributing](#contributing) if you would like to help audit or improve it going forward.

This project is a fork in a long chain: [Vedeneb/HA-SmartThings-Find](https://github.com/Vedeneb/HA-SmartThings-Find)
(the original, archived by its author) → [herisanuadrian/HA-SmartThings-Find](https://github.com/herisanuadrian/HA-SmartThings-Find)
→ [Rain92/HA-SmartThings-Find](https://github.com/Rain92/HA-SmartThings-Find), which merged the OAuth 2.0/PKCE
login rework from [PixelShober/HA-SmartThings-Find](https://github.com/PixelShober/HA-SmartThings-Find).
See [Credits](#credits) for everything this fork builds on.

## What makes this fork different

Compared to earlier SmartThings Find integrations that only locate SmartTags (or require manual website cookie renewal), this fork combines full **Find My Mobile** support, bundled UI cards, per-device polling control, and richer diagnostics in one integration:

- **Full SmartTag + Find My Mobile support:** Locates SmartTags via OAuth/PKCE and phones, tablets, watches, Galaxy Buds, and PCs via an automatic website session bridge backed by your Samsung master token — no manual cookie copying, with automatic master-token refresh fallback and Samsung-sourced device icons.
- **Bundled Lovelace cards & Location History:** Auto-registers `custom:smartthings-find-device-card` and `custom:smartthings-find-carousel-card` with native `<ha-map>`, visual editors, **Samsung One UI** and **Material Design 3 (Material You Utilities)** themes, Ring/Stop Ring toggle, Offline badge, locked-map option, SHA-256 cache-busting, and an interactive **Location History** popup (daily stays/moves timeline, route trails, clickable stops, and reverse geocoding).
- **Per-device Active Location & smart scheduling:** Per-device `Active Location` switch, single-device `Update Location` button, separate away and in-zone intervals, dedicated active polling interval for Buds/PCs/watches, persistent last-known positions across restarts, and an optional *"unknown after N failed active attempts"* policy for active devices.
- **Richer sensors & controls:** Differentiated **Left / Right Battery** for Galaxy Buds plus persistent last-known battery for passive devices, **Connection** sensor (`wifi` / `mobile` / `online` / `offline` / `unknown`) with pre-ring offline check, **Watch & Tablet Ring**, **Proximity / Direction** ENUM sensor (`arrived_home`, `arrived_work`, `towards_*`, `away_from_*`, `away`, `stationary`, `unknown`), **Last New Position Request** timestamp, **Exclude devices** picker, and sanitized diagnostics/logs.

See the [changelog](CHANGELOG.md) for the complete release history and fixes.

## Lovelace Cards

Both custom cards are automatically registered when the integration loads — no manual Lovelace resource configuration or HACS frontend install is required.

| Card | Type | Purpose |
|---|---|---|
| **Device Card** | `custom:smartthings-find-device-card` | Single-device map card with quick Refresh, Ring / Stop Ring button, status pills (`Offline`, battery, zone, proximity), and Location History popup |
| **Carousel Card** | `custom:smartthings-find-carousel-card` | Multi-device map card with a scrollable device selector bar, quick Refresh / More Info, status badges, and Location History popup |

![Single-device card preview](docs/images/device-card-preview.svg)

![Multi-device carousel card preview](docs/images/carousel-card-preview.svg)

Both cards include a visual UI editor and support:
- **Design (`design`):** `one_ui` (Samsung One UI style) or `md3` (Material Design 3 / Material You Utilities token integration).
- **Location History popup (`show_history`):** Opens a daily timeline modal with Recorder history grouped into stays and moves, route polylines, clickable stops on `<ha-map>`, and reverse-geocoded addresses.
- **Map & controls:** `default_zoom`, `interactive_map` (locked static map by default, or pan/zoom enabled), `height` / `map_height`, `show_badges`, `show_ring` (device card), and optional custom `entities` ordering (carousel card).

## Entities

**SmartTags**

| Entity | Notes |
|---|---|
| `device_tracker` | Location of the tag, with `last_seen_local`, `next_update_local`, and `next_update_mode` attributes |
| `sensor` Battery | Battery level |
| `sensor` `<name> Location` | `latitude, longitude`, with coordinates, accuracy, last-seen time, next scheduled update time/mode, and Maps URL attributes |
| `sensor` `<name> Maps Link` | Google Maps URL (Diagnostic) |
| `sensor` `<name> Direction` | Proximity and movement direction relative to configured Home/Work zones (`arrived_home`, `arrived_work`, `towards_home`, `towards_work`, `away_from_home`, `away_from_work`, `away`, `stationary`, `unknown`) |
| `switch` `<name> Ring` | Optimistic ring toggle, turns itself off after 120 s |
| `binary_sensor` `<name> Power Saving` | Read-only, with firmware, model, battery and connection state as attributes |

**Phones, tablets, watches, earbuds, PCs** (Find My Mobile devices)

| Entity | Notes |
|---|---|
| `device_tracker` | Location of the device, with `last_seen_local`, `next_update_local`, and `next_update_mode` attributes |
| `sensor` `<name> Location` / `Maps Link` | Same as for tags, plus `telephony_support`, `wifi_only`, `cdma`, `ring_supported`, `offline_find_supported` attributes as Samsung reports them, and `in_zone` / `polling_interval` (the schedule the device is on) |
| `sensor` `<name> Direction` | Proximity and movement direction for phones, tablets, and PCs (active while `Active Location` is on, otherwise `unknown`; omitted for Buds and watches) |
| `sensor` `<name> Connection` | Connection state for phones, tablets, and PCs (`wifi` / `mobile` / `online` / `offline` / `unknown`) |
| `sensor` `<name> Last New Position Request` | Timestamp of the last poll that returned a genuinely newer position (survives restarts) |
| `switch` `<name> Active Location` | Configuration entity. Toggling it requests a poll immediately; later polls ask the device for a fresh fix first |
| `button` `<name> Update Location` | Asks the device for a fresh fix right now, and updates only that device |
| `switch` `<name> Ring` | Phones, tablets, and watches (the website shows no ring for other types); refused with an offline error if Samsung reports the device offline |
| `sensor` `<name> Battery` | Battery level for phones, tablets, watches and PCs (`unknown` for phones/tablets/PCs when Active Location is off; watches keep the last known value) |
| `sensor` `<name> Left Battery` / `<name> Right Battery` | Separate Left and Right earbud battery levels for Galaxy Buds (`extra.left.battery` / `extra.right.battery`) |
| `sensor` `<name> Location Retrieval Error` | Diagnostic text sensor updated on each poll; reports `OK`, failed requests, missing newer positions, and accuracy over 100 m (except PCs) without discarding the returned fix. |

This integration does **not** let you react to button presses on a SmartTag. There are other ways to do that.

## ⚠️ Warning / Disclaimer

- **Undocumented API.** This is reverse engineered, and Samsung can change it at any time.
- **Not affiliated with Samsung or SmartThings.**
- Everything is limited to what the [SmartThings Find website](https://smartthingsfind.samsung.com/) offers.
  If something doesn't work there, it can't work here.

## What to expect from Find My Mobile devices

Read this before opening an issue, most of it comes from how Samsung's service behaves, not from the integration.

- **A device only has a fresh position if it reported one.** Without *Active Location*, the integration reads
  back the last position Samsung has, and a phone that isn't being asked won't necessarily send anything new
  in the background.
- **Active Location asks the device to report now**, which wakes it up: it costs battery and can light the
  screen of a phone. Enable it only on the devices where you need it, and leave the update interval
  reasonable. Each active request can take up to ~20 seconds, so with several devices switched on a poll cycle
  takes longer.
- **Earbuds and watches without their own connection can't always be asked.** In testing, earbuds and a
  non-LTE watch often answered *not supported* (`501`) or timed out. While *Active Location* is turned on,
  Buds, PCs, and watches use their dedicated active polling interval; turn the switch off to keep them on
  passive reads only. SmartTags reject active requests too, which is why the switch and button only exist
  for Find My Mobile devices. The **Location Retrieval Error** diagnostic sensor reports failed requests and
  unreadable responses. Position age remains visible as the `position_stale` attribute on the Location sensor;
  age alone does not turn the error sensor on.
- **Ring works for phones, tablets, and watches**, and only if the device is online and connected.
- **Positions reported by nearby devices.** A watch, PC or earbuds that nobody asks can still get a new
  position when another Galaxy device passes close to it. It shows up here when Samsung returns it in
  the clear. If Samsung returns it end-to-end encrypted it can't be read (the same limit as
  [samsung-re-find](https://github.com/charlesbel/samsung-re-find)): the device then stays available with
  its last known position, and the **Location Retrieval Error** entity explains that it could not be
  decoded. If an entry is skipped for
  any other reason, the log shows its shape (never its coordinates) once per device: look for
  `Skipped a ... entry from Samsung`, that line is what makes a bug report actionable.

## Notes on authentication

Login is an OAuth 2.0 flow with PKCE, the same one the official Samsung apps use, with a persistent session
that refreshes on its own. The same login also stores the account's master token, which is what opens the
website session used for phones, watches and the other Find My Mobile devices.

**Upgrading from another version of this integration:** entries created before version 8 don't have that master token.
SmartTags keep working, and the log will tell you the other devices need a new login. Go to
*Settings → Devices & services → SmartThings Find → Reconfigure* and log in again. You don't lose your entities.

## Notes on the location

A Home Assistant `device_tracker` can only ever have a zone as its state, so the tracker entity
shows `home`/`not_home`/a zone name rather than coordinates. The coordinates are available as
attributes on that entity, and additionally as a dedicated `sensor.<name>_location` entity whose
state is `latitude, longitude`.

Both carry a `google_maps_url` attribute. For a link you can actually click, the device page's
**Visit** button is kept pointing at the device's current coordinates, so it opens Google Maps at
the device's position. You will find it at the bottom of the **Device info** card, the top-left card
on the device's page (Settings → Devices & services → Devices → pick the device). It only appears
once a location has been received at least once.

Attributes themselves are not clickable, so for a link at the top level of a dashboard, add a
Markdown card. This one lists every device with a known position and needs no entity IDs - it picks up
new devices automatically and skips the ones that have not reported a location yet:

```yaml
type: markdown
title: SmartThings Find
content: |-
  {% for s in states.sensor
       | selectattr('attributes.google_maps_url', 'defined')
       | selectattr('attributes.google_maps_url', 'string')
       | sort(attribute='name') %}
  **[{{ s.name | replace(' Location', '') }}]({{ s.attributes.google_maps_url }})**
  {{ s.state }}{% if s.attributes.last_seen %} · seen {{ relative_time(s.attributes.last_seen) }} ago{% endif %}
  {% endfor %}
```

## Notes on power saving mode (SmartTags)

The tag's power saving mode is exposed read-only, as a `binary_sensor`. It is read from
`bleD2D.metadata.activeMode.mode` on the SmartThings device API (`0` = normal, `1` = power
saving). Writing it is not supported, and is unlikely to become supported: every per-tag endpoint of the
`chaser` API is 403 or 405 for our token. Toggle it in the SmartThings app; Home Assistant will show the new
state on the next poll.

## Renaming

Renaming a device in the SmartThings app propagates to the Home Assistant device and its entities
the next time the integration loads (restart Home Assistant, or reload it from the integration
page). A name you set yourself in Home Assistant always wins and is never overwritten.

## Diagnostics

The device page's **Download diagnostics** button returns the raw, untouched API payload for your
devices (`raw_device`), which is the only way to tell what a given account actually exposes - Samsung's
API is undocumented and differs between device generations and regions. Access tokens, account
identifiers and coordinates are redacted. This is the right thing to attach to a bug report.

## Notes on connection to SmartTags

Letting a SmartTag ring depends on a phone/tablet nearby which forwards your request via Bluetooth. If your
phone is not near your tag, you can't make it ring. The location should still update if any Galaxy device is nearby.

If ringing your tag does not work, first try to let it ring from the
[SmartThings Find website](https://smartthingsfind.samsung.com/). If it does not work from there, it can not work
from Home Assistant either. Ringing it from the SmartThings mobile app is not the same as the website, so always
use the website for your tests.

## Installation

### Using HACS

1. Add this repository as a custom repository in HACS (category *Integration*):
   `https://github.com/excprocess/HA-SmartThings-Find`, or use this button:

   [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=excprocess&repository=HA-SmartThings-Find&category=integration)

2. Search for "SmartThings Find" in HACS and install it
3. Restart Home Assistant
4. Continue with the [setup](#setup)

If you had this integration installed from another repository (for example `Rain92/HA-SmartThings-Find`),
remove that repository from HACS first (the integration files can stay where they are), then add this one and
update. Your config entry keeps working, see [authentication](#notes-on-authentication) for the re-login.

### Manual

1. Copy the `custom_components/smartthings_find` directory into your Home Assistant `config/custom_components/`
2. Restart Home Assistant
3. Continue with the [setup](#setup)

## Setup

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=smartthings_find)

1. Go to the Integrations page
2. Search for "SmartThings Find" (**do not confuse this with the built-in SmartThings integration!**)
3. Follow the on-screen wizard:
   - **Login**: open the link and log in to your Samsung account.
   - **Redirect**: after logging in, the browser tries to open a `ms-app://...` link. Cancel the external app prompt if it appears.
   - **Copy URL**: with the developer tools (F12), copy the full `ms-app://...` URL from Network or Console (not the visible error page URL).
   - **Paste**: paste the copied URL back into the Home Assistant dialog.
4. The integration checks the token and loads your devices.

### Options & update intervals

Configured in the integration's *Configure* dialog:

| Option | Default | Applies to |
|---|---|---|
| **Update interval** | 120 s | every device that is **not** inside a zone (and every device, if the next option is 0) |
| **Update interval inside a zone** | 0 | devices inside a Home Assistant zone (Home, a workplace, ...). `0` = no separate interval |
| **Active Location interval (Buds / PC / Watch)** | 1800 s | Buds, PCs, and watches while their *Active Location* switch is on (min 30 s) |
| **Unknown position after N failed attempts** | 0 | active phones/tablets/PCs with *Active Location* on (`0` = off, always keep last known position) |
| **Exclude devices** | — | devices to skip completely (no polling and no entities) |
| **Proximity Home / Work zones & unit** | `m` | Home Assistant zones and distance unit (`m` / `km`) used by `<name> Direction` |

Each device is on its own schedule, decided from where it was at its last poll, using the same test the
device tracker uses for its `home` / zone state. A device at home can be checked every 30 minutes while
one that has left is checked every 2: set *inside a zone* to 1800 and leave the general interval at 120.
It also works the other way round if you'd rather watch a device closely while it is somewhere in
particular. Devices that aren't due yet are not requested at all, so a longer in-zone interval also means
fewer requests to Samsung, and an Active Location device sitting at home is no longer woken at the short
interval. A failed poll is retried on the next tick, not after the long interval. The minimum for either
is 30 seconds, and the integration ticks at the shorter of the two. Raise the intervals if you use Active
Location on several devices.

## Debugging

```yaml
logger:
  default: info
  logs:
    custom_components.smartthings_find: debug
```

## Contributing

Issues, code reviews, architecture feedback, and pull requests are welcome. Logs at `debug` level and the diagnostics download make a bug report much easier to act on.

## License

MIT, see [LICENSE](LICENSE). The license and copyright notice of the original project are kept, as it requires.

## Credits

- **[excprocess](https://github.com/excprocess)** for directing and testing this fork, every change
  verified against a real account and real devices before being kept.
- **Claude Sonnet 5 (Anthropic)** wrote the code and this documentation for version 8.0.0 onward —
  see the note at the top of this README.
- **[konewka17/timeline_card](https://github.com/konewka17/timeline_card)** for the Location History daily timeline and stay/move grouping inspiration.
- **[tomskra](https://github.com/tomskra)** and **[Vedeneb](https://github.com/Vedeneb)** for the original integration.
- **[herisanuadrian](https://github.com/herisanuadrian)** for keeping the fork alive after the original was archived.
- **[Rain92](https://github.com/Rain92)** for the fork this one is based on.
- **[PixelShober](https://github.com/PixelShober)** for the OAuth 2.0/PKCE login rework.
- **[charlesbel/samsung-re-find](https://github.com/charlesbel/samsung-re-find)** (MIT) for documenting how the master token opens a website
  session and how the website's `LOCATION` / `RING` operations work. The Find My Mobile support in version 8 follows that protocol.
- **[KieronQuinn](https://github.com/KieronQuinn)** for the [uTag](https://github.com/KieronQuinn/uTag) project and documenting the authentication protocol.

This is a third-party integration, not affiliated with or endorsed by Samsung or SmartThings.
