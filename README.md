# Temp Logger

ESP32 + LM35 temperature logger with an OLED, rotary encoder UI, and cloud logging to Supabase (optionally Google Sheets too).

## Layout

```
temp-logger/
  temp_logger/
    temp_logger.ino        main sketch (folder name must match the .ino name)
    secrets.example.h      template; copy to secrets.h
    secrets.h              YOUR credentials (git-ignored)
  supabase_schema.sql      run once in Supabase
  CHANGELOG.md
  .gitignore
```

## 1. Set up the database (Supabase)

1. Create a free project at supabase.com. Leave **Enable Data API** on: the ESP32 uploads through it (`/rest/v1/`). If you see **Automatically expose new tables**, leave it unchecked; `supabase_schema.sql` grants the device exactly the access it needs.
2. SQL Editor > New query > paste `supabase_schema.sql` > Run.
3. Project Settings > API: copy the **Project URL** and the **publishable key** (starts `sb_publishable_`) or, on the legacy tab, the **anon** key. **Never use the secret or `service_role` key in the sketch.** It bypasses all row-level security and gives full access to your database. If you see `permission denied` with a hint naming `service_role`, that is the sign you used it.
4. The key sits in the firmware, so the schema only lets it INSERT. Rows can be read from the dashboard (Table Editor or SQL Editor).
5. The publishable/anon key is not secret, so the device has no direct access to the table. It uploads through a database function, `insert_readings`, which checks a private device key, drops implausible rows and skips duplicates. Generate a long random string, put it in `supabase_schema.sql` where it says `PASTE-YOUR-DEVICE-KEY` (before running it, and don't commit that edit), and use the same value as `DEVICE_KEY` in `secrets.h`. To rotate it, re-run the `create or replace function` statement with a new value and reflash.
6. If an upload fails with HTTP 401/403 or "row-level security" in the response, the usual cause is a `DEVICE_KEY` that doesn't match the policy.

## 2. Configure the sketch

```
cp temp_logger/secrets.example.h temp_logger/secrets.h
```

Fill in WiFi, Supabase URL and key, and (optionally) the Sheets URL. Set `ENABLE_SHEETS` to 0 in the sketch if you want to drop Sheets. Change `TZ_INFO` if you move timezones.

Check the Serial Monitor (115200) for lines like `DB upload: 1 readings, HTTP 201`.

### HTTPS certificate checking

By default (`TLS_VERIFY 0`) uploads are encrypted but the sketch does not verify the server's certificate, which is how the original sketch behaved. A network attacker could therefore impersonate the server, including capturing the `DEVICE_KEY` sent with each upload. That is a low risk on a home network, but it is the thing to fix next.

Setting `#define TLS_VERIFY 1` in `secrets.h` makes the sketch verify the server against the built-in Mozilla root CA bundle (about 70 KB of flash), which also survives a provider changing CAs. It needs a core that provides `useBuiltinCACertBundle()`. The Arduino ESP32 Boards core 2.0.18-arduino.5 (the one for the Arduino Nano ESP32) does not, and fails to compile with `has no member named 'useBuiltinCACertBundle'`. The alternative on this core is a pinned root certificate (`setCACert()`).

- **Uploads fail with a negative HTTP code and a connection/SSL message in the Serial Monitor (with `TLS_VERIFY 1`):** confirm the clock has synced (the first upload only happens after NTP time is valid) and that the Supabase URL is typed correctly.
- Failed uploads are not lost: readings wait in the queue (shown on the Info screen) and go out when uploads succeed.

## 3. Git and GitHub

Create an empty repo on GitHub first (no README, no .gitignore), then:

```
cd temp-logger
git init -b main
git add .
git status                      # confirm secrets.h is NOT listed
git commit -m "Add v0.2.0: Supabase logging and bug fixes"
git remote add origin https://github.com/<your-username>/temp-logger.git
git push -u origin main
git tag v0.2.0 && git push --tags
```

Optional: to keep your original sketch as a baseline in history, first commit it alone (with the WiFi password and Sheets URL replaced by placeholders), tag it `v0.1.0`, then copy the new files over it and commit.

### Habits that keep it tidy
- One change per commit, with a message that says why.
- Work on a branch (`git switch -c feature/xyz`), merge when it works on the device.
- Add a line to `CHANGELOG.md` with each change and bump the tag when you flash a new version.
- If a password or key is ever committed by accident, change it. Deleting the file in a later commit does not remove it from history.

## Dashboard (GitHub Pages)

`docs/index.html` is a self-contained page with a chart, 1h/6h/24h/7d ranges, min/avg/max and a C/F toggle. It reads through a read-only function guarded by a separate viewer key, so the repo contains no secrets.

1. Run `supabase_dashboard.sql` in the SQL Editor after replacing `PASTE-YOUR-VIEWER-KEY` with a new random string (don't commit that edit).
2. Keep `docs/index.html` in this repo for version history. GitHub Pages on a free account needs a public repo, so to keep this repo private, create a separate public repo that contains only `index.html` at its root (the page holds no secrets).
3. In that repo: **Settings > Pages**, source "Deploy from a branch", branch `main`, folder `/ (root)`. When the page changes, update both copies.
4. Open the page URL GitHub shows. On first load, enter your Supabase project URL, the publishable key and the viewer key. They are saved only in that browser.

## Controls

- **Turn** the dial: change page (Home, Graph, Today, Tag, Info, Settings). Turning always changes page, except while a list is open (see Press).
- **Press**: the action shown on the page. Home: switch C/F. Graph: cycle 1h / 6h / 24h / All. Tag and Settings: open the list, then turn to move the highlight and press to choose. Choosing **Back** closes the list so turning changes page again.
- **Hold** (about 0.7 s): back to Home.
- The first turn or press on a sleeping screen only wakes it.
- If the dial counts two steps per click, or turns the wrong way, change `ENC_COUNTS_PER_DETENT` or `ENC_REVERSE` at the top of the sketch.

The Home screen trend uses the last 3 hours reduced to 5-minute means. A Mann-Kendall test decides whether there is a real rising or falling trend (with the Hamed-Rao correction for neighbouring readings being alike), and the Theil-Sen estimator, the median of all pairwise slopes, gives its rate. Without a real trend the arrow shows "steady". The 30-minute forecast starts from the latest reading and adds the Theil-Sen trend, fading over time, only when the trend is real. Replaying five days of real readings, no method tested beat "it stays where it is now" at 30 minutes (about 0.16 C average error), so treat the forecast as the current temperature plus a hint of direction. Any statistically real trend is shown, however small (`TREND_MIN_C_PER_H` is 0; raise it to hide very small ones), with two decimals for small rates. In simulated noise like a real room's, the test flagged about 5% of trend-free runs, 37% of 0.1 °C/h trends and 98% of 0.2 °C/h trends over 3 hours, so a trend below about 0.1 °C/h is hidden by ordinary fluctuation whatever the method. It needs about 30 minutes of data after boot. Each minute the Serial Monitor prints a `Trend:` line with the test statistics (`varx` is how much the correction widened the test's variance), handy for tuning `TREND_Z_CRIT`, `TREND_MIN_C_PER_H`, `TREND_BLOCK_MIN` and `RECENT_N` at the top of the sketch. It is a rough short-term guide, not a weather model, and a straight line cannot predict a heating cycle.

## Event tags

The dashboard can tag what was happening: **Location** (which room the logger is in), **Heating** (which setup is running) and **Note** (a one-off marker). Locations and heating settings are shaded on the chart; notes appear as dashed lines. Adding a new Location or Heating event ends the previous one of that type, and the time can be set to a moment in the past.

1. Run `supabase_events.sql` after `supabase_dashboard.sql`, with the same viewer key in place of `PASTE-YOUR-VIEWER-KEY` (don't commit that edit).
2. Replace `index.html` in your dashboard repo with the new `docs/index.html`.
3. The viewer key now also lets someone add or delete events, though not touch the readings.

### Tagging from the device

The **Tag** page sends the same events as the dashboard, using the dial. **Loc** picks the room (one at a time). **Heat** is a checklist: press sources to tick or untick them, then choose **Done** to send one update (or **All off**). Nothing is sent until then. **Add mark** drops a one-off marker. The tag is stamped with the time you pressed, queued, and uploaded when WiFi and the clock are ready.

1. Run `supabase_device_events.sql` after `supabase_events.sql`, with your `DEVICE_KEY` in place of `PASTE-YOUR-DEVICE-KEY` (don't commit that edit).
2. Edit the `LOCATIONS` and `HEATING` lists near the top of the sketch to match your rooms and heating setups. Keep each label short (about 14 characters, so it fits on screen) and without quotes. Use the same spelling on the dashboard so the chart groups them.
3. Flash the sketch. The device only shows the last tag set on the device, so a tag added on the dashboard will not appear on its Tag page.

### Graph and Today history

After a reboot the device reloads its graph (last 50 hours, 15-minute averages) and the Today min/avg/max from the database, so they no longer restart from zero. Run `supabase_device_summary.sql` with your `DEVICE_KEY` (don't commit that edit). The Serial Monitor shows `History fetch: HTTP 200` when it works. Readings that were still waiting in the upload queue at the moment of a reboot are not in the database, so the most recent minute or so can be missing, and the 15-minute bucket in progress at boot is approximate.

### Several heat sources at once

Run `supabase_multi_heat.sql` (it replaces the earlier event functions, so run it after the other event files, with your `DEVICE_KEY` in place of `PASTE-YOUR-DEVICE-KEY`; don't commit that edit). Heat sources are then independent: starting one ends only an open event with the same label. After a reboot the device reads from the database which location and heat sources are on, so its Tag page matches what the dashboard shows.

### Heating as one state, and editing events

Run `supabase_heating_state.sql` (after `supabase_multi_heat.sql`; no keys to edit). On the dashboard, **Heating now** shows a button for each known source: tap the ones that are on, optionally set a time, and press **Apply**, or press **All off**. It starts and ends the right events at the same instant. "All off" is recorded as a heating event named "None" (shown as "No heating"), so off can be told apart from not logged. Each event in the list has an **Edit** button for its label, start, end and note. Replace `index.html` in your dashboard repo with the new `docs/index.html`. The device's Heat checklist uses the same one-step update.

## Wireless updates (OTA)

The sketch listens for firmware updates over WiFi, protected by `OTA_PASSWORD` in `secrets.h` (the build stops with a message if it is missing; set `ENABLE_OTA` to 0 to turn the feature off).

1. In the Arduino IDE choose **Tools > Partition Scheme** and pick one with OTA in its name (it needs room for two copies of the firmware). Flash this version once over USB.
2. After the device joins WiFi, **Tools > Port** should list a network port named `temp-logger`. Select it, press Upload, and enter the password. The OLED shows a progress bar, then the device restarts. Allow the IDE through the firewall if asked.
3. Never remove the OTA code from a build you flash wirelessly: a version without it can only be updated over USB again.

Notes: anyone on your WiFi who knows the password could flash the device, so use a long password and keep the logger on a guest or IoT network. Never forward port 3232 on your router. The update itself is not encrypted or signed; signed updates need a newer ESP32 core than the 2.0.x one the Nano ESP32 uses. USB always works as a fallback (double-tap reset for the bootloader).

### Outdoor temperature on the chart

In the dashboard's **Settings**, enter your location as `latitude, longitude` (long-press your house in a maps app to read it). The location is saved only in that browser. The page finds the nearest National Weather Service station that has reported a temperature in the last 90 minutes (checking the 10 closest), and draws its readings as a dashed blue line with its own scale on the right, plus an "Outside ..." line under the main temperature. The **Outdoor** button turns it on and off. If no station qualifies, it falls back to hourly weather-model values from Open-Meteo and says so. Limits: the NWS keeps only 7 days of observations, returns at most 500 per request, and station quality varies; the page reads these services directly from the browser.
