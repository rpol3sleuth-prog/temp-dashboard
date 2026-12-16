# Changelog

## Unreleased
- Graph and Today stats now reload from the database after a reboot (`supabase_device_summary.sql`): the graph is filled with the last 50 hours in 15-minute buckets and Today starts from the totals since local midnight. Graph points are clock aligned to match the database buckets, Today stats are built from 1-minute averages like the database, and the graph needs the clock (shows "Waiting for clock..." until NTP syncs).
- Dashboard: outdoor temperature from the nearest National Weather Service station (fallback: Open-Meteo model), drawn as a dashed line on a right-hand axis, with an Outdoor toggle and a location setting.
- Wireless firmware updates over WiFi (ArduinoOTA): password required (`OTA_PASSWORD` in `secrets.h`), progress bar on the OLED, uploads paused while updating, `ENABLE_OTA` switch.
- Device Heat list: tick the sources that are on, then Done sends one update (`device_set_heating`); All off records that nothing is on. Nothing is sent while ticking.
- Heating is logged as one state: `set_heating` / `device_set_heating` start and end sources together, and "All off" is recorded as a "None" event. Dashboard gets a Heating now panel and an Edit button on every event (`edit_event`). `supabase_heating_state.sql`.
- Forecast now starts from the latest reading instead of the fitted line. Backtest on 5 days of real readings: average 30-minute error about 0.17 C versus 0.22 C before (staying put scored 0.16 C).
- Trend: no minimum rate any more (`TREND_MIN_C_PER_H` 0), so any statistically real trend shows, with a rate like +0.08/h.
- Trend: Mann-Kendall trend test (with the Hamed-Rao autocorrelation correction) plus the Theil-Sen robust slope on 5-minute means over the last 3 hours, replacing the 1-hour least-squares fit. The arrow shows "steady" unless the trend is statistically real, the forecast only extends real trends, and a `Trend:` line is logged each minute. Needs about 30 minutes of data after boot (was 10).
- Multiple heat sources can be on at once: the device's Heat list is a checklist (each press switches a source on or off), and the dashboard shows each source in its own lane. New `device_end_event`; `device_get_summary` also returns what is currently on so the Tag page matches the database after a reboot (`supabase_multi_heat.sql`). The Heating preset "Off" is gone: all sources off means no heating.
- Fix: the Tag and Settings pages trapped the dial, making Info unreachable. Turning now always changes page; press opens a list on those pages (Back closes it) and holding returns Home.
- Firmware v0.4.0: Tag page on the device (location, heating, mark) with preset labels, a pending-tag queue with retries, a message when a tag is sent, and `device_add_event` (`supabase_device_events.sql`), which uses the device key and can only add events. The Tag page sits between Today and Info.
- Event tags: `events` table and `add_event` / `get_events` / `end_event` / `delete_event` functions (`supabase_events.sql`). Dashboard can add Location, Heating and Note events (including past times), shades them on the chart, and lists them with End / Delete.

## v0.3.0
- Firmware v0.3.0 interface overhaul: Home screen (large temperature, trend arrow with rate, 30-minute forecast, last-hour sparkline, WiFi / upload / clock status bar), page dots, on-screen hints and a Settings page (unit, brightness, screen timeout) saved across reboots.
- Interrupt-driven encoder with a transition table, so dial steps are no longer skipped or doubled; faster screen refresh (400 kHz I2C); button debounce; first input on a sleeping screen only wakes it.
- Forecast: straight-line fit of the last hour, extended 30 minutes with the trend damped over time. Needs about 10 minutes of data after boot.
- Optional battery gauge (`ENABLE_BATTERY`) for a battery wired to an ADC pin through a divider; a USB power bank cannot report its charge.
- `ENABLE_WEB` switch for the local web page, and `FW_VERSION` shown on the Info screen.
- Dashboard page (`docs/index.html`) and read-only `get_readings` function (`supabase_dashboard.sql`) guarded by a separate viewer key.

## v0.2.0

### Added
- Supabase (Postgres) cloud logging: one averaged reading per minute, uploaded in batches of up to 50.
- RAM queue (about 24 h) so readings survive WiFi or server outages; retries are safe because duplicates are ignored.
- Upload runs on its own FreeRTOS task, so the encoder and display no longer freeze during uploads.
- Info screen shows how many readings are waiting to upload.
- Credentials moved to `secrets.h` (git-ignored) with `secrets.example.h` as a template.
- Uploads go through a database function (`insert_readings`) that checks a private `DEVICE_KEY`, drops implausible rows and skips duplicates. The device has no direct table access (replaces the table insert policy, which could not be combined with duplicate skipping). One rejected reading can no longer block the rest of the queue. Adds `DEVICE_KEY` to `secrets.h`.
- Optional HTTPS certificate verification via `TLS_VERIFY 1` (built-in Mozilla root CA bundle). Off by default because the Arduino ESP32 Boards core 2.0.18 (Nano ESP32) lacks `useBuiltinCACertBundle()`; uploads are encrypted but the server is not verified, as in v0.1.0.

### Fixed
- Graph showed "No data in range" until uptime exceeded the selected range (unsigned cutoff wrapped around).
- WiFi: setup no longer hangs forever if the network is down; the loop reconnects every 30 s.
- "Today" min/max/avg now reset at local midnight (uses NTP time).
- LM35 reading uses calibrated millivolts averaged over 16 samples.
- Removed duplicate `u8g2.begin()`.

### Changed
- Timezone is now a POSIX string (`TZ_INFO`), set to Pacific time. Database timestamps are always UTC.
- Reset-reason boot screen is behind `SHOW_RESET_REASON`.
- Google Sheets logging kept, behind `ENABLE_SHEETS`.

## v0.1.0 (baseline)
- Original sketch: LM35, SH1106 OLED, encoder UI, 15-min graph, Google Sheets logging.
