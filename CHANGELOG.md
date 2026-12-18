# Changelog

All notable changes to TRV Outpost. This file is started at v0.6.0;
prior releases are described in the git history (see `git tag`).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.63.1] — 2026-12-18

### Fixed

- **The large weather display no longer cuts off its forecast in a short
  panel.** The forecast area held a fixed minimum height, so when a weather
  alert banner appeared in a panel with no room to spare, the bottom of the
  forecast ran off the panel: a half-visible hourly row, and the daily
  lows and rain chances missing. The forecast now fits the height it is
  given. The hourly list shows only whole rows. The daily cards put the
  high and low on one line when space is short, then drop the section
  labels, and last the chance of rain, so each day's icon, high and low
  stay visible. Panels with room to spare look as they did. Medium and
  small are unchanged.

### Security

- **`go-openapi/swag` moves to 0.27.1** to clear an advisory in its YAML
  helper, published after v0.63.0. It is used only to serve the API docs.

## [0.63.0] — 2026-12-13

### Added

- **The weather display shows today's projected high and low.** The current
  temperature used to stand alone, and the only highs and lows on the
  widget started at tomorrow. Medium and large now show **High** and
  **Low** beside the current temperature. Small shows them on their own
  line under it, so the pair still fits a minimum-width tile when
  temperatures reach three digits. The small variant's icon and text are
  slightly smaller to make room. The numbers come from today's entry in the
  daily forecast, so they cover the whole day, not only the hours so far.
  They appear once that forecast has arrived. No configuration is needed
  and no panel needs resizing.

### Security

- **Dependency updates clear the advisories published since v0.62.0.** The
  server moves to Go 1.26.12 for fixes in the standard HTTP library, and
  takes patched releases of `golang.org/x/net` and `klauspost/compress`.
  The Clerk SDK moves from 2.6.0 to 2.11.1, which replaces a JWT library
  line that has no fixed release. Deployments that sign in through Clerk
  should run a sign-in check after upgrading; this was verified by build
  and tests only. Build-time tooling (`cross-spawn`, and `websocket-driver`
  in the docs site) is also patched. (#319)

## [0.62.0] — 2026-10-28

### Added

- **Border adornments can snap to ⅓ and ⅔ of a cell.** A free-drawn border
  could only sit on whole-cell boundaries, so a box couldn't enclose a
  region that doesn't line up with the 32 × 32 grid. Each edge now has four
  stops per cell: the boundary plus the ⅓ and ⅔ marks. An edge on a cell
  boundary still grows outward into the gutter, so neighbouring boxes don't
  overlap. An edge on a third has no gutter to grow into, so it centres on
  the mark. Even line widths (2 or 4) render the most evenly there. Dragging
  a third-aligned box moves it without snapping it back onto the grid.
  Existing dashboards are unchanged, and no migration is needed. Panel
  borders and panels themselves still snap to whole cells. (#309)

### Fixed

- **Line, area and bar charts drew time backwards on REST ts-store
  connections.** The newest reading appeared on the left. Time-series
  charts run earliest on the left to latest on the right, but only
  streaming charts were being put in that order, and ts-store's "newest"
  query returns its rows newest-first. These charts now sort a timestamp
  x-axis oldest-first, whatever order the data arrives in. Charts with a
  category x-axis keep the order the query returns, and value tiles still
  show the latest reading. Counter (delta) series also come out right now:
  on newest-first data their deltas had been negative and were dropped.
  (#317)
- **Border adornments with corrupt geometry are repaired when saved.** A
  stored non-numeric (NaN) edge could never be moved, resized or deleted,
  so the border was stuck permanently. The server now resets such a value to
  a safe position or minimum size before storing it.

### Security

- **Go toolchain 1.26.10 and `golang.org/x/net` v0.60.0.** These clear 13
  newly published advisories: 12 in the Go standard library (mostly HTTP/2
  and HTTP/1 handling, plus a certificate-distrust update) and the x/net
  copies of four HTTP/2 ones. The server image's build stage also moves from
  Go 1.26.5 to 1.26.10. The image ignores the `go.mod` toolchain setting, so
  the released binary had still been compiling with the older standard
  library. (#317)
- **User-manual site dependencies.** Clears the critical advisories in
  `udoc`'s build tooling (`proxy-addr`, `shell-quote` and `tinypool`, all
  pulled in by Docusaurus). `tinypool` has no fixed 1.x release, and
  Docusaurus still asks for 1.x, so it is pinned to 2.2.0 through an npm
  override. It is only used when Docusaurus's opt-in worker-thread build is
  turned on, and was checked against Docusaurus's own usage.

## [0.61.0] — 2026-10-03

### Added

- **ts-store components can use ts-store's own aggregation and scan options.**
  A component on a ts-store REST connection gets a "ts-store options" section
  in its query card, exposing five parameters ts-store already supported but
  the dashboard never passed through: an aggregation window, an aggregation
  function, per-field functions, a lookback window, and a scan limit. The
  dashboard adds no behaviour of its own — the values go to ts-store verbatim,
  and a blank field means ts-store's default. Only the options ts-store applies
  to the selected query type are shown.

  The one that matters most on a dashboard with a time-range picker is the
  function. The picker downsamples by averaging every numeric field, which is
  wrong for a 0/1 field such as occupancy (it reads 0.46 instead of 0 or 1).
  Setting the function to `max` keeps the picker's resolution but reports
  whether there was any activity in each bucket. (#202)

### Fixed

- **A `_schema` column and a row dated 1970 appeared in ts-store data.** On a
  dashboard with a time-range picker, the data view of a component reading a
  ts-store schema store showed a stray `_schema` column and one row stamped
  1970. ts-store leads a downsampled response with a header naming its
  fields, and the dashboard was treating that header as a data row.

### Documentation

- `THIRD_PARTY_LICENSES` now declares the container base images.

## [0.60.0] — 2026-09-01

### Added

- **Dual-axis charts can name each axis.** A line/area/bar chart with two
  y-axes can now carry a label on each side, shown at the top of the axis.
  Previously axis labels were suppressed entirely in dual-axis mode on the
  grounds that the legend and axis colours identified each side — but that
  only holds while the legend is on, and turning the legend off to reclaim
  space on a small panel is exactly when a two-scale chart most needs its
  axes named.

### Changed

- **Chart titles sit closer to the chart.** The title band was a fixed height
  with the text centred, which left as much empty space below the title as
  above it. The gap above is unchanged; the one below is trimmed, returning
  roughly 7px to the chart on every titled panel.

### Fixed

- **Charts wasted about 50px of width on the left.** The grid reserved room
  for the y-axis tick labels on top of the room ECharts already reserves for
  them, so every line, area, bar, banded-bar and scatter chart was indented
  from its panel edge for no reason. On a small panel that was a large share
  of the plot — a 230px-wide chart gets 42px of it back.

- **A panel and its component could not be deleted together.** Choosing "also
  delete the component" while removing a panel failed with "component is in
  use", because the panel removal had not been saved yet when the component
  delete was attempted. The component delete now runs after the dashboard
  save, and cancelling the edit keeps both.

- **Duplicating a panel could fail instead of numbering the copy.** The
  name-collision check only looked at the components on the current dashboard
  (or the current page of the components list), so an existing "(copy)"
  elsewhere in the namespace was invisible and the duplicate was rejected
  rather than becoming "(copy 2)".

- **The right-axis label could not be entered.** On charts saved before the
  field existed, the input was hidden; on the rest it accepted typing but
  discarded the value on save. Both paths now work.

- **Axis names were clipped at the top of the chart.** The name is anchored to
  the top of its axis, and the space reserved for it was too small, so the
  glyphs were cut off by the canvas edge.

## [0.59.3] — 2026-08-28

### Fixed

- **A lit light tile's name and level were unreadable when the bulb was set
  to a pale color.** The tile drew its text in white whenever the light was
  on, but the background behind that text is the bulb's own color — so a warm
  white or candle setting left the text effectively invisible. Tile text now
  takes its color from the measured contrast against the actual fill, and the
  choice is made per element, since the fill rises from the bottom and can
  cover the level readout while the name is still over the tile background.

### Changed

- **Tile titles now match every other component title** — same size, weight,
  and color as chart and panel titles, and they follow the `title_font_size`
  admin setting in step with them. Previously a tile's name was styled as part
  of the tile's state text: it scaled with `tile_font_size` and dimmed along
  with the icon whenever the device was off. The dimmed treatment still marks
  a device as off, but through the icon and the state readout — a light is
  still called "Kitchen" when it's off.

## [0.59.2] — 2026-08-26

### Fixed

- **A color picked on a light control didn't appear until the device echoed
  it back.** The control held the color you picked only while it *matched*
  what the device reported — but immediately after a write those always
  differ, so the optimistic update was discarded at exactly the moment it
  existed to cover. A locally-picked color now shows at once and yields to
  the device when the hold expires.

- **Picking a color on a light that was off left the toggle reading OFF.**
  Setting a color turns the light on, and the UI now says so immediately, as
  the brightness control already did.

- **Dragging the OS color wheel published a command per mouse movement**,
  resetting the bulb continuously while choosing a custom color. Custom-color
  changes are now rate-limited, with a trailing send so the color you settle
  on is the one applied. Palette clicks are unaffected.

- **Control state could silently stop updating.** The MQTT subscription tore
  down and re-subscribed on every render, so an update arriving mid-teardown
  was lost. Affected every control type.

- **A control that had just sent a command ignored device updates for three
  seconds**, so it lagged behind passive controls watching the same device.
  Updates arriving in that window are now applied when it closes instead of
  being discarded.

## [0.59.1] — 2026-08-25

### Fixed

- **The Connections page failed to load** when any ts-store connection stored
  its push `from` timestamp as an embedded document rather than a number —
  `error decoding key config.tsstore.push.from: cannot decode embedded
  document into an integer type`. The value is a JavaScript `Long` written
  structurally by a non-Go tool. Because the connection list decodes every
  record in one pass, a single malformed document broke the whole response
  rather than just its own connection. The field now accepts both shapes and
  always writes back a plain integer; migration
  `tsstore_push_from_long_object_v1` normalizes stored records on boot.

- **`tile_light` could not be resized below 4 cells wide.** It had no minimum
  size registered, so it fell back to the generic default instead of the 3×3
  every other tile uses. `light`, `garage_door`, and `mqtt_publish` were
  missing entries too and now have them.

## [0.59.0] — 2026-08-25

### Added

- **Color bulb controls: `light` and `tile_light`** (#292). A control for
  Zigbee2MQTT color-capable bulbs, offering power, brightness, and color.

  The tile face shows the light's live color, and one tap anywhere on the
  tile opens its popup to pick a new one — from a light-oriented palette (warm
  whites through saturated accents) or the custom picker for any hex. The
  control publishes the hex directly: Zigbee2MQTT accepts hex and converts on
  the way in, so nothing is converted on the command path.

  On the tile, fill height is brightness and the fill takes the bulb's live
  color. When the device also reports `occupancy`, a read-only motion dot
  appears in the corner; bulbs that don't report it render without one. The
  control is a generic Z2M color bulb, not tied to any particular device.

  Two supporting pieces:

  - `CommandDef.PassthroughValue` publishes a control's value as the whole
    payload, for controls whose command is a composite object
    (`{"state":"ON","brightness":120,"color":{"hex":"#ffd300"}}`) that a
    placeholder-substitution template cannot express. It applies only when the
    value is an object; scalars fall back to the template path. The new
    built-in **Zigbee Color Light** device type uses it.
  - `utils/colorXY.js` converts the CIE `{x, y}` that bulbs report back into
    hex for display — the read direction only. It normalises by the peak
    channel rather than clamping, which keeps saturated colors saturated (a
    clamping conversion turned a mid blue into a pale cyan). Because the round
    trip is lossy, the swatch holds the hex you picked until the device
    reports a materially different color, so an automation recoloring the
    bulb is reflected rather than masked.

### Fixed

- **ts-store push registration 503'd on every channel after the first**
  (v0.58.1 regression). Re-registering a push connection failed with
  `mint inbound push secret: … the (immutable) field '_id' was found to have
  been altered`, taking the stream and the subscribe that triggered it down.
  The push-secret upsert minted a fresh UUID on every call, then asked Mongo
  to replace an existing document with a different `_id`. It now reuses the
  stored record's `_id`, minting one only for a genuinely new channel; the
  secret still rotates per registration. **Anyone running v0.58.1 with
  ts-store push connections wants this.**

- **Dimmers assumed the device shared their 0–100 scale.** Zigbee brightness
  is 0–254, so a dimmer set to "50%" published a raw 50 — actually 20% — and
  read the device's echo back as a percent. A dimmer and a light tile on the
  same bulb visibly disagreed (48% against 19%). Scaling now goes through
  `ui_config.device_scale`, defaulting to the UI maximum so devices genuinely
  on 0–100 are unaffected; migration `dimmer_device_scale_v1` backfills
  existing records for device types that declare a 0–254 brightness range.

- **An off light rendered as lit.** Zigbee reports `brightness` as the
  *remembered* level while `state` is OFF, so a non-zero brightness made
  dimmer tiles show ON for a light that was off. Controls now prefer the
  device's `state` when it publishes one, falling back to level for devices
  that don't.

- **Adjusting brightness turned an off light on without saying so.** Testing
  against real hardware showed the bulb lights up when sent brightness alone,
  and discards a level sent alongside `state:"OFF"` — so "set the level
  without lighting it" isn't achievable there. The control now sends
  `state:"ON"` explicitly and the toggle follows, instead of reporting OFF
  while the light turns on.

- **The color palette was clipped by its container.** Dashboard panels and
  tiles set `overflow: hidden`, cutting the palette off at the edge.
  `ColorSwatchPicker` gained an opt-in `float` mode that renders the palette
  outside the clipping ancestor; existing chart and threshold pickers are
  unchanged.

- **The power toggle's OFF state was invisible**, first from a CSS variable
  naming a token that doesn't exist, then from matching the popup background
  exactly. `controls.scss` is now covered by a test asserting every
  `--cds-*` variable resolves to a real Carbon token and that the toggle
  contrasts with the surface behind it.

- **The app failed to load** after a palette constant moved modules while the
  barrel kept re-exporting it from its old home.

### Changed

- Color-related UI text and code comments use American spelling (`color`).

## [0.58.1] — 2026-08-24

### Security

- **A view-only user could redirect an `api` connection at any host and leak
  its credentials** (#287). The raw query body could replace the request URL
  outright, and the connection's stored headers and bearer / basic / api-key
  credentials were attached *after* that choice — with nothing re-checking that
  the host still matched the configured one. Order was the whole bug: the
  caller picked the destination, then the server attached the secret.

  A raw value may still supply a path, a query string, or an absolute URL **on
  the connection's own host** — every form the query guidance documents. An
  absolute URL pointing anywhere else is refused. Both copies of the logic (the
  legacy datasource and the registry adapter) now share one implementation.

  Reproduced before and after: a `capabilities: ["view"]` user aimed a
  connection at a listener and received its bearer token; against the fix the
  same request is refused and the listener sees nothing. The refusal names no
  host, so it cannot be used to probe what a connection is configured for.

  This also closes an unrestricted SSRF from the same endpoint — cloud metadata
  endpoints, loopback services and internal hosts were all reachable from the
  server's network position.

- **The ts-store inbound push endpoint was unauthenticated** (#260). Anything
  that could reach the server and guess a channel URL could open a WebSocket
  and push arbitrary frames into a live stream — or, because registering a
  channel closes any socket already on it, silently evict the real pusher.

  The callback URL now carries a **per-channel secret** as its final path
  segment, verified before the upgrade. A secret is bound to one channel, so a
  leaked one cannot be replayed against another. This mirrors the secret-gated
  webhook receiver, and for the same reason: ts-store dials *us*, and its push
  API accepts only a URL — there is no header or body field we control on the
  frames it sends back.

  **The advertised callback also follows the deployment's scheme.** It was
  hardcoded `ws://`, so a TLS deployment advertised a plaintext callback. Set
  `DASHBOARD_PUBLIC_TLS=true` where the dashboard is reached over TLS and the
  callback is advertised as `wss://`. The two halves shipped together
  deliberately — embedding a credential in a URL that is advertised as
  plaintext would put the credential on the wire in the clear.

  Every refusal answers 404, so probing cannot enumerate channels, and a
  missing authorizer fails **closed** rather than reverting to anonymous
  accepts.

  **Existing ts-store push registrations are replaced automatically** on the
  owning stream's next start; stale-push cleanup now matches the channel path
  rather than the exact URL, so the pre-#260 registration is removed rather
  than left dialling a URL that no longer authenticates. No manual step.

- **Two extension endpoints were reachable by a read-only user.** Route
  capability rules match on an exact HTTP method, so a verb with no rule falls
  through to the `view` default. Two were missing:

  - `PUT /api/tsstore-alerts/rules/:id` — added with the in-place alert edit
    flow in v0.57.0 without its matching rule, so **editing an alert rule
    required only `view`**. Create and delete were correctly gated the whole
    time; only the edit verb was exposed.
  - `POST /api/edgelake-terminal/execute` — had no rule at all, so a
    **read-only user could run arbitrary AnyLog commands** against any
    EdgeLake connection.

  Both now require `design`, matching the Design-mode pages they are reached
  from. Verified against a running server as a `capabilities: ["view"]`
  principal: both moved from 400 (request reached the handler) to 403, with no
  change for `design` users. A new `TestGetRequiredCapability_Extensions` locks
  every extension verb, including the reads, so the next added route cannot
  silently inherit the `view` default.

  No evidence either was exercised — the UI only offers both behind Design
  mode, and reaching them needed a hand-made API call. Deployments that issue
  view-only credentials (kiosk users, read-only API keys) are the exposed case.

### Changed

- **Reading ts-store alert rules now requires Design**, not View. The rule list
  names every ts-store connection and the conditions being watched — authoring
  information rather than dashboard content — and the extension is reached from
  the Design menu, so Design is the honest floor for seeing it at all.

  Previously the read was deliberately open to any authenticated viewer. This
  tightens that decision now, and the whole `/api/tsstore-alerts` prefix is
  covered by a single method-agnostic rule so no future verb can slip through
  the way `PUT` did.

  **Fired alerts are unaffected.** They reach the notification bell through the
  webhook receiver and the event stream, both gated separately, so a view-only
  user (a kiosk, say) still sees the alerts they are meant to see — they just
  cannot browse the rules that produced them.

## [0.58.0] — 2026-08-22

### Added

- **Line and area charts now break the line where data is missing.** When a
  source misses a collection interval there is no row for it, so the chart
  joined the readings either side and a multi-hour outage looked like a flat,
  healthy line — the most misleading thing a time-series chart can do.

  The expected cadence is detected from the data (median spacing between
  consecutive points), so ordinary collector jitter is tolerated and only a
  genuinely missing interval breaks the line. A new **Data gaps** section in
  the chart editor turns it off for deliberately sparse series (events,
  manual readings) and lets an author declare the interval when detection
  misleads. On by default. Available to the AI as `showGaps` /
  `gapIntervalSeconds`.

  Note the break shows *where* data is missing, not *how long* — a 20-hour
  outage draws the same width as a 12-minute one, because the x-axis spaces
  points evenly rather than by elapsed time. Gaps at true scale need a
  time-based axis (#281).


- **The connection picker gained a sortable "Last modified" column** (#280).
  The picker (component editor → select connection) showed name, namespace,
  type, tags and description — so there was no way to find the connection you
  just edited. The connections *list* page has had the column all along.
  Sorting is on the real timestamp rather than the rendered locale string (a
  string sort puts "1/9/2026" before "12/2/2025" — sortable and wrong), and the
  first click sorts newest-first, since the reason to sort by "Last modified"
  is almost always to find what changed recently.

- **The step dropdown no longer offers resolutions finer than the data** (#277).
  A dashboard reading a 1-minute rollup was still offering 15s and 30s steps —
  asking for a resolution the store can't produce, which draws interpolated or
  empty buckets between the real points and reads as missing data rather than
  as an impossible request.

  **ts-store rollup stores are detected automatically**: a rollup reports its
  window in the store listing, so a 1m-rollup dashboard now floors its own step
  list with no configuration. For sources whose cadence isn't discoverable —
  a Prometheus scrape interval, a raw ts-store store's write rate — a new
  **Minimum step** field on the range variable sets the floor by hand, and
  always wins over detection. When several panels contribute, the coarsest
  floor applies, since anything finer would draw one real series beside one
  interpolated one. A compact `≥ 1m` marker beside the dropdown (with the
  reason on hover) keeps the missing choices from reading as a bug.


- **Per-series unit conversion on line and area charts** (#265). A stored
  column doesn't always hold the unit you want to display — a sensor records
  Celsius, the dashboard should read Fahrenheit. Each series row now has a
  **Unit** button that converts that series' values, so you no longer have to
  change the collector or add a second stored column to see a different unit.
  Built-in tables cover temperature, pressure, distance, mass and speed, and a
  **Custom (scale + offset)** option handles arithmetic they don't
  (a 0–1 ratio shown as a percentage, say).

  The conversion is applied to the **data**, before the chart is built, so the
  axis, thresholds and tooltip all agree — a threshold typed as `80` on a
  series displayed in Fahrenheit means 80 °F. When every converted series
  shares one target unit, the tooltip adopts it automatically unless you set
  your own unit text; a chart that genuinely mixes units (legitimate across a
  dual axis) is left alone rather than mislabelled.

  The setting is scoped to the **component**, so two components reading the
  same column can display different units. The button shows the target unit
  itself (`°F`, `psi`) rather than a generic icon, so a converted series is
  visible at a glance without opening anything, and no row is added to the
  series list.

  Both AI surfaces can set it, so "show the kitchen temperature in Fahrenheit"
  configures the chart instead of rewriting the query or falling back to
  custom code. Stored as `data_mapping.y_axis_conversions`.

### Fixed

- **Alert namespace no longer presents itself as derived from the connection**
  (#283). An alert rule's namespace decides who can see the rule and its fired
  alerts, and it is a property of the *rule* — but the editor put it beside a
  second "filter connections by namespace" dropdown and defaulted it to
  *Follow the connection*, which read as causal. It isn't: a store is
  reachable through several connections that differ only by namespace, so the
  delivering connection's namespace is not a stable identity for a rule, and
  every other object in the app (connections, components, dashboards) takes
  the active namespace at creation instead.

  A new rule now prefills **File alerts into** with your active namespace,
  like every other create form. The connection-filter dropdown is gone —
  connection selection moved to the shared, searchable connection picker (the
  one the component editor uses), which paginates and filters by namespace and
  tag on its own, so there is exactly one namespace control on the page. When
  the chosen namespace differs from the connection's, the editor says so;
  it never blocks, because the two are legitimately independent.

  Editing a rule that carries no namespace — created before the field existed,
  or by the ts-store CLI — prefills the **connection's** namespace (where its
  alerts have in fact been landing) and names both the namespace its alerts go
  to today and the one saving will write onto the rule, so legacy rules heal on
  edit rather than being silently relocated. Change the field first and the
  notice says so: saving then *moves* who can see the alerts. The webhook
  receiver's fallback stays: the CLI can always create rules without one.

  The rule-details page now shows the alert namespace too, matching the
  editor's structure and terminology.

- **Chart tooltips: dark theme, clipping, and getting stuck.** Several
  related faults that together made the tooltip feel broken on a populated
  dashboard.

  The dark and light themes' `tooltip` blocks were **swapped**, so a dark
  dashboard drew a near-white tooltip — and the theme registration only ran
  when a custom-code chart mounted, so spec-driven charts asked for
  `carbon-dark` and silently got ECharts' default. The box is also no longer
  clipped by its panel, which had been truncating series names to fragments
  like `y-1` / `odb-1`.

  Dismissal is fixed in three situations that each left a box stranded on the
  page: the pointer leaving a chart, moving to a *different* chart, and
  scrolling. The cross-chart case is now coordinated by a small broker —
  every ECharts instance creates its own tooltip element on `<body>`, so
  "which chart owns the tooltip" is a page-level question no individual chart
  can answer, and the earlier per-chart fix raced.

  Finally, when the tooltip fits on **neither** side of the cursor it now
  goes *above* it. ECharts only ever flips horizontally and never clamps, so
  a wide multi-series readout on a mid-width panel used to hang off the edge
  with the series names cut off.

- **View-mode toolbar overlapped itself.** The centred dashboard name was
  absolutely positioned — perfectly centred, but out of flow, so it could not
  see the variables row and printed straight over the Step control on a
  dashboard with several variables. The Step dropdown also inherited the
  range picker's 9rem width when it only ever shows a short token (`1h`,
  `15m`), and at phone width (fit mode renders the desktop viewer scaled
  down, so ~390px has to work) the Range dropdown painted over the title
  while Step clipped off the right edge. The step-floor hint contributed too:
  shipped as Carbon `helperText`, it rendered a block *below* the control,
  growing that item's height and pushing the range dropdown off the shared
  baseline — it's now a compact inline `≥ 1m` marker with the explanation on
  hover.

  The navigation controls are also regrouped into one cluster at the start of
  the row (`< [H] [#] >`). They had been split, with "back to dashboards" at
  the far left and prev/home/next at the opposite end — two halves of one
  idea. Return-to-list uses the Dashboard glyph rather than a second
  left-pointing arrow, so nothing in the cluster points left except
  *previous*.

- **Ticking Δ Delta did nothing until the chart was saved and reopened.** The
  per-column accumulator flag (#8) was dropped when it arrived inline on a
  y-axis entry — the shape the editor's live preview emits — so the parallel
  `accumulator_columns` array always won. The preview ignored the tick, then
  the saved chart deltaed correctly, which read as the setting not working.
  Found while adding per-series unit conversion, which uses the same seam.

- **Threshold bands on line, area and bar charts were shifted by one.** Each
  band took the color of the threshold that *ended* it rather than the one
  that *started* it, so a base-green / 24-amber / 30-red stack painted
  0–24 amber and 24–30 red, and drew a stray boundary line at the base value.
  Bands now follow the standard model (the same one the value chart already
  documented, and the one Grafana uses): the first entry is the **Base** — a
  color with no value, painting everything below the first real threshold —
  and each later entry means "from this value upward, use this color", with
  its boundary line belonging to the band it floors.

### Changed

- **Thresholds are now single-axis only.** The settings hide when *Dual
  Y-axis* is on, and a chart already saved with both stops rendering them.
  A threshold value has no unambiguous meaning across two axes: the boundary
  line could only attach to one of them (silently the wrong one for the other
  series), and the band coloring applied to *every* series regardless of axis
  — so a right-axis series in a different magnitude (bytes against a 0–100
  percentage) was painted one flat color.
- The threshold editor reflects that model: the base row has **no value
  input** (its number was never used, and an editable one invited someone to
  set it to something other than the true floor), rows re-sort by value on
  blur so they can be typed in any order, and a band-preview strip shows the
  colors the chart will paint. New rows escalate OK → Warning → Caution →
  Danger instead of starting on the informational blue.

## [0.57.0] — 2026-08-19

### Added

- **Staleness alert rules** (#242). A rule can now fire on the *absence*
  of data instead of on a matching record: give it a max age (`90s`,
  `5m`, `2h`) and it fires when the store has gone that long without
  receiving anything — catching a collector that died, which no
  condition can express. The editor swaps the Condition field for Max
  age when the type is selected, so the combination ts-store rejects
  (both fields, or neither) can't be entered. Staleness is per store,
  not per series; a store that never received data never fires; and
  recovery is silent rather than emitting a "resolved" event.
- Alert lists, the detail view, the clone picker and search are all
  rule-type aware — a staleness rule shows `no data for 5m` where a
  condition rule shows its expression, and is searchable by its max age.
  Rules created before ts-store#134 carry no rule type and continue to
  render exactly as before.

- **Alert rules can be edited in place.** The pencil on an alert row
  opens the rule wizard prefilled from ts-store, and saving updates the
  rule via ts-store's new `PUT /api/stores/:store/alerts/:id`
  (ts-store#166, v0.20.3+). Unlike the delete-and-recreate this
  replaces, an edit preserves the alert's id, `created_at`, its on-disk
  poll cursor (so it resumes rather than replaying) and its fired
  counter. Condition, cooldown, poll interval, restart policy, MQTT
  topic/QoS and the dashboard deep-link are all editable.
- Edit is offered only on rules the connection's key can **manage** —
  view-only rows get a disabled pencil with an explanation, matching how
  Delete already behaved (#257).

### Changed

- Everything that addresses a rule — connection, store, delivery type
  and destination URL — is fixed once it exists and renders read-only
  in edit mode. The update is sent to whichever ts-store the connection
  points at; ts-store persists alerts per store (so a rule can't move
  between them) and keeps the two transports in separate lists; and the
  URL is held back because ts-store masks query-string credentials on
  read and has no un-redact on write, so round-tripping a masked URL
  would silently destroy a working credential. Changing any of them
  means deleting the rule and creating a new one. What stays editable is
  the rule's behavior: name, condition, cooldown, restart policy, MQTT
  topic/QoS and the dashboard deep-link.
- The destination URL displays with its credential masked (`********`),
  matching the connection editor's treatment of secrets.

### Fixed

- **A rule now chooses which namespace its fired alerts are filed into**
  (#263). That namespace gates who can see the alert on the bell, but it used
  to be copied from whichever connection delivered the webhook — and since
  #248 one store is commonly reachable through several connections in
  different namespaces, so visibility depended on which connection happened to
  be picked in the wizard rather than on intent. The rule editor gained a
  **File alerts into** field (editable on existing rules — unlike the
  connection/store/type/URL it doesn't address the rule, so changing it moves
  nothing), carried through ts-store's `external_ref`. Rules created before
  this, or by the ts-store CLI, carry no namespace and keep inheriting the
  connection's — no migration.


- **Agent dashboard edits no longer destroy panel variable bindings** (#268).
  `update_dashboard` replaces the whole panel array, but the panel schema shown
  to the Assistant and to MCP omitted `connection_tags` (per-panel connection
  family in tag_value swap mode) and `component_overrides` (per-panel
  component-swap rules). An agent that read a dashboard, moved one panel and
  wrote it back silently wiped both on every panel — it was never told they
  existed. Both are now advertised on both surfaces, with an explicit warning
  that panels are replace-semantics and must be echoed back.
- `DashboardPanel` is now covered by the schema-parity backstop (#54), which
  previously locked only `ChartDataMapping`, `DashboardSettings` and
  `ChartQueryConfig`. That gap is why #268 could happen: a field added to the
  panel model stayed invisible to the agent with nothing failing. A new panel
  field must now be exposed, or allowlisted with a stated reason.
- Removed a phantom `title` property from the Assistant's panel schema —
  `DashboardPanel` has no such field, so anything an agent set there was
  silently discarded.
- MCP's `update_dashboard` described settings as "replaces the whole settings
  object". It has merged per-key since #135; the description now says so, and
  contrasts it with `panels`, which really does replace.
- MCP settings documentation gained `panel_background`, undocumented on both
  create and update.


## [0.56.0] — 2026-08-15

### Added

- **Every readable alert rule is now visible** (#257). Building on
  ts-store v0.20.3's reclassification of alert reads to the `read` class:
  the alerts page lists rules from every store an endpoint-scoped
  connection's key can *read* — not just the stores it can manage — with
  rules created by the CLI, collectors, or scripts appearing alongside
  dashboard-created ones. Rows the key cannot administer render view-only
  (Delete disabled with an explanation) instead of being hidden; a rule's
  actions always route through a manage-capable connection when one
  exists.
- One endpoint-scoped connection with a `read:*` key is now a complete
  "see everything on this server" alerts setup — grant changes on the
  ts-store side appear on the next page load with no dashboard
  reconfiguration.

### Changed

- **Alert pages restyled to the Design-editor language** (#258): filled
  field tiles, uppercase section headers, and the connection editor's
  form structure on both the rule wizard and the read-only rule details
  page (previously bare, run-together text). The styling now lives in a
  shared partial consumed by the connection editor too.
- The rule wizard opens pre-scoped to your active namespace (when it has
  ts-store connections), with the namespace filter as a single-select
  dropdown showing the namespace name.
- The alerts list scrolls inside the table (fixed header + toolbar),
  matching the connections list.

### Fixed

- The same alert no longer appears twice when one ts-store server is
  reachable through differently-addressed connections (IP vs hostname) —
  rows deduplicate on rule identity, merging the connection lists.

## [0.55.0] — 2026-08-14

### Added

- **ts-store alerts on endpoint-scoped connections** (#248 PR 3, completing
  the #248 core arc). The alerts extension drops its one-store-per-connection
  assumption: rule identity is now (connection, store, alert). The central
  alerts page lists rules from every store an endpoint-scoped connection's
  key can *manage* (alert administration is a per-store `manage` grant under
  ts-store's scoped keys), with per-store error attribution so one bad store
  doesn't read as a dead connection. The rule wizard gains a store picker on
  endpoint-scoped connections — manage-granted stores only, with a clear
  explanation when the key has none — and the auth probe and condition-field
  discovery follow the chosen store. Connections pinned to one store behave
  exactly as before.
- The connection schema endpoint accepts `?store=` for per-store field
  discovery on endpoint-scoped connections.

### Changed

- The inbound alert webhook receiver validates an endpoint-scoped
  connection's payloads against the key's manage-granted store set (cached;
  fails open if the set can't be refreshed, so deliveries are never dropped
  by the check itself). Pinned connections keep the exact store-match
  validation.

## [0.54.0] — 2026-08-14

### Added

- **Time-of-day column formats for data tables** (#254). The dataview
  per-column format dropdown gains the chart x-axis vocabulary — Time,
  Time + seconds, Date, Date + time, Date + time + seconds — so a
  timestamp column can finally render as a clock time. Previously the only
  "HH:MM:SS" option was the elapsed-seconds duration formatter, which
  rendered an epoch timestamp as ~211221 hours; the duration entries
  remain for genuine elapsed-seconds columns, relabeled "Duration in
  seconds (…)".
- **Data tables default to newest-first** (#255). A new **Initial sort**
  option (Newest first / Oldest first / None) on data tables, applied to
  the timestamp column. Newest first is the default — including for
  existing tables that never chose — so live tables read top-down like a
  log viewer, with new rows sorting into place at the top. A viewer
  clicking a column header still overrides it; tables without a visible
  time column keep delivery order.

### Internal

- First DOM-level component render tests (AG Grid mounted in jsdom) join
  the client test suite.

## [0.53.1] — 2026-08-13

### Fixed

- **Store picker missing on streaming endpoint-scoped ts-store
  connections.** The component editor's store dropdown (new in 0.53.0)
  rendered only in the REST query section, which streaming-transport
  connections never reach — an endpoint-scoped streaming component had no
  way to choose its store. The picker now renders for both transports.
  (#248, PR #253)

### Internal

- First client component-test harness (vitest + Testing Library) with a
  regression test pinning the store picker's visibility across
  transport × pinned/endpoint-scoped; runs in PR CI.
- Go toolchain 1.26.6 (six stdlib CVE fixes; unblocks the govulncheck
  gate).

## [0.53.0] — 2026-08-13

### Added

- **Endpoint-scoped ts-store connections — the store moves to the component**
  (#248 core, PRs #251/#252). A ts-store connection's store field is now an
  optional **pin**: set it and the connection stays bound to that one store
  exactly as before; leave it empty and the connection is *endpoint-scoped*
  (server + API key only), with each component choosing its own store from a
  dropdown in the component editor — like one SQL connection serving many
  tables. The dropdown lists the stores the connection's key can read
  (ts-store ≥ v0.20.0-rc.2 scoped keys), each store's data type (json /
  schema / text) is resolved per store automatically, and the no-store
  connection test validates connectivity + key grants in one call
  ("N stores accessible").
- **Per-store streaming channels** (#252). On an endpoint-scoped streaming
  connection, components on the same store share one live push channel (one
  ts-store push registration per distinct connection+store), and components
  on different stores get independent channels with stable, restart-safe
  inbound URLs. Pinned connections keep their exact previous streaming
  identity — no reconnect or re-registration on upgrade.
- New API: `GET /api/connections/:id/stores` — store discovery for
  endpoint-scoped connections; entries carry the key's per-store access
  classes.

### Changed

- The pinned ts-store connection test's auth probe now checks a **read**
  endpoint instead of the alerts list — under ts-store scoped keys the
  alerts list requires the `manage` class, and a healthy read-only
  dashboard key must pass the test.

### Fixed

- ts-store streaming teardown no longer blocks concurrent subscribers for
  up to 10 seconds while deleting the push registration.

## [0.52.1] — 2026-08-11

### Fixed

- **Text panels follow the tag-value swap selection again.** In the new
  Swap-by-tag-value mode a `{{variable:…}}` token in a text panel rendered
  the baseline host's value no matter what the picker said (the viewer
  looked the selection up as a connection id, which a tag value never
  matches, and fell back to the reference connection). The selection is
  now used directly as the display string, on desktop and mobile viewers
  and in the text-panel editor's live preview. Connection mode was never
  affected. (#186 regression)

### Security

- **Dependency updates resolving 5 Dependabot alerts** (PR #250):
  js-cookie 3.0.7 via Clerk's own `@clerk/shared` 3.47.8 pin (the
  cookie-attribute-injection advisory — Clerk login verified on pre-prod),
  nanoid 3.3.18 in client and udoc, and udoc overrides moving
  serialize-javascript to 7.x and uuid to 11.x now that patched forward
  releases exist. The two `image-size` advisories have no patched release
  upstream and are recorded in `security/accepted-vulns.yaml` (build-time
  docs tooling only) pending an upstream fix.

## [0.52.0] — 2026-08-10

### Added

- **Swap by tag value — one selection swaps every related connection.**
  A dashboard whose panels span related connections for the same host
  (Synology stats + Docker daemon + container stats…) previously needed one
  swap per connection. A new **Swap by: Tag value** mode on the
  connection-swap variable changes what the picker selects: the dropdown
  lists distinct values of the key tag (e.g. `host`) — each host once — and
  every panel resolves its own connection for the selected value.

  Panels bound to a different sub-family (the Docker daemon connection
  rather than the Synology one) declare it via a new **"Panel connection
  tags…"** menu item, whose modal shows a live resolution preview: every
  selectable value → the connection the draft tags resolve to, or an
  explicit no-match. Tag semantics are gate-then-narrow: the variable's tags
  admit a connection at all, panel tags narrow within that — so de-tagging
  a connection removes it from every family at once.

  Partial coverage is annotated in the picker ("host — 2 of 3 families"),
  and a panel with no connection for the selected value renders an empty
  state naming the gap — never another host's data. Connection mode is
  byte-identical to before; existing dashboards are untouched.

- **Current State per Series works on streaming connections.** A tag-value
  swap is exactly how a REST-authored `latest_by` component lands on a
  streaming connection — where nothing reduced, and a "current state" table
  reverted to N rows per container. The setting is now treated as intent and
  honored per transport: the streaming backfill seeds from the source
  reduction (time-bounded, so large stores answer in milliseconds instead of
  scanning everything), escalates to a count-bounded pull when the seed
  fails or comes back empty, and the client keeps deduplicating to one row
  per series as live data arrives.

- **Transparent fullscreen header.** With transparent panels on, the
  fullscreen toolbar was the only opaque band left — a solid grey strip
  interrupting a dashboard that otherwise floats on the canvas. It now drops
  its fill in fullscreen and keeps only a subtle bottom rule. A dashboard
  explicitly set to solid panels keeps its opaque toolbar; windowed view is
  unchanged.

- **Header auto-hide for kiosks.** A per-user preference (default off) plus
  a `?autohide=1|0` URL override fade the fullscreen toolbar away after a
  few seconds idle. Move the pointer to the top edge, tap the top strip, or
  press Escape to bring it back. The URL form is the kiosk lever: a kiosk
  link hides the chrome without changing the preference of the (often
  shared) account it's signed in as. Hiding is an overlay, not a reflow —
  panel geometry is identical whether the header shows or not.

### Changed

- **ts-store REST components no longer offer client-side Current State Per
  Series or Sliding Window.** Both duplicate reductions the non-streaming
  query can already push to the source (`latest` and `since`/`range` query
  types), which reduce at the store instead of shipping rows to discard.
  Both remain for streaming connections, where they were built. A saved REST
  component that had one enabled self-heals at save rather than applying it
  invisibly.

### Fixed

- Swap-issue badges painted on the wrong panel in view mode (every badge
  anchored to the grid's corner), and their tooltips clipped or vanished
  depending on alignment.
- Text panels were badged for swap compatibility they can't have, and
  produced garbage in tag-value mode.
- The panel edit menu could run off-screen (stale height estimate replaced
  with a measured one).
- The "Swap by" selection was lost on the edit round-trip.
- A streaming connection with failed auth now surfaces an inline error on
  the panel instead of spinning forever.

### CI

- **govulncheck** added to the server PR checks, motivated by it catching
  two reachable vulnerabilities Dependabot missed.

## [0.51.0] — 2026-08-04

### Added

- **Value tiles can scale a column that is already in KB/MB/GB.** A column
  holding megabytes rendered `123,456` as `123.5k` — Compact SI scales the raw
  number with no idea what it means. Set the tile's **Source unit** and it
  scales once before formatting, so `plain`, `compact`, `auto`, and `duration`
  all agree and a tile can't disagree with a grid cell on the same column.

  Decimal (`k`/`M`/`G`/`T`) and binary (`Ki`/`Mi`/`Gi`/`Ti`) are separate
  entries deliberately: disk vendors mean 1e6 by "MB" while memory and
  filesystem stats mean 1024², and collapsing them is a silent 2.4% error at G
  and ~10% at T. The unit is named rather than entered as a raw multiplier —
  a multiplier can't be validated, so a mistyped zero renders a plausible
  wrong number with nothing to catch it.

- **Value thresholds can color the tile background, not just the text.**
  Thresholds previously only set the text color, and the Background option was
  a static fill with no connection to them, so "fill the tile red when it's
  bad" was unreachable. A new **Threshold target** chooses Text (the existing
  default), Text and background, or Only background — the last deriving a
  readable text color automatically.

- **Current State Per Series — one row per disk, volume, or container.**
  Streaming data arrives as a running history, so a live data table fills with
  hundreds of rows covering the same handful of series. The new **Current State
  Per Series** setting collapses that to the newest row per series.

  Pick the column whose distinct values you want one row each for (`disk`,
  `volume`, `container`). A timestamp column is optional — leave it blank on a
  live stream and the most recently received row wins.

  Available on **Data Table, Bar, Line, Area, and Scatter** — the types that
  show several series at once. Deliberately not offered on **Value** or
  **Gauge**, where "the current value of disk1" is better expressed with a
  filter plus a **Last** aggregation, nor on **Banded Bar**, whose related
  columns share a single timestamp.

  Non-streaming ts-store connections already had this as the **Current State
  (latest per series)** query type, which reduces at the source and is still
  the better choice there. This is the twin for *streaming* connections, which
  can't push the reduction down to the source.

### Changed

- **The component editor's data-processing settings are now grouped and ordered
  by when they actually run.** The Data Mapping tab previously listed these
  sections in roughly the reverse of their execution order — Filters and
  Aggregation appeared first, while the Sliding Window that runs *before* them
  came last. Reading top to bottom suggested a sequence that wasn't what
  happened, which made it easy to misjudge why a chart showed what it showed.

  They now appear under two headings: **Server-side processing** (Time Bucket
  Aggregation, which runs in the server against the live stream, before data
  reaches the browser) and **Client-side processing** (Sliding Window → Current
  State Per Series → Filters → Aggregation & Sorting, in pipeline order). No
  setting changed behavior or moved tabs — only the order and grouping.

- **Data tables fill the width of their panel.** The last column now takes up
  whatever width is left over, so a table ends flush with the panel edge
  instead of stopping short and leaving a dead strip beside the rows. The last
  column's own width becomes a floor it can grow from but never shrink below,
  so a table that genuinely doesn't fit still gets a horizontal scrollbar
  rather than crushed columns.

  The component editor is deliberately excluded — it's a fixed-width authoring
  surface where columns may legitimately exceed the panel, and a column that
  stretched on its own would hide the width being set.

- **Data tables honor the transparent-panels setting.** The data table was the
  one component that ignored `transparent_panels`, staying an opaque slab on a
  see-through panel. The header band, the lighter striped rows, the surround
  border, and the vertical column rules now let the canvas through. The
  alternating row tint stays as a translucent wash so rows remain trackable
  across a wide table without blocking a background image.

- **Data table chrome cleanup.** Removed a stray separator after the last
  header cell and a doubled border down the right of the rows, squared off the
  grid's rounded corners so they no longer fight the panel's own, and tightened
  the header band by 4px — which is what lets a partial row show at the bottom
  as the "there's more, scroll" cue. Header labels now match the row text
  color, and cell text no longer renders heavier than the header above it.

### Fixed

- **Streaming data tables showed no rows until a live record arrived.**
  Affected every streaming data table. The grid is seeded once and then fed by
  transactions, but a backfill that resolved before the grid mounted was
  dropped by both paths — so the table sat empty until a record happened to
  push, then painted normally.

- **A dashboard could briefly reset its own layout on load.** A configuration
  read that ran before the auth token was available returned nothing, which
  read as "no saved layout" and triggered a spurious reset.

- **An author's own column widths no longer override the layout they just
  saved.** Column widths are per-user, so a viewer's drag beats the author
  config — right for viewers, but it stranded the author: drag a column while
  viewing, later edit that component and save, and the old widths sat on top of
  the layout just saved with nothing on screen explaining why. Saving a
  component now clears that user's stored widths for it. Other users' drags are
  untouched.

- **ts-store alerts no longer imply multiple rules per alert.** The UI and docs
  still described a multi-rule model that ts-store doesn't have.

### Security

- **Dependency vulnerabilities cleared across server, client, Electron, and the
  docs site**, including two reachable Go vulnerabilities that Dependabot never
  reported. Electron moved 28 → 43. The npm audit now scans every workspace
  rather than the client alone.

## [0.50.0] — 2026-07-31

### Added

- **Synology components can be built from scratch.** Previously the only way to
  get a working Synology component was to duplicate an existing one. Building a
  new one always produced a query that failed, and the two looked *identical* in
  the editor — they differed only in fields the editor never showed, which is
  what made it hard to spot.

  The component editor now has a **DSM API** picker for Synology connections:
  choose what you want to read — System Info, System Utilization, Installed
  Packages, Services, Storage Disks — and the call is assembled for you. The
  dispatch details that have to be exactly right (method, version, result path,
  and the `additional` fields that packages need or every status comes back
  null) are supplied by the connection type rather than typed by hand.

  Existing Synology components are unaffected and now show which API they use.
  One saved with an unrecognized query keeps working and is labelled *Custom
  query*, so a component broken this way can be repaired by picking a preset.

  Under the hood this is a general mechanism, not a Synology special case: a
  connection adapter can now **declare its query-authoring surface** alongside
  its registration, and the editor renders whatever it finds. Synology is the
  first adopter; every other connection type is untouched.

- **Mobile view mode: Stacked or Fit.** On a phone the dashboard stacks into a
  single readable column. Some boards are built to be read *as a whole* —
  a wall display, a status board where the arrangement carries the meaning —
  so the fit-mode menu now offers **Stacked (mobile)** alongside the fit
  options, and the stacked view has a fit-to-screen button.

  The choice is remembered **per user** and applies to every dashboard until
  you change it. Fit mode shows borders and preserves the real layout, exactly
  as on a desktop; stacked mode doesn't. Editing stays a desktop activity — the
  design controls are hidden on a phone in either mode.

  **Actual size** is dropped from the menu on a phone (1:1 pixels shows a
  corner of the board and little else), unless it's the mode already in effect.

- **Borders group panels for mobile flow order.** On a phone the dashboard is
  stacked into one column, and a plain reading-order sort loses the clustering
  you expressed on the grid: two side-by-side groups interleave row by row, and
  a visually-single row whose panels have staggered tops splits apart.

  A border already means "these panels belong together," so it now decides
  mobile order — panels inside one flow as a unit before anything outside it.
  Groups nest: a border inside a border flows as a nested unit, and a group
  sorts against its neighbours by where it sits on the grid.

  Nothing about a group is drawn on mobile; this changes sequence only.

- **Hidden border style.** A fourth line style, alongside solid / dashed /
  dotted. A hidden border draws nothing on the dashboard but still exists and
  still groups the panels it encloses — so you can control mobile order without
  putting a box on the desktop layout.

  It stays visible as a faint hairline **throughout edit mode** (not only while
  the Borders tool is active) so you can see one is there while moving panels
  in and out of it. It disappears entirely in view mode. Color and width
  controls are dropped for it, since neither has anything to paint.

### Fixed

- **Gauges and value tiles fill their panel on a phone.** In the stacked mobile
  view a gauge rendered small with wide empty margins, and a value tile's
  digits overflowed their row.

  Two separate causes. The fullscreen button's tooltip wrapper was an in-flow
  child of the panel row, so it silently claimed ~29px of height that the chart
  never received — and a gauge sizes its dial to the *smaller* canvas
  dimension, so losing height shrank the dial. Separately, the value tile's
  height rule still matched the pre-v0.47.0 `number` type name, so a `value`
  tile matched no rule at all and lost the container its font sizing depends
  on.

- **Gauge dials sit slightly lower, using more of their panel.** A gauge draws
  a partial arc — 270° on Classic, 220° on Modern — but the empty remainder was
  still reserved beneath it, leaving dead space that was most obvious on the
  Modern preset. The dial now shifts down by part of that gap. Full-circle
  gauges are unaffected.

- **Number fields in the component editor can be cleared again.** Emptying a
  numeric setting — End Angle was where this showed up — immediately refilled
  it with the default, so you couldn't backspace past the existing digits; you
  had to type the new value first and then delete the leftovers. Affected every
  spec-driven number field.

- **Panel action icons line up.** The download and view-as-table icons sat at
  different heights, in both the dashboard grid and the mobile stacked view.

- **The fit-mode menu fits on a phone.** Its longest options wrapped onto two
  lines, and in landscape the last item could sit below the bottom of the
  screen where it couldn't be reached. Overflow menus are now capped to the
  visible viewport height and scroll internally.

- **Dashboard thumbnails no longer capture only the top-left corner.** A
  dashboard larger than the browser window — a 2K/4K canvas, or any board at a
  high scale percent — produced a thumbnail with content in one corner and
  black everywhere else.

  The capture laid the page out in a clone sized to the *browser viewport*, so
  anything past the window edge was never rendered. It now sizes the clone to
  the dashboard. This looked intermittent because it depended on the browser
  window: the same dashboard captured correctly on a wide window and badly on a
  narrow one.

## [0.49.0] — 2026-07-30

### Added

- **Duplicate a panel from the dashboard editor.** The panel edit menu gains
  **Duplicate**, which copies the panel, the component on it — a fresh
  `<name> (copy)` — and its border if it has one, placing the copy in the first
  free space beside the original.
  The fast way to build a row of near-identical tiles: duplicate, then edit the
  copy. Because it's a separate component, editing it doesn't touch the panel
  you copied from. (Use **Select Existing** when you want two panels sharing one
  component instead.)

- **Panel delete offers to clean up an orphaned component.** Removing a panel
  leaves its component in the library, which is usually right — but when the
  panel was the *only* thing using it (no other panel here, no other dashboard),
  the delete confirmation now offers to remove the component as well. The
  checkbox is **off by default**: the panel goes either way, and the component
  is deleted only if you ask. When the component is still used elsewhere, the
  panel is removed with no prompt at all.

- **Duplicate components and connections.** The component and connection lists
  gain a **Duplicate** action on every row and tile, matching the one
  dashboards already had. It copies the record as `<name> (copy)` in the same
  namespace and leaves you on the list — no editor round-trip, no selector to
  fill in. A repeated copy bumps to `(copy 2)`, `(copy 3)`, and so on.

  Connections duplicate **server-side, credentials included**, so the copy
  works immediately. This has to happen on the server: the API masks secrets on
  read, so the browser only ever sees `********` and cannot build a usable copy
  — and connection types with mandatory credentials (Synology) rightly refuse
  to be created without them. New endpoint:
  `POST /api/connections/:id/duplicate`.

  A duplicate always lands in the **source's namespace**, and you can only
  duplicate a connection you already have a grant on. Duplication is the one
  write path that moves real secrets, so it deliberately takes no destination
  parameter — credentials can't be copied out of the namespace holding them.
  Moving the copy afterwards goes through the normal update path, which
  requires access to the destination.

  This replaces the **From Existing** item in the Create menu for these two
  entities, which needed an extra picker to do the same job and created
  nothing until you saved. The Create menu now collapses to a plain button
  when only one create option remains. (#203)

- **Create a duplicate when picking a component for a panel.** The dashboard
  editor's **Select Existing** picker gains a **Create a duplicate of the
  selected component** checkbox. Confirm with it checked and the panel gets a
  new `<name> (copy)` instead of the original — the fast path for "I want this
  chart, but slightly different," without the edits reaching every other
  dashboard using it.

  The copy is created when you confirm, so it exists immediately and shows up
  in the component list; cancelling the picker creates nothing. Leave the box
  clear for the existing behavior of placing the shared component itself.
  (#221)

- **Shared-component save warning and panel indicator.** Components are shared
  entities, so editing one changes every dashboard using it — easy to forget
  when the edit is made from a single dashboard's editor. Two additions make
  the sharing visible before it bites:

  Saving a component that's on more than one dashboard now asks for
  confirmation and **names the dashboards the save will reach**. This applies
  to all three save paths: the component detail page, the editor opened from a
  dashboard panel (which previously had no confirmation at all), and the AI
  builder's draft promotion. Dashboards in a namespace you can't view are
  counted but not named, so the number stays honest without leaking anything.

  In the dashboard editor, panels whose component is used elsewhere carry a
  **counter icon in the panel header**, with a tooltip naming how many other
  dashboards are affected.

  Neither blocks anything — sharing is normal and often the point. They exist
  so the choice is deliberate, and both point at duplication as the way to make
  a change that stays local. New endpoint: `GET /api/components/:id/usage`.

- **Per-dashboard panel background.** Dashboard Settings gains a **Panel
  background** choice — *Default*, *Solid background*, or *Transparent
  background* — that overrides the deployment-wide Transparent Panels setting
  for that dashboard alone. Default follows the deployment setting, so
  existing dashboards are unaffected. Only the panel chrome changes; sizes and
  positions are identical either way.

- **Gauge styles.** A **Gauge Style** dropdown applies a whole coordinated
  look to a gauge in one pick, instead of setting a dozen interacting options
  by hand. **Modern** is a single threshold-colored arc sweeping over a flat
  track — no tick marks or dial numbers, a slim needle, the value set high in
  the dial with an optional caption beneath. **Classic** is the traditional
  dial: the track painted in green/yellow/red threshold bands, with tick
  marks, dial numbers and a broad pointer over a center hub.

  New gauges start on Modern. **Gauges created before this release keep
  rendering exactly as they did** — they read as Classic and change only if
  you choose otherwise.

  A style is a starting point, not a mode: everything it sets stays editable
  under **Dial & Arc**, **Ticks & Pointer** and **Readout**, and the dropdown
  reads **Custom** once you change any of them, so it's clear that picking a
  style again will overwrite your tuning. Choosing a style touches appearance
  only — min/max, thresholds, unit, decimals and SI abbreviation all survive.

  Newly adjustable: dial start and end angle, dial size, arc coloring mode and
  thickness, split lines, dial numbers, pointer visibility/length/width, the
  center hub, value size and position, and a caption with its own size and
  position.

### Fixed

- **Border edges now snap to the cell edge you're pointing at.** Dragging a
  border's edge meant overshooting the target by most of a cell before it
  would move — the edge visibly lagged the cursor. Worst at the canvas edge,
  where there was no further cell to drag into, so the outermost column and
  row were the hardest of all to land on.

  An edge now snaps to the nearest cell boundary, and counts as arrived once
  the cursor is within a few pixels of it, so it tracks your pointer instead
  of trailing a cell behind. Applies to all four edge grips and the corner.

- **Switching a dashboard's Panel background back to Default didn't stick.**
  Setting a dashboard to *Solid* or *Transparent* saved fine, but changing it
  back to *Default* (inherit the deployment setting) silently reverted: the
  editor showed the new look, and the dashboard came back with the old one on
  the next load.

  The editor dropped the field from the save when it was empty, and a settings
  update only writes the keys the request actually contains — so "back to
  Default" was indistinguishable from "don't touch it," and the previous choice
  survived. The editor now sends the empty value explicitly, so all three
  states round-trip in both directions. (The storage layer already handled the
  empty value correctly; only the request was missing it.)

- **Duplicating a dashboard dropped its borders.** The copy was assembled in the
  browser from a hand-listed set of fields, and adornments weren't on the list —
  so every border you'd drawn was silently missing from the duplicate (and any
  field added to dashboards later would have gone the same way).

  Duplication now happens server-side and copies the whole record, so borders,
  panels, settings, variables, tags and metadata all come across. Panel ids are
  regenerated for the copy and panel-bound borders are remapped onto them, so
  the two dashboards don't share ids. Panels still reference the **same**
  components — a dashboard copy points at them rather than cloning them.

- **Aggregations now actually apply on Gauge and Value charts.** Choosing
  **Average** (or Min / Max / Sum / Count) on a single-value chart displayed
  the *first raw reading* instead of the aggregate — the number was computed
  correctly and then discarded, with no error to indicate it. Both types now
  show the aggregated value, so "average over the last 5 minutes, ignoring
  spikes" (a sliding window plus Average) works as written.

- **The aggregation Field can no longer point at the wrong column.** On Gauge
  and Value it is fixed to the Value Column and shown greyed out. Previously
  it could be left blank — which silently fell back to the first raw reading —
  or set to a column the chart doesn't display, which aggregated data you
  never see.

### Changed

- **CI now checks `gofmt` on the Go files each pull request touches.** A new
  step in the existing server job; a PR that leaves an edited `.go` file
  unformatted fails with the filenames, the exact `gofmt -w` command, and the
  diff. Deliberately scoped to *changed* files rather than the whole tree —
  a large number of files predate the check and differ only in whitespace, so
  gating the repo would either block every PR or force a codebase-wide
  reformat that destroys `git blame`. New and edited code is formatted from
  here on, and the backlog clears as files get touched.

- **The last "datasource" naming is gone from the API surface.** The
  `POST /api/connections/{id}/command` endpoint was still grouped under a
  `datasources` tag in Swagger UI — a one-endpoint leftover from the
  connection rename — and now groups under `connections` with the rest.
  Alongside it, `GET /api/dashboards`' description told callers to use
  `include_datasources=true`, **a parameter that does not exist**; the real
  one is `include_connections`. No request or response shape changed.

## [0.48.0] — 2026-07-28

### Added

- **Synology DSM connection type.** A read-only `api.synology` adapter for
  Synology NAS, covering service and package status plus system metrics
  (CPU, memory, disk, volume, network). The connection editor infers the
  available columns by sampling the DSM APIs, so charts and data tables can
  be mapped without knowing the response shape in advance.

- **The component editor loads its data on open.** Opening a saved component
  now runs its query automatically, so column pickers, axis dropdowns and the
  Data Table column editor are usable immediately instead of waiting for a
  manual **Fetch Data**. It only fires for saved components with everything
  the query needs, and never where a fetch would open a picker or start a
  live capture.

- **Data Table columns are now shaped on the table itself.** The Columns
  section instantiates the real table with your own data in it: drag a
  column's edge to set its width (the pixel value shows in the header as you
  drag), drag a header to reorder, and hide a column from its header. Per-column
  settings that aren't a drag gesture — display name, value format, an exact
  pixel width — moved behind a **⚙** button in each header. **Auto-size**
  is available per column and for the whole table.

  This replaces typing a pixel number into a form, saving, and switching to
  preview to find out what it looked like.

  Hidden columns are listed as tags below the table so they can always be
  found again, and **Show hidden** brings them back into the table (greyed)
  to un-hide in place. Widths set here remain the chart default — a viewer
  can still drag headers in the live dashboard to override them for their
  own session.

- **Per-column conditional formatting on Data Tables.** A column can carry a
  list of rules — **equals**, **contains**, **greater than**, **less than**,
  **is empty** — each with a color. A `status` column can show green for
  `running` and red for `stopped`. Rules are checked top to bottom and the
  first match wins, so specific rules go above broad ones; text matching
  ignores case, and numeric operators skip cells that aren't numbers.

  Each rule colors the text or the text and background, and can paint the
  whole row instead of the single cell (if rules in several columns claim a
  row, the leftmost wins). A live preview beside each rule shows how it will
  render.

- **Background color on value charts, with automatic contrast.** A value tile
  can be filled with a color — a status tile that reads as a block of red
  from across a room rather than a red number on a dark panel. You pick only
  the fill: the value's text color is paired automatically from Carbon's
  matching light/dark sets, so the number stays readable whatever you choose.
  The swatches lead with the same alert ramp the thresholds use.

  Color thresholds and text rules still take precedence when they match —
  setting a background doesn't switch threshold coloring off.
- **Transparent panels.** A new **Transparent Panels** appearance setting in
  Manage → Settings drops the panel background, border, and title-band fill
  across every dashboard, so components appear to float directly on the dark
  canvas instead of sitting on raised tiles. Off by default — existing
  deployments look exactly as they do today.

  Only the panel chrome changes: sizes, positions, and spacing are identical
  either way, so turning it on can't reflow a dashboard. A component that
  paints its own background still shows it. Applies on next page load.

### Changed

- **Dashboard borders can be built by clicking, not just dragging.**
  Dragging out a rectangle still works unchanged, but it's awkward when the
  panels you want to group aren't already a tidy block. Now: with nothing
  selected, click an empty cell to drop a one-cell border around it (when a
  border *is* selected, clicking empty grid deselects it instead, so
  clearing a selection never leaves a stray box behind). Then
  <kbd>Shift</kbd>-click each
  panel or cell to take in — the border grows to the smallest rectangle
  containing everything clicked. Clicking anywhere on a panel takes in that
  whole panel, so grouping is one click per panel rather than one per edge.

  To pull a border back in, **<kbd>Shift</kbd>-click a cell inside it** (or
  double-click, which does the same). That cell becomes the new corner: the
  nearer left/right edge and the nearer top/bottom edge both move in to meet
  it. So <kbd>Shift</kbd>-click has a single rule — it sets the boundary to
  where you clicked, growing the border from outside and shrinking it from
  inside. The edge grips are unchanged and remain the way to move a single
  edge precisely.

  Starting a drag in the gap *between* two panels now resolves by drag
  direction: the box starts on the side you drag toward, rather than on
  whichever cell the gap happened to round to. This makes it possible to
  start a border exactly on an edge. The narrow band just outside the
  outermost panels is live too, so a border can be started on the canvas
  boundary itself.

- **Move several panels at once.** <kbd>Shift</kbd>-drag a box across the
  canvas to select every panel fully inside it, then drag any one of them to
  move the whole group as a block. Clicking empty space clears the selection
  without doing anything else, so a near-miss can't scatter a group you just
  built; <kbd>Esc</kbd> clears it too. The selection is a working aid, not
  saved state — it clears on save, on switching to Borders, and on leaving
  the editor.

### Fixed

- **Borders along the top or left edge no longer disappear in view mode.** A
  border drawn against column 0 or row 0 rendered while editing and then
  vanished when the dashboard was viewed. Affected borders reappear with no
  action needed.

- **The component editor shows the connection it's using.** Opening a
  component sometimes displayed no connection even though one was saved;
  closing and reopening fixed it. The editor no longer depends on the loaded
  connection list to know what's selected, so it can't be blanked by a slow
  or failed list fetch — or by having more than 100 connections.

- **The weather display follows the Transparent Panels setting.** It painted
  its own background, so it stayed on an opaque tile while every other
  component went transparent.

- **The component editor's column list shows every column again, not just the
  ones already in use.** On opening a saved component the list rendered only
  the columns that were already ticked — the unticked ones had no row at all,
  so a column you hadn't already added could not be discovered or added
  without knowing to press **Fetch Data** first. A 10-column result set showed
  3 rows and no way to reach the other 7.

  The cause was a seed that populated the column list from the component's
  *saved* references rather than the query's real schema. That seed is gone:
  the list is now either empty (with its "run the query" prompt) or complete,
  never a subset that looks complete. Saved selections still render in the
  x/y/series dropdowns before a fetch, as they did before.

- **A dashboard no longer renders at a fraction of its size.** One adornment
  with corrupt stored geometry collapsed the grid to a fixed fallback size,
  leaving a large empty band and pushing the outermost panels off the canvas.
  Affected dashboards render correctly again with no action needed.

- **Border lines no longer paint across the panel.** A border grew *inward*
  from the panel edge, so the wider the line the more of the chart it
  covered. Lines now sit in the gutter between panels at every width, and a
  new border defaults to red rather than the blue that made it almost
  indistinguishable from the editor's own panel outlines.

- **Border line weight is even under "fit to screen" (stretch).** Stretch
  scales the canvas by a different factor on each axis, which rendered the
  top and bottom of a border visibly thinner than its sides. Lines are now
  corrected per axis while keeping their share of the gap between panels, so
  two adjacent borders still show a gap between them.

- **A border with corrupt stored geometry can no longer become permanently
  stuck.** Such a border ignored every drag while the cursor insisted it
  should be moving; affected borders are repaired on load, and the bad
  values are rejected at the source.

- **Resize edges are grabbable on single-cell panels.** The grips reserved
  more space for the corner and the hover header than a 1-cell panel has, so
  the side edges were effectively unreachable.

  While <kbd>Shift</kbd> is held, every panel the border would end up
  crossing is outlined, so you can see what a click takes in before
  committing. A border is always a rectangle, so extending it to reach one
  panel can sweep in another sitting between them — that's expected, and the
  preview is there to make it visible rather than surprising.

## [0.47.0] — 2026-07-26

### Added

- **Dashboard borders — draw grouping boxes around related panels.** A new
  **Borders** button in the edit toolbar enters *adornment mode*: panels
  dim and every click draws, selects, moves, or resizes a border. Drag out
  a rectangle the same way you draw a panel; with one selected, a style bar
  appears in the toolbar for color (the same swatch picker the value
  chart's color rules use), line width, and solid / dashed / dotted.
  <kbd>Delete</kbd> removes the selected border, <kbd>Esc</kbd> deselects.

  Borders hug the panels they surround and draw *outward* into the 4 px
  gap between panels, so a box never covers any content. Widths are 1–4 px;
  because the line grows outward rather than centering on the gutter, **two
  adjacent boxes can each use 2 px and meet exactly without overlapping**.
  A newly drawn border reuses the last style picked, so a set of matching
  boxes takes one style choice, not one per box.

  Borders are stored in their own `adornments` array on the dashboard —
  not as panels — so they carry no component, no data, and never affect
  panel counts, component-usage lookups, or export dependency walks. They
  render above panel bodies deliberately: a panel moved onto a border
  visibly crosses the line rather than silently hiding a segment of it.

- **Weather display — small / medium / large layout variants.** A new
  **Size** option lets the weather display fit a short wide tile instead
  of only a full forecast panel. **Small** shows the icon, temperature,
  and conditions; **medium** adds a detail grid and sun times; **large**
  (the default, and the existing behavior) adds hourly and 5-day
  forecasts. The minimum panel size for weather drops from 14×12 to 7×3
  so the small variant can actually be placed — minimums are keyed by
  subtype, so size up by hand for medium and large.

- **`value` chart type — single-value tiles now display text as well as
  numbers.** The chart type formerly called **Number** is now **Value**,
  and its value may be a string: a status readout (`ONLINE`, `degraded`),
  a device state, or a name renders as-is at the tile's font size. No
  custom code is needed for text. Numeric values behave exactly as
  before.

- **Value chart: type-aware options + text case.** A **Value type**
  control (Auto / Number / Text) sits above the Value options and
  decides which of them apply. **Auto** detects the type from the data
  and is correct nearly always; the explicit settings are the override
  for when detection can't work — an empty sample, a mixed column, or a
  live stream that hasn't produced a record yet — so an author is never
  locked out of a setting by a bad or missing sample.

  Numeric values keep the full row (Format, Value size, Decimal places,
  Unit suffix). Text values get **Text case** — As-is, ALL CAPS,
  lowercase, Capitalize First Letter, or Title Case — plus Value size.
  Decimal places and Unit suffix are not shown for text, because
  neither applies to a string. Text case is display-only; the source
  data is unchanged. Both new options (`valueType`, `valueTextCase`)
  are exposed to the AI surfaces alongside the rest of the chart
  options.

  Note that Auto treats a numeric *string* (`"42"`) as a number, since
  JSON/MQTT/CSV sources routinely quote numbers; set Value type to
  **Text** when such a value should render verbatim.

- **Value chart: threshold coloring for numbers AND text** (closes #36).
  Numeric tiles get the familiar banded thresholds — each color applies
  from its value upward, so the highest one reached wins, and they can
  be entered in any order.

  Text tiles get **color rules**: an operator (`equals` / `contains`), a
  match string, and a color, with no cap on how many you add. Matching
  ignores case, and rules are evaluated top-down so the first match
  wins — which lets a specific `equals` rule sit above a broad
  `contains` catch-all. Rows can be reordered, since the order is the
  logic. Both are exposed to the AI surfaces (`valueThresholds`,
  `valueTextThresholds`).

### Fixed

- **Threshold color picker no longer opens the OS color wheel.** The
  bare `<input type="color">` offered every color in the spectrum and
  suggested none, so picking "danger" meant knowing the brand hex, and
  two charts rarely ended up the same red. Threshold rows now show a
  palette of Carbon tokens — the alert ramp (danger / caution / warning
  / ok / info) for numeric, that ramp plus the chart line colors for
  text states that aren't severities. The native picker remains as a
  secondary well for cases a palette can't cover. Adds Carbon
  `orange40` as the caution step.

- **The component picker shows each component's name, not its title.**
  The picker selects by identity, and `name` is the unique
  `(namespace, name)` identifier — titles are display labels for the
  rendered panel and are frequently duplicated across components, so
  two different components could appear identical in the list.

### Changed

- **The `number` chart type is retired and replaced by `value`.** The
  picker offers **Value** in its place, and the stored chart option keys
  were renamed to match (`numberFormat` → `valueFormat`,
  `numberDateFormat` → `valueDateFormat`, `numberDecimals` →
  `valueDecimals`, `numberUnit` → `valueUnit`, `numberSize` →
  `valueSize`), as was the admin setting **Default Number Chart Value
  Size** → **Default Value Chart Size** (`default_numeric_chart_number_size`
  → `default_value_chart_size`).

  **Existing components migrate automatically on server start**, saved
  component versions included, and the admin setting carries its
  configured value across. Nothing to do on upgrade. Old dashboard
  export bundles are normalized to the new shape when imported, and both
  AI surfaces still accept the retired `number` type and `number*` option
  keys from an older caller, translating them to the current names rather
  than dropping them.

  Custom-code components are unaffected: `NumberTile` remains available
  in the custom-code scope as a permanent alias of the new `ValueTile`,
  so components written against it keep working.

## [0.46.0] — 2026-07-24

### Added

- **Per-edge panel resize.** Design-mode panels gain single-axis edge
  grips (top / bottom change height, left / right change width) beside
  the existing bottom-right corner grip. The near edge moves with the
  opposite edge anchored, and the resize cursor is held for the whole
  drag so it doesn't flip to the move cursor mid-resize.
- **Bar chart orientation + bar width.** Two new bar Chart Options:
  **Orientation** (vertical / horizontal — horizontal swaps the axes so
  bars run left-to-right, with threshold lines, color segments, and the
  zoom slider following their axes; dual-Y-axis bars stay vertical) and
  **Bar width (%)** (each bar's width as a percent of its category
  slot; blank keeps automatic sizing, which could read as very thin
  bars in wide panels with few categories). Horizontal bars force every
  category label (no silent thinning) and coalesce blank-category rows
  into one `BLANK` slot. Exposed to both AI agents via the shared
  chart-options schema (`barOrientation`, `barWidthPct`).

- **Per-column value formats in Data Table.** The Data Table Columns
  editor gains a per-column **Format** select — Compact (SI: 127.0G,
  same abbreviation as number tiles and chart axes), Duration (2d 3h),
  Duration clock (HH:MM:SS), Plain — persisted as
  `data_mapping.column_formats` and applied in both the panel grid and
  the fullscreen data grid.

- **ts-store "Current State (latest per series)" query type** (#202,
  first slice). The component editor's ts-store query section gains a
  **Current State (latest per series)** query type backed by ts-store
  v0.19.0 `latest_by`: one request returns the single newest record for
  each distinct value of a field (e.g. every container's latest CPU/mem
  row) — the clean replacement for step+group_by workarounds, and a
  natural fit for Data View "current status" tables. The adapter routes
  it to `/data/newest`, suppresses `step`/`group_by` (ts-store rejects
  the combination), carries a relative time-range as a `since` scan
  bound, and leaves `limit` to ts-store's 1000-group default unless set.
  AI guidance (Assistant + MCP, via the shared connection guidance)
  documents the new shape.

### Fixed

- **Weather (and other topic-scoped MQTT panels) starved on the
  multiplex pipe.** A topic-set change on a shared connection is sent
  to the multiplex server as remove+add of the same key in one delta —
  but the client's delta queue let the add supersede the queued remove,
  and the server treats a duplicate-key add as an idempotent no-op, so
  the broker filter froze on the FIRST subscriber's topics. A weather
  panel joining after the viewer's `dashboard/cmd` listener stayed
  "Waiting for weather data..." forever (connected pipe, no matching
  topics). The queue now coalesces remove-then-add into a re-add that
  rides in both arrays of the one POST. Affected any panel sharing a
  connection with topic-scoped subscribers (weather, frigate alerts,
  tile controls); regression from the v0.45.0 stream multiplex (#187).

- **Data Table cells no longer misread large numbers as dates.** Cell
  formatting flipped any number inside the epoch window into a
  timestamp — a 2 GiB `mem.limit` byte count rendered as a 2038 date.
  Tabular renderers (Data Table, fullscreen grid, editor preview,
  number-tile auto format) now render a number as time only when the
  column NAME is time-ish (or the value is an ISO date string); chart
  x-axes keep the permissive detection since the author explicitly
  picked the axis column.
- **Data Table column reorder is visible again.** The Columns editor's
  ↕ arrows changed the real table order but the editor rows never
  moved (a leftover of the v0.44 click-stealing fix), so the arrows'
  disabled states appeared wrong and moves felt lost. Rows now swap on
  screen exactly as the order changes; visibility toggles still never
  move rows, re-checking a hidden column no longer resets the custom
  order, and Show all adopts the on-screen order.
- **API charts with a series column no longer 400 against strict
  upstreams** (#208). The v0.45.0 per-series downsampling change made
  the server derive a `group_by` param from `data_mapping.series` for
  every component; the API adapter forwarded it (and other
  dashboard-internal params like `range` / `dashboard_variable`) onto
  the upstream URL, and strict APIs — Proxmox's
  `400 Parameter verification failed.` — rejected the request. Reserved
  runtime params are now stripped before the URL is built;
  author-supplied params still pass through.
- **Stale AI guidance claimed ts-store aggregation "must be
  client-side."** The shared ts-store connection guidance now explains
  that the connector forwards server-side `step` downsampling (per-series
  via `group_by` from `data_mapping.series`) automatically under the
  viewer range picker — the agent no longer steers users toward
  client-side re-aggregation, and the previously undocumented `group_by`
  forwarding is described.

## [0.45.0] — 2026-07-24

### Added

- **About box reworked for attribution.** The About dialog now leads
  with project attribution — name, repo link, version (`x.y.z · build
  N`), the verbatim copyright, and the Apache-2.0 license link — plus a
  Third-party components list (Carbon, AG Grid, Meteocons) and links to
  `NOTICE` / `THIRD_PARTY_LICENSES`. The diagnostic table (server/client
  version, auth, user, Electron, Copy-all) moved behind a **More info**
  toggle.
- **`NOTICE` file** (Apache-2.0 §4(d)). Names the project + copyright and
  requires redistributions/derivatives to reproduce the attribution
  notices — in source, docs, or an About-style display — so a fork
  carries the attribution forward.

- **Duplicate a dashboard from the list.** Design Mode → Dashboards now
  has a **Duplicate** action (in both the tile and list views) that
  deep-copies a dashboard under a `<name> (copy)` name in the same
  namespace — panels, settings, and tags carried over, components shared
  (not cloned). Duplicating again auto-increments the name (`(copy 2)`,
  `(copy 3)`, …) so it never collides.

### Changed

- The application header now reads **Outpost** (was "TRV Outpost").

### Fixed

- **Editor zoom-to-fit works on dashboards scaled above 100%.** The
  zoom-to-fit button measured the design canvas without the dashboard's
  build/display scale, so on a dashboard with `scale_percent > 100` (the
  "everything bigger" zoom) it under-measured the actually-rendered
  canvas and left it overflowing the editor viewport. Zoom-to-fit now
  accounts for the scale factor and shrinks to fit at any scale. No
  change for normal (100%) dashboards.

- **Dataview column editor no longer "steals" clicks.** In the Chart
  Editor's Columns list, unchecking a column instantly moved its row to
  the bottom (hidden columns rendered last), so the rows below shifted up
  under the cursor and the next click landed on the wrong column. The
  editor list now renders in a fixed order and a checkbox toggles in
  place — rows never relocate on a visibility change. (The reorder arrows
  still set the table's column order.)

## [0.44.0] — 2026-07-24

### Fixed

- **Left/right legend no longer touches the plot (or the y-axis).** The
  new side-legend width control reserved exactly the legend's width, so
  the legend butted straight against the plot — and on a *left* legend
  the wrapped label text overlapped the y-axis tick numbers. There's now
  a gutter between the legend column and the plot, and a left legend
  additionally reserves room for the y-axis labels (which live in the
  same margin). Also raised the auto-fit cap so common series names
  (e.g. `services-zigbee2mqtt-1`) sit on one line instead of wrapping.

- **Pivoted ts-store charts keep all their series under a time-range
  step.** A line chart pivoted by a series column (e.g. one line per
  `container`) collapsed to a **single line** whenever the dashboard
  range carried a downsampling **step** — ts-store's `step`/`agg_window`
  averaged across every series into one value per time bucket. ts-store
  v0.18.0 adds a `group_by` parameter that partitions the downsampling
  per series; the connector now forwards the pivot's series column as
  `group_by` (derived server-side from `data_mapping.series`) on both
  the range and raw-DSL query paths, so each series downsamples
  independently. Also fixes a latent connector bug where the raw-DSL
  paths (`newest`/`since:`/`range:`) dropped a caller-supplied `step`.
  Requires ts-store **v0.18.0+**. (A >1000-distinct-series request is
  surfaced as a real error from ts-store, not a silent empty result.)
  This now also covers **streaming** ts-store charts: the client-built
  streaming backfill (`/connections/:id/query`) forwards the pivot's
  series column as `group_by` too — previously only the polling
  (`/components/:id/data`) path did, so a live-streaming pivot chart
  still collapsed to one line under a step.

### Added

- **Legend width control for left/right legends** (line / area / bar).
  A side-positioned legend previously reserved a flat ~135px regardless
  of label length — too wide for short names, too narrow for long ones
  (clipping labels like `dashboard-mongodb-1`, whose distinguishing part
  is the suffix). The legend column now sizes to its labels: a new
  **Legend width** control offers **Auto** (default — fits the longest
  label, capped so it can't overrun the plot; longer labels wrap) and
  **Manual** (pin an exact **Width** in px plus a **Long labels** choice
  of **Wrap** or **Truncate**). Existing charts default to Auto, so they
  simply get correctly-sized legends with no config change. The controls
  only appear when the legend is positioned Left or Right.

### Fixed

- **Dashboard time range no longer breaks API-backed panels.** A
  dashboard with a time-range variable applied the range to *every*
  panel, including charts reading from non-time **API** connections
  (e.g. Proxmox), which rejected the unexpected time parameters with
  `400 Parameter verification failed`. The range is now withheld from
  connection types that can't scope a time window — it applies only to
  `sql` / `edgelake` / `tsstore` / `prometheus`. The gate uses the
  resolved *connection* type, not the (documentary, sometimes stale)
  `query_config.type`. A proper time-range design for API connections
  is future work.

- **Number tiles now abbreviate large values with SI suffixes,
  matching charts.** A number tile set to the "Compact" format showed
  billions as **B** (e.g. `10.3B`) while line/gauge/scatter charts
  showed the same magnitude as SI **G** (e.g. `10.3G`, the `#159` SI
  helper). The tile's compact formatter now uses the same SI table
  (T/G/M/k), so a value reads identically wherever it appears. The
  format's dropdown label is updated to "Compact SI (1.2M, 3.4G)".

- **Large streaming dashboards no longer deadlock on plain HTTP.**
  Dashboards streaming from more than ~5 connections at once could
  leave many panels stuck on "Loading…" forever when viewed over
  `http://` — the browser's 6-per-origin HTTP/1.1 connection limit was
  exhausted by one SSE connection per data connection, starving every
  remaining request (tile queries, chart backfills). All of a browser
  tab's live streams now share a **single multiplexed SSE connection**
  (`GET /api/streams/multiplex`, with subscriptions mutated over a
  companion `POST /streams/multiplex/:sid/subs`), so the number of held
  connections no longer scales with the number of streaming panels.
  **Both raw and time-bucketed (aggregated) chart streams** ride the one
  pipe; aggregated charts with matching bucket settings additionally
  share a single server-side aggregator over that shared transport. The
  per-connection `GET /api/connections/:id/stream` and
  `POST /api/connections/:id/stream/aggregated` endpoints are retained
  as fallbacks. (Issue #187 — stage 1 raw + stage 2 aggregated.)

### Changed

- **CI moved to a feature-branch + pull-request flow.** `main` is
  branch-protected; every PR runs client lint + chart-spec + build,
  Go build + vet, Go tests, and an API-docs-in-sync check before it can
  merge. The container-publish release workflow is unchanged.

### Internal

- `go vet` (now a required CI gate) surfaced a pre-existing lock-copy in
  the bidirectional WebSocket adapter; the base adapter is now embedded
  by pointer so its mutex is never copied.

## [0.43.1] — 2026-07-23

### Fixed

- **Tag filter items are selectable again on the list pages.** Every
  list page mounts several tag filters at once (toolbar + hidden
  picker/filter modals) and all shared one default DOM id; Carbon's
  FilterableMultiSelect resolves internal elements by id, so clicks
  landed on a hidden instance and selected nothing (broken since the
  June 6 switch to the searchable dropdown, build 1835). Each filter
  instance now gets a unique auto-generated id.

## [0.43.0] — 2026-07-21

### Added

- **`analyze_dataset` AI tool** on the Dashboard Assistant and MCP
  (one shared toolops implementation, #183 + the shipped half of #68).
  The server fetches up to 50,000 rows from a connection and runs the
  statistics in Go, returning a compact summary the model interprets —
  no more pulling raw rows into the conversation to answer "anything
  weird in my power data?". Four canned analyses:
  - `summary` — per-column count/nulls/distinct/mean/stddev/min/max/
    last, percentiles, histogram; optional `group_by` per-group stats
    and a `time_range` readout.
  - `anomaly` — rolling z-score outlier windows (IQR fallback for
    small n; flat-signal spikes still flag).
  - `correlation` — Pearson between two columns, optional lag scan.
  - `trend` — regression slope + R², hour-of-day / day-of-week means.
- **`internal/stats` package** — pure, golden-value-tested numeric
  routines (percentiles, Pearson, linear regression, rolling
  z-scores, cell/timestamp coercion) reusable by future features.

### Security / behavior notes

- Analyses are read-only and run through the same trusted-query path
  as `query_connection` — the write/DDL verb guard and connection
  access rules apply unchanged.
- Tool descriptions steer agents to push plain aggregation into the
  query on SQL/EdgeLake connections and to bound SQL with a LIMIT /
  time window: the row cap trims after fetch (adapter-level fetch
  caps tracked as #185).

## [0.42.0] — 2026-07-20

### Added

- **Y-axis label for line/bar/area charts.** New field after the Dual
  Y-axis toggle, rendered vertically along the axis (scatter's
  convention, now universal). Single-axis mode only — dual-axis charts
  deliberately render no axis labels (the legend and the left/right
  axis colors identify each side).
- **Series terminology in the Y-axis section.** The columns list is now
  "Series"; each entry's label is a "Series label" (names the value-set
  in the legend, falls back to the column name). Helper text adapts to
  dual-axis mode (In-stack isn't advertised where it's hidden).
- **Chart-spec `derived_fields`.** Specs can declare editor-computed
  visibleWhen predicates (e.g. `any_accumulator`), fixing the spec
  validation error thrown on every dev load.

### Changed

- **ts-store record-limit defaults**: regular charts default to 1000
  records (was 100); gauge/number default to 1 (they render one value).
  Existing over-fetching gauge/number records (newest/oldest queries)
  are capped to 1 by migration `gauge_number_limit_one_v1`.
- **`y_axis_label` now means "axis label" everywhere.** The old save
  path mirrored the first series label into it; the mirror is removed
  (editor + AI executor) and migration `strip_y_axis_label_mirror_v1`
  cleans the stored copies. AI tool schemas updated to the same split.

### Fixed

- **Legacy client-side filters are visible again.** Components saved
  before the SQL-gating change (2026-05-27) could carry filters that
  still applied at render but no longer appeared in the editor. The
  Filters section now surfaces whenever saved filters exist, with a
  note explaining the way out (delete them or move into SQL WHERE).
- **MCP server identifies as TRV Outpost** in its handshake and
  instructions, so MCP clients connect the word "Outpost" to these
  tools. Live MCP sessions must reconnect to pick it up.
- **API docs accuracy sweep (#179)**: namespace-403s documented across
  16 handlers, 18 missing endpoint descriptions added, stream
  subscribe failures corrected to the real 422/503, frigate failure
  codes filled in, MCP paths removed from swagger (they rendered under
  the nonexistent `/api` prefix).

## [0.41.3] — 2026-07-19

### Fixed

- **Home-screen icon shows the logo instead of a letter tile on iOS.**
  The PWA icons were encoded as 16-bit-per-channel PNGs (a side effect
  of the SVG compose), which iOS rejects for apple-touch-icons — Safari
  fell back to a monogram. Re-encoded as standard 8-bit PNGs and added
  the `sizes` attribute to the icon link.

## [0.41.2] — 2026-07-19

### Added

- **Installable web app (Add to Home Screen).** The app now ships a
  web-app manifest (`display: standalone`) with proper icons, so a
  phone can run it from its own home-screen icon with **no browser UI
  at all** — the supported route to a truly fullscreen dashboard on
  iPhone, where Safari has no element-fullscreen API (v0.41.1's native
  fullscreen works on Android and iPad; iPhone needs the home-screen
  launch). iPhone/iPad: Share → Add to Home Screen. Android: the
  Install prompt or ⋮ → Add to Home screen. Documented in the README
  and the user manual's mobile page.

## [0.41.1] — 2026-07-19

### Fixed

- **Mobile view: display and text panels no longer vanish.** A CSS
  size-containment rule on every mobile row made row height independent
  of content, so display panels (frigate cameras/alerts, weather) —
  which had no explicit height rule — collapsed to zero height and
  silently disappeared, and text panels were pinned to a sliver.
  Containment now applies only where it's needed (the number tile's
  container-relative font); displays get a proper chart-sized box.
- **Mobile fullscreen now hides the browser chrome.** Tapping
  fullscreen requests native browser fullscreen alongside the overlay —
  Safari's URL/tab bars (iPhone, Safari 16.4+) and Android's URL/status
  bars get out of the way, with safe-area padding for the notch/home
  indicator and a clean fallback to the plain overlay on older
  browsers. System exits (swipe-down, Android back) close the overlay
  in lockstep.
- **Missing connections return 404 again (and the API docs stopped
  advertising dead routes).** The connection handler still carried the
  retired "datasource" wording: requesting a missing connection fell
  through to 400 instead of 404 on eleven endpoints (get, update,
  query, schema, health, EdgeLake/Prometheus discovery), and Swagger +
  the generated Postman collection documented 12 dead
  `/api/datasources/*` paths while the live `/api/connections/*` routes
  were absent. All renamed, regenerated, and consistent.

## [0.41.0] — 2026-07-19

### Added

- **Mobile view for dashboards (#170).** On a phone-sized viewport the
  dashboard viewer switches to a view-only **mobile layout**: instead of
  shrinking the whole desktop grid to fit (illegible), it stacks every
  panel full-width in a single scrolling column, ordered top-to-bottom
  then left-to-right. Any existing dashboard is readable on mobile with
  no re-authoring, and streaming charts keep their live subscriptions
  (the mobile viewer reuses the same panel-render leaf as the desktop
  grid). Tap any chart for an **edge-to-edge fullscreen** view (rotate
  to landscape for wide charts; × or Escape to exit) — streaming stays
  live in fullscreen too. The header sheds its authoring/admin controls
  on mobile, leaving notifications and the account menu. On the
  dashboard picker, the filter/sort controls collapse behind a
  **Filters** toggle so tiles aren't buried under a tall toolbar. A
  **Variables** toggle in the mobile viewer's title bar opens the
  dashboard's connection-swap / filter / range pickers (the same controls
  as desktop, extracted into shared components). Same URL as desktop —
  the layout switches on viewport width (≤950px, so larger phones in
  landscape get mobile), and the mobile page is code-split so desktop
  sessions never load it. Phase 1 — no per-dashboard mobile layout
  authoring or on-phone editing yet.

- **Time-range control works end to end on ts-store charts (#171, #162).**
  The dashboard **range variable** now actually drives ts-store panels on
  both transports. Polled (`rest`) charts re-query to the picked window
  (#171); **streaming** charts re-backfill their history to the window and
  hold that span as live records append, instead of silently ignoring the
  picker (#162). A **step** dropdown appears for connection types that
  downsample server-side (ts-store, Prometheus), with offered presets sized
  to the chosen window and a server-side point budget so a wide window at a
  fine step can't overload the source. An **absolute** (from/to) range
  switches streaming panels to a **static historical view** — no live
  appends into a closed past window — and live resumes when the range goes
  back to a relative preset or clears. Supporting behavior: the range
  picker hides when no panel on the board actually consumes it;
  instantaneous tiles (gauge/number/pie) keep showing the latest value
  rather than being hijacked into a historical query; series charts on a
  range dashboard refresh at a step-aware cadence; superseded fetches are
  cancelled so rapid range switches (24h → 6h) land on the final selection
  without hanging.

### Changed

- **Number-chart value font default is now 56 px** (was 120). New number
  tiles start at a size that fits a typical small tile; saved charts that
  stored an explicit size are unaffected. The deployment-wide default
  remains editable at Manage → Settings
  (`default_numeric_chart_number_size`) — existing deployments keep their
  stored value.
- **X-axis timestamp format defaults to auto everywhere** — charts pick
  time-only vs date+time from the data's actual span instead of a fixed
  format.

### Fixed

- **Export bundles now carry connection-swap targets (#176).** A dashboard
  with a connection-swap variable exported only the components' own
  connections — the swap candidates (discovered by tag at view time) were
  never bundled, so the dropdown arrived empty on import. Export now
  discovers each swap variable's targets and bundles them as soft
  dependencies (missing/ungranted targets become a preview warning instead
  of blocking the export). Connection-alt (component-swap override)
  components are also now visible to dependency tracking — dashboard list
  filters, component-usage views, and usage counts include them.
- **Streaming panels no longer mix two connections' data after a
  connection-swap restore.** When a panel mounted before the saved swap
  selection finished restoring, the design-time connection's in-flight
  backfill could resolve late, append its rows onto the already-repointed
  panel (a second overlapping time span on the x-axis), and then subscribe
  a never-cleaned-up live stream from the old connection. Each streaming
  effect run now carries its own cancellation flag, so a superseded
  backfill is dropped and never connects. Most visible on the mobile
  viewer, where every viewport-mode switch re-ran the race.
- Data tables keep one timestamp format across a day boundary instead of
  mixing time-only and date+time rows (also applies to CSV/JSON downloads,
  which now emit ISO 8601 timestamps).
- Firefox no longer shows spurious "Data Error" panels or reconnect loops
  when a streaming fetch is deliberately aborted (Firefox names aborts
  differently than Chrome; the abort detection now covers both).
- The viewer back-button tooltip no longer clips off the left viewport
  edge.

## [0.40.0] — 2026-07-15

### Added

- **Per-user namespace authorization (#4).** Namespaces become an access
  boundary, not just an organizational one. A user can be restricted to
  specific namespaces (Manage → Users → the new **Namespaces** tab); they
  then see only that content and can never reach data through a connection
  they weren't granted. Two orthogonal planes: the `manage` capability's
  ADMIN plane (user CRUD, namespace CRUD, grant assignment) stays
  namespace-blind, so any manager can grant any namespace to anyone —
  what a manager can *see* is still governed by their own grants.
  Grants resolve per request through a 30s TTL/LRU cache rather than
  riding the JWT, so a grant change applies immediately instead of after
  the token TTL. **Existing users are unaffected and no migration is
  needed** — an absent grant field means unrestricted.
- Ungranted cross-references are redacted server-side to an opaque
  "Unauthorized" placeholder (id, name, and namespace all stripped) across
  dashboard/component/connection lists and the resource navigator. A
  dashboard with an ungranted dependency still mounts; only the affected
  panels render an error panel, and lists badge those dashboards up front.
- Namespace management moved from a modal to a page (`/manage/namespaces/:id`)
  listing everyone who can see the namespace — explicitly granted users and
  unrestricted ones alike. The namespace list is now click-row-to-edit.
- `GET /api/namespaces/:id/users` (manage-gated) and `?scope=all` on the
  namespace list for admin surfaces.
- **View-mode dashboards page now paginates server-side (#114)**, on the same
  path Design mode has used since #21 — search, namespace, tag, and connection
  filters run server-side instead of loading every dashboard into the browser.
  Adds a lightweight `ids_only` nav projection.
- EdgeLake terminal destination now defaults to network fan-out.

### Fixed

- **EdgeLake query errors surfaced instead of vanishing (#28).** Adapter
  failures returned HTTP 200 with an error body that the client dropped, so
  panels rendered blank with no explanation.
- **EdgeLake distributed queries default on (#28)** — queries were failing with
  an unhelpful "failed to determine destination node" because network routing
  defaulted off.
- EdgeLake terminal parses relayed multi-block payloads into the JSON tree (#161).
- ts-store alerts respected no namespace boundary — the bell returned every
  alert in every namespace, including the raw upstream payload from the firing
  connection. Now grant-filtered on both the list and the live SSE push.
- `/api/stats` returned connection names across every namespace.
- The viewer's prev/next dashboard list silently truncated at 20 dashboards.
- View-mode pagination footer pins to the bottom of the display rather than the
  end of the scrolled content.

## [0.39.3] — 2026-07-09

### Fixed

- **ts-store WebSocket dials no longer put the API key in the URL (#160).**
  The next ts-store release makes auth header-only everywhere except
  `/ws/write` (query credentials leak into proxy/access logs). The two
  adapter WS dial sites now send `X-API-Key` as a handshake header. Audit
  confirmed every other call site (REST paths, alerts service, streaming
  backfill) was already header-only, and nothing uses `admin_key`.

### Removed

- **Dead ts-store `/ws/read` streaming code (#160).** ts-store removed the
  `/ws/read` endpoint (v0.14.x), and live ts-store streaming runs through the
  streaming manager (REST backfill + push) — the adapter WS dial paths were
  unreachable. Both `Stream()` methods are now not-supported error stubs and
  the WS machinery is deleted (−423 lines). No behavior change for ts-store
  charts, streaming or otherwise.

## [0.39.2] — 2026-07-09

### Added

- **Assistant daily budget: graceful overage band (#58).** The per-user daily
  token budget was enforced before every internal API call, so a user near the
  cap could be hard-stopped mid-turn. Enforcement is now a turn-start gate with
  a configurable grace band: under the cap is normal; between the cap and
  cap + grace% new turns are still allowed and the chat panel shows a
  persistent over-budget notice under the composer; past the grace band new
  turns are refused. An in-flight turn always finishes — mid-turn calls never
  re-check the daily cap. New admin setting
  `assistant.daily_budget_overage_pct` (default 10, read at server boot);
  per-user budget overrides compose with the percentage.

### Fixed

- **Gauge center value follows the 3-significant-digit SI rule (#159).** The
  gauge center value was the last number surface on its own formatting,
  showing 44.69 and 1,019.46 next to charts reading 44.7 and 1.02k. With SI on
  and gauge Decimals at "auto" it now formats at 3 significant digits; an
  explicit Decimals setting still wins, and SI off restores the locale format.

## [0.39.1] — 2026-07-08

### Changed

- **Large numbers abbreviate with SI prefixes (#159).** Chart axis ticks,
  gauge dial labels, data labels, and tooltip values now render large numbers
  with SI prefixes at 3 significant digits (14,340,393,939 → 14.3G); all
  labels on one axis share the prefix chosen from that axis's largest value.
  Sub-1k tooltip/data-label values also round to 3 significant digits
  (43.96111111111125 → 44) unless an explicit tooltip Decimals is set. On by
  default for all charts; a new "Abbreviate large values (SI)" toggle in Chart
  Options opts out per component. Data tables, CSV downloads, and number-tile
  formats are unchanged.

### Fixed

- **iPad viewport sizing (#138).** Pages no longer overflow the bottom edge on
  iPad/mobile browsers — full-height layouts now use `dvh` (visible-viewport)
  sizing with the old `vh` fallback. In fullscreen, the dashboard name starts
  clear of iPadOS Safari's system exit pill (reserved left gutter on touch
  devices; desktop unchanged).

## [0.39.0] — 2026-07-07

### Added

- **Custom Headers for WebSocket/TCP connections (#132).** The connection
  editor now exposes a Custom Headers editor on the socket branch — key/value
  rows with add/remove, a masked input for auth-header values (Authorization,
  X-API-Key, Cookie, …), and an "Add Authorization (Bearer)" shortcut. So a
  WebSocket connection can authenticate against an auth-gated endpoint without
  putting the token in the URL query string. The model and adapter already
  supported handshake headers; this is the missing UI.
- **Scatter chart editor controls.** The scatter editor gained the applicable
  line-chart controls it was missing: **Timestamp format** (x-axis format
  override), **X-axis label angle** (rotate long timestamp labels), and **Data
  labels** (show the y-value at each point).

### Fixed

- **Scatter timestamp x-axis.** Scatter ignored the x-axis format and rendered
  timestamp columns as raw epoch numbers. It now formats a timestamp x-axis as
  times, with a span-aware "auto" that picks second-granularity for short
  windows.
- **Scatter value axes anchored at 0.** ECharts value axes include 0 by
  default, which crammed epoch-second timestamp data (~1.78e9) against the
  right edge and made a tight window look like a multi-hour axis. Both axes now
  fit the data range (unless a manual range is set).
- **ts-store push stream timestamp scale.** Push-aggregated ts-store streams
  leaked millisecond timestamps while the REST backfill emitted seconds, so a
  scatter (value-axis) chart mixed scales and spread one window's data across a
  bogus range. The stream now emits seconds consistently, matching every other
  producer.
- **Component AI agent model.** The in-editor Component agent used a hardcoded
  model ID that Anthropic retired (404 on every request). It now resolves the
  model from the `assistant.model` admin setting, same as the Dashboard
  Assistant.

## [0.38.2] — 2026-07-06

### Fixed

- **Standard components with a connection-defined query no longer error under
  execute-by-reference (#23 regression).** The by-reference endpoint rejected
  any component whose stored `query_config.raw` was empty with "component has
  no stored query". But an empty raw is valid for connection types where the
  connection itself defines the query — an API connection's URL *is* the
  endpoint (e.g. `/api/stats/goroutines`), a streaming ts-store connection's
  transport is the source. Such components (e.g. a dataview on an API
  connection) showed a "Data Error" banner in view mode. The endpoint now only
  rejects a genuinely missing query config; an empty-but-typed query passes
  through and the adapter interprets it. Broader than the v0.38.1 custom-code
  fix — this covers standard/spec-driven charts on connection-defined-query
  connections too.

## [0.38.1] — 2026-07-06

### Fixed

- **Custom-code components no longer error under execute-by-reference (#23
  regression).** Custom-code components fetch their own data via `useData()`
  calls inside their code and leave `query_config.raw` empty. In view mode the
  loader still routed its own (empty) query through the new by-reference
  endpoint, which rejected it with "component has no stored query" — surfaced
  as a "Data Error" banner. Custom-code components now stay on the raw fetch
  path; standard charts keep using execute-by-reference.
- **Editor clears a stale raw query on a connection TYPE change.** Switching a
  component's connection to a different type (e.g. tsstore → API) left the old
  dialect-specific query in place, which could silently corrupt the new
  connection's request (a leftover tsstore `since:1h` glued onto an API URL as
  `?…=true/since:1h`, dropping fields from the response). The query now resets
  when the connection type changes; re-selecting the same or same-type
  connection keeps it.
- **Save guard against dropping a chart's data binding.** Saving a chart that
  has data-mapping configured but no connection selected would silently write
  the connection, query, and mapping as null. The editor now blocks that save
  with a message to re-select the connection; a genuinely blank new chart still
  saves as a stub.

### Changed

- **Sorted column/field dropdowns.** The component-editor data-mapping column
  dropdowns (x/y/series/filter/aggregation/time-bucket/sliding-window) and the
  ts-store alert-rule "Available fields" pills now render alphabetically
  instead of in raw schema-discovery order.

## [0.38.0] — 2026-07-06

### Security

- **Execute-by-reference closes the arbitrary-SQL read hole (#23).** In View
  mode the dashboard viewer no longer sends the query body to the server on
  every refresh. Charts now execute *by reference* against a new endpoint
  `POST /api/components/:id/data` — the client sends only runtime values
  (`connection_id`, `dashboard_variable`, `range`) and the server runs the
  component's **stored** query. With no client-supplied SQL at view time, a
  tampering viewer has nothing to inject. The v0.29 verb guard already blocked
  writes/DDL; this closes the remaining arbitrary-*read* path.
- **Raw `/api/connections/:id/query` gated to design/manage.** The raw query
  path (still used by design-mode preview and the query builders) now requires
  design or manage capability for SQL/EdgeLake connections, enforced in the
  service layer. View users receive `403` and use execute-by-reference instead.
  Other connection types are unaffected.
- **MCP bridge gated to design.** `/mcp/*` previously defaulted to view, so a
  view-only API key could reach the `query_connection` tool. The whole MCP
  surface now requires design (mirrors the AI-sessions gate).

### Notes

- No data migration and no model change — components keep their stored query
  config; only *who turns it into a live query* changed. Design-mode preview,
  the AI builder, and streaming backfill are unaffected.

## [0.37.4] — 2026-07-03

### Fixed

- **Resource Navigator: tree and info box agree on component labels** — the
  tree labeled components by title while the info-box usage lists (name-only
  references from the API) showed names, so the same component read as two
  different entities and the two sides didn't line up. The tree now keys off
  the component name to match the usage lists.
- **Component info box shows its Title** — a selected component now surfaces a
  Title row (the human-facing title) and drops the redundant Name row (that's
  the header). Usage-list entries annotate the title as `name { title: "…" }`.
- **Connection "used by" grouped by dashboard** — selecting a connection groups
  its components under the dashboard(s) they appear on (sorted, dashboard icon
  per group, header renamed "Used by dashboard / component") instead of a flat
  context-free list. Components used on no dashboard fall into "(no dashboard)".

## [0.37.3] — 2026-07-03

### Changed

- **Dashboard Variables modal redesign** — the connection/filter and time-range
  variables coexist, but the old stacked form pushed the time-range one below
  the connection config and ran fields together with no clear separation. It's
  now a content switcher: two equal-width buttons (Connection / Filter, Time
  range), each carrying a live On/Off status pill (green when on) so both
  variables' enabled state stays readable regardless of which panel is shown.
  The switcher is navigation only — each panel keeps its own enable toggle.
  Fields are laid out in a two-column grid with helper text in-slot and the
  modal width capped so it no longer floats in a wide gutter.

### Fixed

- **Number-tile vertical centering** — a titled number tile centered its value
  over the full panel, ignoring the title band, so it read slightly high. It
  now centers between the bottom of the title text and the panel bottom.
- **Custom-code number tiles align with structured ones** — custom component
  code can render a reusable `NumberTile` for any single big-number display
  (distinct counts, derived stats the structured `number` chart can't express);
  it delegates to the same renderer, so alignment, formatting, and theming stay
  identical to a spec-driven number tile and can't drift.
- Corrected the `ConnectionSwapConfig.Tags` API-doc comment: a variable's
  discovery tags are AND-matched (a candidate must carry all of them), not
  OR-matched.

## [0.37.2] — 2026-07-01

### Added

- **ts-store alert links can pass dashboard variables** — an alert rule's
  target-dashboard deep-link now pre-scopes the dashboard to the alert's
  context: pick a connection-swap value and/or a filter/text value in the rule
  editor and the link opens the dashboard already scoped (no manual
  re-selection). Works from both the bell "Open dashboard" action and the
  rules-list "Target dashboard" link. The rule editor presents the connection
  picker exactly like the dashboard viewer's header (schema-compatible
  candidates). Range variables deferred (#125).
- **ts-store alert rules "Create from Existing"** — the rules-list "+ New rule"
  button is now a Create dropdown (Create Rule / From Existing), matching the
  connection/component pattern. "From Existing" prefills the editor with an
  existing rule's values (connection, condition, cooldown, alert type + MQTT
  fields, and the dashboard link + variable pre-scoping), named "<source> copy"
  (#152).

## [0.37.1] — 2026-07-01

### Fixed

- **Disabling a dashboard variable didn't persist** — turning off a
  connection-swap (or filter) variable and saving looked like it took, but
  reloading brought it back. `variables_enabled` / `variables` carried
  `omitempty`, so the cleared `false` / empty array were dropped from the
  partial-settings update and never overwrote the stored values (#149).
- **Data-table author-set column widths were ignored** — a per-column pixel
  width only applied on the first render, then the column snapped back wide.
  Two causes: the content-autosize strategy re-sized every column on each data
  render (clobbering the set width), and a stale per-user drag-resize silently
  won over the author's value. Autosize now skips explicitly-sized columns, and
  an author width change discards a column's stale per-user override so the new
  value shows (#151).
- **Range header effective-step hint** now uses a Carbon tooltip explaining the
  10,000-point cap (why a fine requested step is raised), replacing the bare
  native title.

### Added

- **Connection-swap column-compatibility warning** — when a connection_swap
  variable resolves to a connection missing a panel component's required
  columns (e.g. a journal table pointed at a metrics store), the panel now
  shows a ⚠ badge listing the missing columns instead of silently collapsing.
  Detection only; never blocks a swap. Backed by a new
  `POST /api/dashboards/:id/swap-compatibility` endpoint (#150).
- **Data-table column-editor field labels** — the per-column editor now has a
  header row labelling the fields (Column / Display name / Width (px)), with a
  reorder hint in the Column header, so the "auto"/"rename" placeholders are no
  longer ambiguous (#147).

## [0.37.0] — 2026-06-30

### Added

- **"Create from Existing" for connections** — the connections list "Create"
  button is now a dropdown (Create / From Existing). "From Existing" opens the
  connection picker and clones the chosen connection into a new one, seeding
  name/type/config/tags/namespace. Secrets aren't copied (the frontend never
  receives them) — they're cleared and a toast prompts you to re-enter
  credentials. Nothing is created until you Save, so Cancel leaves no orphan
  (#145).

### Fixed

- **Component "From Existing" overwrote the source** — cloning a component from
  an existing one opened it in the editor but saved over the original instead
  of creating a new component. It now clones into a new record (name suffixed
  " (Copy)"), leaving the source untouched (#144).
- **Custom-code components couldn't change their connection** — the Details tab
  (which holds the connection picker) was dropped in custom-code mode, and the
  "Edit in Connection tab" button was dead. The tab is now always available;
  its data-mapping subsections still self-hide in custom-code mode (#143).
- **Connection picker search wouldn't accept input** inside the component
  editor modal — the outer modal's focus trap stole focus from the nested,
  portaled picker. Nested modals are now exempted from the focus wrap.
- **Dashboard thumbnails had a black gutter** — auto-thumbnail-on-save captured
  the full design-canvas budget (fired while still in edit mode) and filled the
  extra space with black. It now captures tight to the panel bounding box, so
  the thumbnail matches the stretch-mode framing (#146).
- **"Create from Existing" toast fired twice** — the clone seed ran twice under
  React StrictMode; it's now guarded to run once (#145).
- **Variable ("var") indicator tooltip clipped** at the viewport edge on tiles
  near the left edge — added `autoAlign` so Carbon repositions it.

## [0.36.1] — 2026-06-29

### Fixed

- **Resource navigator tag filter showed tags from all entity types** — the
  tag-filter dropdown in the hierarchical resource navigator listed tags from
  every entity instead of just the current root type. `TagFilter` scopes its
  options by `entityType`, but the navigator rendered it without that prop, so
  it fell through to the all-entity default. The navigator now passes
  `entityType` derived from the root direction, and clears the selected tags
  when the root direction changes (a tag valid under one root may not exist for
  another) (#139).

## [0.36.0] — 2026-06-29

### Added

- **Design-mode hierarchical resource navigator** — a secondary navigator
  (alongside the flat Resources nav, not replacing it) that exposes the
  connection↔component↔dashboard dependency graph as a modal Carbon `TreeView`.
  Triggered by a tree icon in the Resources header. Two-pane layout (tree +
  info panel with namespace/tags/type/usage); "Open editor" routes to the
  selected item. Re-rootable by Dashboard / Component / Connection, with an
  optional toggle to nest connections under components. Root direction,
  expand/selection/scroll, and search + namespace + tag filters persist across
  opens (sessionStorage). Built on the existing `?include_usage` denormalization
  — no backend change (#139).

## [0.35.2] — 2026-06-29

### Fixed

- **Schema-format ts-store columns rendered as numeric indices, not field
  names** — a `data_type: schema` ts-store connection charted its columns as
  `"1"`, `"2"`, … in nondeterministic order instead of `bytes_total`,
  `packets_total`, …, making schema stores unusable for charting by name. The
  adapter reads compact-format records (index keys) and fetches the schema but
  only attached it as metadata, relying on a client-side expansion that never
  existed. The converter now maps index→name and orders by index, server-side.
  ts-store itself was correct — an Outpost adapter gap (#137).

## [0.35.1] — 2026-06-26

### Fixed

- **Raw socket/websocket/MQTT line charts painted right-to-left** — the
  streaming backfill reversed its result rows unconditionally, correct for
  ts-store (newest-first source) but wrong for the socket adapter, which
  returns records oldest-first; new points entered on the right and scrolled
  the wrong way. The reverse is now gated on connection type. ts-store charts
  are unchanged.

## [0.35.0] — 2026-06-26

### Added

- **Server runtime observability** — `GET /api/stats` returns a one-shot
  snapshot of current-state server gauges: goroutine count, Go runtime memory
  (heap/total/sys, GC count), inbound connection counts by type, an outbound
  stream summary (labeled by connection name), MongoDB health, and uptime. The
  same payload streams on the existing `/api/ws/status` WebSocket for realtime
  capture (a ts-store remote can attach to record history). No peaks or
  server-side persistence — pure current state.
- **Goroutine accounting** — `GET /api/stats/goroutines` groups every live
  goroutine by its creating function with counts ("what are the N goroutines
  doing?"). On-demand diagnostic (brief stop-the-world), never on the status
  tick.
- The status WebSocket moved under the authenticated `/api` group (it was
  previously open); header-less WS/EventSource clients authenticate with
  `?st=<token>`.
- **Full socket/API connection config over MCP** — `create_connection` /
  `update_connection` now carry the complete socket and API config. The socket
  parser previously kept only `url`/`protocol` (so a WebSocket connection
  couldn't set an `Authorization` header and had to put a token in the URL);
  the API parser dropped auth, query params, body, retry, and
  `response_config.data_path`.
- **Component picker sort persists** — choosing a sort in the
  select-existing-component picker on a dashboard panel now persists to user
  config instead of resetting to Name on every open.

### Fixed

- **Dashboard settings: partial updates wiped omitted fields** — a partial
  settings update replaced the whole settings document, zeroing everything
  else; most visibly `layout_dimension` reverting to the kiosk default.
  Settings now merge field-by-field, preserving omitted fields while still
  allowing an explicit zero (#135).
- **Threshold labels clipped on line charts** — reference-line labels (e.g.
  "HIGH"/"MED") ran off the right panel edge; the plot now reserves a gutter
  sized to the widest label (#131).

## [0.34.1] — 2026-06-25

### Added

- **Data table: author-set per-column pixel widths** — the data-table chart
  type now lets the author pin specific column widths (in pixels), instead of
  relying only on content-sizing plus the per-user live drag-resize override
  (#126).

### Fixed

- **Gauge & pie distort to an ellipse under "stretch" fit-to-screen** — View
  mode's "stretch to fill" applies a non-uniform scale to the whole dashboard
  grid, which squeezed a round chart's box into an ellipse. Round-aspect charts
  (gauge, pie) now counter-scale their inner body back to a uniform aspect so
  they stay circular — and still grow with the panel rather than freezing at
  actual size. The panel tile keeps its full stretched footprint, and pie
  labels/leader lines scale with the chart without distortion (#63).
- **Expanded chart modal dropped the dashboard variable** — opening a panel's
  expanded view ran its query with an empty `dashboard_variable`; the active
  variable is now threaded into the modal (#130).
- **AI create/update rejected a valid `y_axis` object shape** — the agent could
  legitimately send `y_axis` as `[{column: ...}]`; create/update now tolerates
  that shape instead of erroring (#129).
- **EdgeLake dashboard-variable string values substituted unquoted** — string
  values were injected without quotes, breaking the generated query; they are
  now quoted (#128).
- **AI discovery hidden by namespace scope** — the assistant's
  connection/component discovery was scoped to the active namespace, hiding
  records in other namespaces; it now discovers across all namespaces (#127).
- **EdgeLake `ORDER BY` guidance** — the agent is now warned that EdgeLake
  requires the ordered column to also appear in `SELECT`.

## [0.34.0] — 2026-06-23

### Added

- **ts-store editor: absolute time-range queries** — the component editor's
  ts-store query mode gained a "Time range (from–to)" option with From/To
  datetime pickers, alongside the existing "since duration" mode. Lets a
  component pull an explicit historical window instead of only a rolling
  lookback (#90).
- **Dashboard Assistant can browse EdgeLake** — the chat agent now has the
  EdgeLake database/table/schema browse tools its own guidance already
  referenced, so it can discover EdgeLake structure while building components
  instead of guessing.
- **Create dashboard thumbnail (manual)** — re-added a "Create dashboard
  thumbnail" item to the dashboard viewer's overflow menu. Auto-capture on save
  can miss a good frame (late streaming data while editing, or an AI-built
  dashboard that was never saved out of edit mode); this captures the
  currently-rendered grid on demand and updates the tile immediately (#124).

### Fixed

- **Custom range time fields wouldn't accept typed input** — the From/To time
  pickers in the dashboard header's custom range selector rejected typed
  characters (the controlled input was gated on a complete `HH:MM` and snapped
  back mid-typing). They now hold a local draft so you can type freely,
  committing once the time is complete (#122).
- **Numeric editor fields showed a sticky leading zero** — clearing and
  retyping a number in the editor produced `05`, `015`, etc. across the Gauge
  options, aggregation/sort/limit, control min/max/step, display intervals, and
  the SQL/EdgeLake query builders. All numeric inputs now allow an empty field
  and accept clean entry (#123).
- **Editing a ts-store component required re-running the fetch** to see
  previously-selected columns — saved column selections now render immediately
  on edit by seeding the column list from the saved mapping (#121).
- **AI agents could truncate long responses** — both agent loops now run with a
  higher output-token ceiling and handle `stop_reason=max_tokens` instead of
  silently cutting off (#82).
- **Dashboard-actions overflow menu truncated its labels** — "Measure screen
  size…" and "Create dashboard thumbnail" were ellipsized and "Default
  Dashboard" wrapped; the menu now sizes to its content (#124).

### Internal

- **Prompt caching on both AI agent loops** — the system prompt is now marked
  for ephemeral caching, cutting input-token cost on multi-turn agent sessions
  (resolves an Anthropic low-cache-utilization alert) (#120).

## [0.33.3] — 2026-06-22

### Fixed

- **Dashboard Assistant chat now survives a browser refresh** — the session ID
  is persisted and the conversation is rehydrated from the server on load, so a
  refresh (or accidentally closing the panel) no longer drops the chat. A new
  "Open in viewer" button (primary above the composer, inline under each
  `create_dashboard` tool call) jumps straight to a just-built dashboard, and
  re-clicking it for the dashboard you're already viewing now refetches so an
  AI component edit appears without a manual refresh (#117).
- **Editing a dashboard then refreshing** no longer silently discards unsaved
  changes — the browser's native "Leave site?" prompt now guards a reload while
  the editor is dirty, and the Assistant's "Open in viewer" routes through the
  same unsaved-changes confirmation.
- **Prometheus queries that yield `NaN`/`±Inf`** for any series (e.g. a
  div-by-zero like `avail / size` over a 0-byte pseudo-filesystem) no longer
  blank the whole chart. Non-finite values map to `null` (a gap) instead of
  making the entire result set unserializable (#118).
- **`refresh_interval` unit corrected** — the AI/MCP `create_dashboard` tools
  documented the field in milliseconds, but the app uses seconds, so AI-built
  dashboards polled on the wrong cadence and showed "Data refresh: 30000s". Tool
  descriptions now say seconds; a migration converts existing millisecond values
  back to seconds.
- **MCP `update_component` no longer mis-flagged** by a host's auto-mode
  approval as a foreign-state mutation — MCP tools now advertise behavior
  annotations (read-only / non-destructive / idempotent), so a same-session
  rename isn't blocked (#111).
- **Removed an invalid React `focusTrap` prop** on the inline component editor
  modal that produced a console warning (Carbon's basic Modal doesn't support
  it).

### Changed

- **AI dashboard builder pushes back on over-constrained requests** — when the
  requested component count can't fit at readable sizes (e.g. "20+ components on
  a 4K canvas at 150% scale"), the builder now stops and offers options (fewer
  components, lower scale, larger canvas, split) instead of cramming charts
  below their minimum sizes. Stale per-type minimum sizes in the build prompt
  were also corrected.
- **Recorded AG Grid (Community Edition, MIT)** in `THIRD_PARTY_LICENSES.md`.

## [0.33.2] — 2026-06-20

### Fixed

- **List pagination footer** now sits inside the table panel — attached to the
  bottom of the data table with its right edge aligned to the table, rather than
  floating full-bleed as a page-level footer. Applies to the Connections, Users,
  Components, and Dashboards list pages (#112).

### Changed

- **Removed 45 dead Go functions** flagged by `deadcode` and verified
  unreachable across the whole repo (AI/chat, auth/middleware, registry,
  streaming, hub, repository/service/models/mcp). Pure removal, no behavior
  change (#102).
- **`ConnectionFactory` reduced to a stateless converter** — dropped six unused
  register/pool/cache methods (and the map + mutex they were the sole users of)
  that were never adopted; the live path only ever used `CreateFromConfig` /
  `CreateAdapterFromConfig` (#103).
- **Deleted 17 orphaned client files (~3,348 lines)** — verified-dead clusters
  (old AI builder modal, old dashboard/queries pages, component viewer) and
  standalone orphans (ModeSelector, NodesPage, DeviceEditor,
  DeviceDiscoveryModal) (#105).

## [0.33.1] — 2026-06-19

### Fixed

- **AI / MCP build surface**: `create_component`/`update_component` expose a
  `title` field over MCP (agents were renaming components to relabel them);
  the build prompt now mandates filling the canvas and planning the full
  layout (panel rectangles) before creating; number tiles surface
  `numberFormat` (duration/compact) so agents stop writing custom code for
  unit conversions; streaming guidance documents `sliding_window` + KPI
  shapes; non-default scale (e.g. 4K @ 150%) recomputes the grid from pixel
  dimensions instead of dividing the floored column count (fixes a one-cell
  blank strip).
- **Namespace pill** restored in the design-mode dashboard list/tile — the
  `include_connections` summary projection was dropping `namespace`
  (regression vs the view-mode path).
- **Namespace palette**: dropped Blue (collided with tag pills), added
  Cool/Warm Gray.
- **Viewer toolbar**: range picker no longer jumps when Custom opens; the
  title shrinks/ellipsizes before the right-side controls wrap on narrow
  screens; full-name tooltip on the title.
- **Refresh button**: spin acknowledgment on click; no lingering focus ring
  after a mouse click.
- **AI Usage page** now scrolls when the user/history list is long.

## [0.33.0] — 2026-06-18

### Added

- **Count-aware Carbon chart color combinations** (#110). Multi-series line/area
  charts now color by Carbon's curated combination for the series-count (1–5)
  instead of indexing the raw 14-color sequence, so a 3-series chart gets three
  mutually distinguishable colors rather than the first three. Both dark and
  light pairings ship (extracted from `@carbon/charts`, resolved via
  `@carbon/colors`). 6+ series fall back to the 14-color sequence; per-series
  manual overrides still win.
- **Admin setting `chart_preferred_color_options`** — pick which curated color
  combination ("option") each series-count uses, with a swatch-preview editor in
  Manage → Settings. Read client-side at bootstrap; applies on next page load.
- **Name your dashboard export file** — the dashboard export modal now has an
  editable file-name field (prefilled with the namespace + timestamp default),
  matching the AI-surface export naming.

### Changed

- **Desktop app rebuilt and shipped with the release.** The macOS `.dmg` is now
  built and attached to the GitHub release so desktop users stay in sync with
  the web app. The desktop app's embedded version is synced to the release.

### Documentation

- Documented the desktop app's built-in **Claude Code sidebar** and that it uses
  your Claude **subscription** (not an API key) — in the User Guide
  (Getting Started → Electron Desktop App) with a cross-link from the MCP page,
  plus a desktop-app mention in the README.

### Fixed

- Corrected a hex typo in the dark categorical palette (`magenta60`).

## [0.32.1] — 2026-06-18

### Fixed

- **Custom-code charts now get a panel-rendered title band** (#101). AI-generated
  custom-code chart components (`chart.custom` / `use_custom_code=true`) were
  shipping without a title — the chart rendered but the panel had no header.
  Title-band ownership moved into the renderer, so every custom-code chart gets
  the same header treatment as the spec-driven chart types, drawn from the
  component's `title` field rather than depending on the AI to hand-draw it in
  the component code. Both AI surfaces (the in-editor Component agent and the
  Dashboard Assistant) now converge on the same rule: set the `title` field, do
  not draw a title in `component_code` — removing the duplicate-title risk.

### Migration

- `strip_custom_code_title_div_v1` runs on first boot of the new server image and
  strips the now-redundant in-code title divs from existing custom-code
  components so they don't show two titles. Conservative: only recognized
  title-div shapes are touched; unrecognized `config.title` usage is left as-is.

## [0.32.0] — 2026-06-17

### Added

- **Server-side filter, sort, and pagination on the list pages** (connections,
  users, components, dashboards) (#21). Carbon pagination with a 25/50/100
  page-size selector; filters and sort apply over the whole dataset and a
  sort/filter change reloads from page 1. Page size persists per user across
  sessions. Cross-entity counts (a component's dashboards, a connection's
  components, a dashboard's components/connections) are denormalized
  server-side so the navigable popovers/links work per page. The dashboard
  "filter by connection" is restored as a true server-side filter.
- **Batch component fetch for the dashboard viewer** (#60) — one request on
  mount instead of one per panel.
- **Lazy dashboard thumbnails** (#19) — moved to their own collection, served
  as raw PNG, lazy-loaded by tiles.
- **AI/MCP/chat list tools** expose the full filter set + sort + pagination,
  with `total` / `has_more` as a size signal.

### Fixed

- **Silent list truncation** — connections showed only the first 20, users the
  first 10; both now paginate.
- Editor edit↔view no longer remounts panels (streaming charts stay live);
  Save stays in edit with a confirmation toast.
- Custom range picker From/To layout (clipped time field) and list-toolbar
  filter/dropdown sizing.
- The dashboard-summary aggregation (panel counts / connection names empty
  since ~v0.11).

## [0.31.3] — 2026-06-16

### Added

- **Dashboard thumbnails refresh automatically on save.** When you save a
  dashboard in the editor and the layout/components changed, the thumbnail
  re-captures in the background (a lightweight, thumbnail-only update). Saves
  that don't change the visual layout (description/tag edits, live-data
  ticks) are skipped, so the thumbnail only churns on real changes. The
  manual "Save Thumbnail" menu item was removed as redundant (#97).

### Changed

- The data simulators moved out of `dashboard/simulators/` into their own
  repo, `trv-outpost-sim` (history preserved). Docs updated to point there.

## [0.31.2] — 2026-06-16

### Fixed

- **Editor: editing one panel no longer affects all panels.** AI-built
  dashboards persisted every panel with an empty `id`; the editor keys all
  per-panel operations (drag, resize, edit-target, delete, React keys) on
  `panel.id`, so empty ids collided and every action hit the first panel
  (editing one chart changed all, saves landed on the wrong panel). The
  server now assigns a unique id to any panel missing one, on create and
  update — existing empty-id dashboards self-heal on next save (#96).
- **Editor: resizing/deleting a panel no longer reflows the whole grid.**
  The edit-mode grid template was sized from panel extent, so any panel
  change re-laid-out everything (resize past the edge ran away). Pinned the
  editor grid + clamps to the fixed dimension budget (#92).
- **Blank components can no longer be created.** `create_component` accepted
  type-incomplete shells (a display with no display_type, etc.) — which is
  how the AI's mistaken "text_config on a display component" headers slipped
  in. The shared service now rejects type-incomplete components, and both AI
  surfaces fail loud on a `text_config` arg, redirecting to panel-level text
  panels (#93).

### Changed

- dataview minimum panel height raised 3→8 cells; pie minimum raised to
  12×7, and pie legend now defaults OFF (slice labels already name each
  slice — an AI pie no longer renders legend + labels both on) (#94).

## [0.31.1] — 2026-06-16

### Fixed

- Dashboard Assistant rejected every `create_component` / `update_component`
  (and dashboard create/update) when the model sent `data_mapping`,
  `query_config`, or `options` as JSON **strings** — the typed unmarshal
  failed and the call was refused, so the Assistant could only build
  custom-code components. The chat tool path now coerces stringified
  JSON object/array args before decoding, mirroring the MCP fix from v0.31.0
  (#78). Plain strings, SQL-with-braces, and invalid JSON are left untouched.

## [0.31.0] — 2026-06-16

### Added

- **banded_bar Chart Options subpanel** — zoom slider, smooth curves, point
  markers, downsampling, y-axis range override, and tooltip config (previously
  only Visual Style + Legend). Auto y-axis bounds round to whole numbers.
- **banded_bar data-derived bands** via a scheme selector: `minmaxmean`
  (min↔max envelope), `sd` (±1/±2 SD), `spc` (control limits).
- **AI: variable-aware authoring** across the Component agent, Dashboard
  Assistant, and MCP — agents emit dashboard-variable / range-variable tokens
  and define `settings.variables`.
- AI: `delete_component` / `delete_dashboard` tools; server-stamped "ai"
  provenance tag; live per-session token-usage display.
- Sliding-window field accepts `w/d/h/m/s` units (cap raised to 30d); ts-store
  editor adds 14d + 30d "Last…" presets.
- Dashboard range variable drives ts-store absolute from→to windows.

### Changed

- banded_bar capability synced across the type catalog and both AI prompts so
  the agents use the native type instead of custom code.
- Cadence-aware streaming sliding-window guidance; Prometheus alias lookup,
  cheap metric discovery, and multi-series (`series`) mapping; per-adapter
  filter-variable placement.
- MCP coerces stringified JSON object/array params (no more silently dropped
  `data_mapping` / `query_config`).

### Fixed

- ts-store range queries sent epoch seconds where the endpoint expects
  nanoseconds → absolute from→to returned "No data". Now converted backend-side.
- Spec-driven chart with empty `component_code` rendered blank / showed an
  "Add chart" placeholder in the editor.
- Streaming backfill fired one redundant query per panel on a shared connection
  → multi-panel dashboards timed out; deduped + longer backfill timeout.
- Electron SSE streams routed to `file://` instead of the configured instance.
- Component editor crash on array-valued `in` / `notIn` filters.

## [0.30.1] — 2026-06-12

### Fixed

- **One query-results table + auto-scroll** in the component editor. SQL charts
  showed the query-results preview in two places (the builder's own table and
  the editor's bottom preview). Consolidated to one — the filter/aggregation-aware
  bottom preview — and it now auto-scrolls into view after a query runs.
- **Raw → Visual imports the existing SQL.** Switching a SQL query from Raw to
  Visual used to start the builder empty (discarding the query). It now parses a
  representable query into the builder (table, columns, WHERE incl. the
  dashboard-variable / range-variable bindings, ORDER BY, LIMIT); queries it
  can't round-trip (joins, subqueries, functions, OR/BETWEEN, …) are refused with
  a clear message + "Switch to Raw mode" instead of an empty form and a slow
  schema-fetch timeout.

## [0.30.0] — 2026-06-12

### Added

- **Range dashboard variable.** A third dashboard-variable type, `range`: a
  header time-window picker that scopes time-series components to a chosen
  `[from, to]` window across **SQL, EdgeLake, ts-store, and Prometheus**, each
  expanding the window in its own dialect. The dashboard sends the user's
  *intent* (relative "last 24h" or an absolute from→to); SQL/EdgeLake resolve
  relative→absolute server-side and substitute a bounded predicate, while
  ts-store/Prometheus map to their native forms. SQL/EdgeLake authors opt in via
  a WHERE-condition value-source "Range variable" (`<col> {{range-variable}}`);
  ts-store/Prometheus auto-apply. Defaults to last 24h (Prometheus 1h step),
  offers relative presets + an absolute date/time picker, guards against mixing
  connection types, and makes the range column the x-axis default.

### Fixed

- **Prometheus day/week windows.** `7d` / `30d` relative windows returned no
  data (Go's duration parser rejects `d`/`w`); they now resolve correctly.
- **Prometheus point cap.** A wide window with a fine step exceeded Prometheus's
  11,000-point limit and failed the whole query; the step now auto-coarsens to
  fit (Grafana-style), and the picker shows the effective step.
- **Prometheus instant vs range.** The range variable now applies only to
  range-type components; instant queries stay instant.
- **`auto` timestamp format.** No longer drops information for not-today data
  (shows date + time) and adds seconds for sub-minute data on both the chart
  axis and the table view.
- **Connection-picker modal.** The Search and "Filter by tag" controls were
  unusable (the parent editor modal's focus trap stole focus); fixed by
  releasing the trap while a nested modal is open.

### Changed

- Editor preview strips the range predicate for a representative sample and caps
  rows; range charts auto-order most-recent-N then chronological. Removed the
  redundant view-mode "Edit" overflow item; panel hover now shows the component
  name.

## [0.29.4] — 2026-06-11

### Fixed

- **Streaming connections fail loudly and recoverably instead of spamming.** A
  tsstore stream with a missing/wrong api-key used to fail many times per second
  with no backoff and no useful UI error (the server re-dialed ts-store on every
  subscribe; the real 401 was discarded; the client reconnected forever). Now:
  the server classifies the failure (auth = terminal, network/5xx = transient),
  remembers it with exponential backoff so it stops re-dialing, returns a
  structured error (422 terminal / 503 transient) with an actionable message
  ("ts-store API key rejected/missing"), and the client shows that message once
  and stops reconnecting on a terminal failure. **Re-saving the connection with
  a corrected key recovers it without a server restart.** Field-verified.
- **Dashboard Assistant panel showed the wrong model.** The header rendered a
  hardcoded "sonnet" regardless of the configured model. It now shows the real
  model from `/api/ai/availability` (e.g. `opus-4-8`, with the `claude-` prefix
  stripped).

### Changed

- **Restart-required settings say so up front.** The Manage → Settings
  descriptions for `ai.enabled`, `assistant.model`, and
  `assistant.daily_token_budget` now lead with "Server Restart Required." (these
  are read once at boot). Existing deployments are updated via migration.

## [0.29.3] — 2026-06-10

### Added

- **`CADDY_TLS_DIRECTIVE` — env-gated TLS cert source for the bundled Caddy.**
  The client image's baked Caddyfile now accepts an optional `tls` directive
  injected from the environment (empty by default → unchanged behavior), so a
  deployer can choose how Caddy obtains its HTTPS cert without editing the image.
  Use `CADDY_TLS_DIRECTIVE="tls { get_certificate tailscale }"` with a
  `.ts.net` `DOMAIN` for a publicly-trusted Tailscale cert (no browser warning),
  or `CADDY_TLS_DIRECTIVE="tls internal"` for an internal-CA hostname cert.
  Verified against the stock `caddy:2-alpine` (v2.11.4) — the `tailscale` cert
  manager is built in, no plugin needed. Documented in `.env.example` + README.
  **Do not use a bare-IP `DOMAIN` for HTTPS** — the IP-SAN cert is rejected by
  Chrome/Firefox; use a hostname.

## [0.29.2] — 2026-06-10

### Fixed

- **Browser sessions no longer die ~15 minutes after sign-in.** The client's
  production API base was an absolute `http://<host>:3001`, a different origin
  (port) from the page Caddy serves on `:80`. API reads worked (Bearer header,
  CORS-allowed) but the httpOnly `trve_refresh` cookie (`SameSite=Lax`) is never
  sent on a cross-origin request, so `POST /api/auth/refresh` always returned
  401 ("No refresh cookie"); once the 15-minute access token expired, every call
  401'd and the dashboard went blank. The client now uses a **relative,
  same-origin API base** so `/api/*` (including `/api/auth/refresh`) rides the
  same origin Caddy proxies — `SameSite=Lax` + same-origin works over HTTP.
  Affected any reverse-proxied deployment reached by host/IP (e.g. Clerk login
  on the homelab); Clerk auth itself was fine — the cross-origin refresh cookie
  was the bug. Electron is unaffected (explicit server URL + API-key auth).
  `VITE_API_URL` remains the escape hatch for a remote-API deployment.
- **About dialog showed a stale "Client version."** It reads
  `client/package.json` `version`, which froze at 0.28.3 because manual releases
  skipped `make version-bump` (only the build number advanced). Bumped, and added
  a `make version-check` guard that fails a release if the package.json version
  doesn't match the latest tag, so it can't drift again.

## [0.29.1] — 2026-06-10

### Changed

- **Removed an over-applied `js-cookie` npm override.** v0.29.0 forced
  `js-cookie` to `^3.0.8` to clear a security advisory, but `@clerk/shared`
  (Clerk's browser SDK) is the *only* consumer of `js-cookie` in the tree and
  pins `3.0.5` exactly — forcing it off its tested version is bad practice. The
  override is removed so Clerk runs its tested `js-cookie@3.0.5`. The advisory
  (GHSA-qjx8-664m-686j) is recorded in `security/accepted-vulns.yaml`: Clerk is
  the sole consumer, the prototype-hijack needs attacker-controlled `assign()`
  input that doesn't occur in Clerk's session-cookie usage, so practical
  exposure is negligible — it's Clerk's dependency to bump (do not re-force it
  via npm overrides).

### Note

- An earlier draft of this entry claimed v0.29.1 *fixed a Clerk login failure*.
  That was incorrect: the affected environment was running an older client that
  predates the override, so the override was never the cause. The Clerk sign-in
  issue remains a separate, open investigation (environmental — Clerk cookie
  handling on a bare-IP/HTTP origin, plus a deploy mismatch where the client
  image lagged the server). This release does not address it.

## [0.29.0] — 2026-06-10

### Security

- **Server-side SQL verb guard on the connection query endpoint.**
  `POST /api/connections/:id/query` executed client-supplied SQL verbatim.
  Because it's a no-capability endpoint that View Mode uses to render every
  non-streaming chart, it couldn't be defended by capability gating — a
  replayed/tampered request could swap a `SELECT` for an `INSERT`/`DELETE`/
  `DROP`. A new guard classifies SQL on `sql`/`edgelake` connections:
  `SELECT`/`WITH`(→read) always allowed; `INSERT`/`UPDATE`/`DELETE` only with
  an explicit admin opt-in (`query_guard.allow_insert`/`_update`/`_delete`,
  default off → strict read-only); DDL always refused; multi-statement bodies
  refused. The guard keys off the connection's type (server-side), closing a
  type-confusion bypass. Defense-in-depth atop least-privilege DB credentials.
  See `docs/design-notes/query-verb-guard.md`.
- **All known dependency vulnerabilities cleared.** Go toolchain 1.26.2→1.26.4
  plus `x/net`→0.53.0 and `go-jose/v3`→3.0.5 (govulncheck: 0 reachable);
  `react-router-dom`→7.17.0 and a `js-cookie`→3.0.8 override (npm audit: 0).

### Added

- **Release-gating security tooling.** `make security-scan` runs
  gitleaks/npm-audit/govulncheck as part of `make release` (gitleaks +
  npm-critical block; govulncheck reports), reconciled against a new
  accepted-vulnerability registry (`security/accepted-vulns.yaml`). `make test`
  now gates the release too, with tripwires that fail the build if the verb
  guard is removed.
- **Dependency-freshness check.** `make outdated` reports deps behind latest,
  reconciled against a deliberate-pins registry (`security/pinned-versions.yaml`)
  so intentional holds read as "held," not "action needed."

### Documentation

- **Auth model + deployment-mode clarity.** `auth-modes.md` now leads with a
  two-authentication-models table (JWT-session vs API-key) and a
  three-deployment-modes table (Clerk SSO / legacy-GUID dev / API-key-only
  headless), including the headless bootstrap recipe. `udoc/docs/api-keys.md`
  documents browser-kiosk setup (`?key=trve_…`, persists until revoked).

## [0.28.4] — 2026-06-09

### Added

- **Per-series color override on line/area/bar charts.** Each y-series can
  now be assigned a specific color from the Carbon categorical palette (by
  swatch in the editor, or by number/name/hex via the AI agent) instead of
  relying on the automatic palette. Pivot charts are excluded — their series
  are only known at runtime. Stored as a parallel `y_axis_colors` array.
- **Prometheus instant/range query UI.** The connection/query editor exposes
  an explicit instant-vs-range toggle, with range step controls.
- **Gauge decimal places.** Gauge components can specify how many decimals to
  render on the value readout.

### Changed

- **Single-root theme palette.** The Carbon categorical (multi-series) colors
  now resolve from one place — `client/src/config/theme.js` (`APP_THEME`) —
  and the app correctly uses the Carbon **dark** categorical palette (it was
  previously rendering the light variant on the dark canvas). A future theme
  switch is a one-line change.
- **Design-mode list polish + tag colors.** Consistent tag coloring and list
  refinements across the design-mode pages.

### Fixed

- **Line/area pivot rendering.** Fixed sawtooth/misaligned series and
  all-one-color area fills when a chart pivots on a series column.
- **Chart x-axis label rotation** and **data-table panel portal** rendering
  fixes; source-side variable filtering for streaming charts.

## [0.28.3] — 2026-06-08

### Fixed

- **Security: AI/MCP connection tools no longer expose secrets.** The
  `list_connections` and `get_connection` tools (used by the Dashboard
  Assistant, the MCP endpoint, and external agents) returned raw connection
  records — including TSStore `api_key`, SQL/MQTT/Prometheus passwords, and
  API auth credentials — in cleartext to the model and into the exportable
  session transcript. They now apply the same `SanitizeForAPI` masking the
  REST API already used, so no agent surface ever receives live credentials.

## [0.28.2] — 2026-06-08

Swagger usability, an Assistant bug fix, and docs/UX polish. No breaking
changes.

### Added

- **Swagger is now usable for real calls**: the API explorer authenticates
  via an **Authorize** button — paste `Bearer trve_…` (an API key) and every
  "Try it out" call is sent as that user. The header/base-URL also follow
  whatever host you reached the server on.
- **API Overview docs page**: a new user-docs page covering the REST API,
  the Swagger explorer, and the Postman collection — linked from the API
  Keys page (in-app and docs) and the left nav.
- **`/health` advisory warnings**: `/health` and `/api/health` now return a
  `warnings` array; the first advisory flags when legacy GUID auth
  (`auth.allow_legacy_guid`) is left enabled, so a monitor can catch the
  posture without reading boot logs.
- **Dashboards list**: a **`var`** indicator marks dashboards that have a
  dashboard variable enabled (list and tile views).
- **API Keys list**: revoked keys are hidden by default with a **"Show
  revoked"** toggle on the search line.

### Fixed

- **Assistant: resumed sessions no longer 400**. Replaying a conversation
  with tool-call turns emitted an empty text block that the Anthropic API
  rejected; the first prompt of a reopened chat now works. Also fixes the
  Assistant WebSocket URL under the Vite dev proxy.
- **Swagger UI** rendered literal `{{.Title}}` / `{{.Host}}` placeholders and
  duplicated `/api` in every path; both are fixed (a stray `{{value}}` token
  in an annotation was poisoning the whole spec).
- **Number chart**: the AI now picks `numberSize` from the standard size
  ladder instead of inventing off-grid values that mismatched the editor
  dropdown; the smallest size is 12px.

### Changed

- **Assistant** message text now renders as Markdown (tables, lists, code).
- Removed the dead dev user-switcher component; corrected the docs that
  described it, and documented the `?user_id=` bookmark workflow for dev/test.

## [0.28.1] — 2026-06-06

Component-authoring UX polish. No new features or API changes.

### Added

- **Component indicators**: a small **`var`** tag marks components whose
  query/filter uses a `{{dashboard-variable}}` token, and a **`</>`** tag
  marks components that render from custom code. Shown next to the name on
  the components list and in the component picker.
- **Filter toggles**: a ⋮ overflow menu on the components list and the
  picker offers **"Variable-driven only"** and **"Custom code only"**
  toggles; the ⋮ shows an active outline when a toggle is on.
- **Collapsible chart-editor sections**: the tall sections between the query
  and the results (Client Side Processing, Data Mapping, Chart Options, and
  the other configuration sections) now collapse via their header, so the
  editor form is easier to navigate.
- **Searchable tag filters**: every "Filter by tag" dropdown now has a
  type-to-search input.
- **Desktop app icon**: the macOS app now uses the TRV Outpost mark instead
  of the default Electron icon.

### Changed

- **Connection picker** in the component editor: the inline dropdown is
  replaced by a **Change/Select** button that opens a searchable, filterable
  table modal (modeled on the connections list).
- **Components list**: the Name column gets more room and the Description
  column is balanced so it no longer hogs width; namespace and tag filter
  dropdowns expand to fit long names.

### Fixed

- Connection picker modal: fixed height (no longer shrinks when filtered),
  sticky header, and consistent header/row contrast.
- Component picker modal: fixed height; tiles keep their natural size.
- Namespace info (i) icon: no longer stays highlighted after a click.

## [0.28.0] — 2026-06-05

Per-panel component-swap rules for dashboard variables, plus the container
image / Electron env-var rebrand and a crash-isolation hardening pass.

### Added

- **Per-panel component-swap rules.** A dashboard panel can now render a
  *different component* depending on the active dashboard-variable value.
  Each panel has a DEFAULT component plus an ordered list of rules; the
  first rule whose predicate matches the active variable wins. A predicate
  tests either the variable's **value** (subject `VARIABLE`) or one of the
  selected connection's prefixed-tag values (subject `TAG`), with operator
  `=` or `CONTAINS`. For a connection-swap variable the matched component
  also reads from the selected connection (component + connection swap
  together); for a filter variable only the component swaps. Authored from
  the panel edit menu's **"Connection-based components…"** item. This
  replaces the former per-panel "Pin connection" toggle.
- **Per-panel error boundary.** A render-time error in one panel's
  component now shows an inline error tile for that panel only, instead of
  blanking the entire dashboard.
- **Stream value-capture modal**: shows a live **records-processed** count
  next to the distinct-value count, and the editor's Fetch now shows
  captured values accumulating live (previously only after Stop). The Stop
  control is a primary button.

### Changed

- **Container images renamed** `dashboard-{server,client}` →
  `outpost-{server,client}` (`ghcr.io/trv-enterprises/outpost-*`),
  finishing the TRV Outpost rebrand. Tags published before this release
  keep the old image names; rollback to a pre-rename version still works.
- **Electron desktop**: the host-injected env vars
  `TRVE_DASHBOARD_{URL,KEY}` are renamed `OUTPOST_DASHBOARD_{URL,KEY}`.

### Migration

- `drop_panel_pin_connection_v1` removes the obsolete `pin_connection`
  field from dashboard panels automatically on first boot of the new
  server image.

## [0.27.2] — 2026-06-05

UI polish + docs. No functional or API changes.

### Added

- **Navigable count popovers** on the design-mode list pages. The
  Connections, Components, and Dashboards lists' count cells (which
  previously showed a read-only hover list of names) are now
  click-to-open popovers with a **clickable** list — pick an item to
  open its editor. The Dashboards count shows two columns (Components and
  Connections).
- Components guide: a **"Why versions exist (and their limits)"**
  subsection — versioning is primarily an AI safety net; manual edits
  don't create per-save snapshots.

### Changed

- **Viewer header refresh section** is more compact: the always-on "Last
  refresh" text is gone; the "Data refresh" pill's tooltip shows a live
  "Next refresh in" countdown.
- **App header namespace control**: a "Default Namespace" tooltip,
  bracketing dividers, and a wider dropdown so longer namespace names
  show in full (hover highlight spans the full row).

## [0.27.1] — 2026-06-05

Product rebrand + documentation + UI polish. No functional or API changes.

### Changed

- **Rebranded to TRV Outpost** across every user-facing surface — app
  header, browser title, About dialog, Swagger title, Electron window,
  AI prompts, docs, and the Postman collection. The JWT issuer default
  is now `trv-outpost` (a non-validated tag, so existing tokens keep
  working). The repository moved to `trv-enterprises/trv-outpost`.

### Added

- **Dashboard Variables** user-guide topic (under both View Mode and
  Editing Dashboards), plus new **System Users** and **AI API Usage**
  pages. The design pages' "Learn more" links now open the matching doc.

### Fixed

- **Component picker** — narrowed the "All Types" filter so the Sort
  control no longer wraps to a second line.
- **Viewer header tooltips** — the fit-mode and actions-menu tooltips now
  align to the bottom like the Export/Fullscreen tooltips, instead of
  opening to the left at a different height.

### Infrastructure

- Bumped the container-publish GitHub Actions to their Node 24 majors
  ahead of GitHub's 2026-06-16 forced migration.

## [0.27.0] — 2026-06-04

### Added

- **Dashboard variables.** One dashboard can serve many sites/systems via
  a dropdown after the dashboard name. Two binding modes: *connection-swap*
  repoints every panel to a chosen connection; *filter* substitutes the
  chosen value into a component's query (server-side, bound/escaped) or
  client-side filter via the `{{dashboard-variable}}` token. The active
  value persists per-user-per-dashboard and is shareable via a URL param;
  a per-panel `pin_connection` opts a panel out of connection-swap.
- **Value discovery for the filter dropdown**, dispatched by connection
  type: SQL/EdgeLake via `DISTINCT`/`GROUP BY`; API and ts-store via a
  one-shot query (ts-store uses HTTP `newest` even in streaming transport,
  so no live wait); raw socket/MQTT via a live SSE capture modal that
  accumulates distinct values in real time with a Stop button (manual stop
  + 1000-record cap + 5-minute safety cap).
- **Persisted discovered lists** on the connection (`discovered_values`,
  keyed by column) for raw stream types, written by an authoring-time
  capture (design capability required) so the dashboard reads them without
  a view-time capture. A session-only **Regenerate** re-captures live.
- **Tag-prefix dropdown labels** for connection-swap
  (`ConnectionSwapConfig.label_tag_prefix`): label each option from the
  connection's first `<prefix>:` tag (e.g. `host` → `trv-srv-001` from a
  `host:trv-srv-001` tag), falling back to the connection name.
- **`{{variable:NAME}}` tokens in text panels**, resolved at view time to
  the variable's display value, insertable from a pill. The text-panel
  editor is now an Apply/Cancel modal that dirties the dashboard.

### Changed

- **View → Design with a dashboard open** now opens *that* dashboard in
  the editor (design-originated) instead of the design list; switching
  back to View restores view-origin.

### Fixed

- **API connections with a bare `?limit=…` query string** now append it
  to the base URL (preserving the path), instead of treating it as a path
  segment — which produced an upstream 404.

## [0.26.1] — 2026-06-02

### Fixed

- **Kiosk timeouts/crashes when rotating through a slow connection.** The
  kiosk remounted the entire grid on every rotation, which crashed
  ECharts' resize cleanup and fired a burst of simultaneous per-panel
  requests that timed out against slow backends. The grid now updates in
  place (a different dashboard still remounts; the same dashboard with a
  different connection re-subscribes per panel). Concurrent
  `getConnection` calls for one connection are also coalesced + briefly
  cached, so N panels on one connection make one type-fetch, not N
  (benefits the viewer too).
- **Editor "Zoom to fit" undershoot.** It measured the extended grid
  (dimension boundary *or* panel extent) rather than the design canvas,
  so a panel placed past the boundary shrank the fit below what fit.
- **"Zoom to fit" used a stale canvas size.** It read cached container
  dimensions, so collapsing the left nav (to reclaim width) before
  clicking fit didn't use the new size; it now measures live.

### Changed

- **Editor zoom control** — replaced the `100% / Zoom to fit` dropdown
  with an inline `{zoom}%` readout (click to reset to 100%) plus a
  dedicated Fit button, grouped as one unit and separated from the Scale
  control.

## [0.26.0] — 2026-06-02

### Added

- **Kiosk status board (`/kiosk`).** A dedicated chromeless, display-only
  surface for wall monitors and unattended displays — no app header,
  toolbar, or controls, just the dashboard grid full-bleed. Configured
  entirely from the URL:
  - **Rotation** — `?dashboards=<entry>,<entry>,…` is an ordered list of
    entries; `?rotate=<seconds>` auto-advances through them (pausing when
    the browser tab is hidden). Manual when `rotate` is absent.
  - **Per-entry connection** — an entry can pin a connection
    (`id:connection=<connId>`), and the **same dashboard may repeat** with
    different connections, so one layout rotates across hosts
    (`stats@SRV-001 → @PI-001 → @SRV-002`). Reuses the dashboard-variable
    connection-swap. Back-compatible with a plain id list.
  - **Passive notifications** — `?show-notifications=T` pops incoming
    alerts as auto-dismissing toasts; `?show-pinned=T` keeps
    globally-pinned alerts visible. Both orthogonal and display-only
    (nothing is clickable, the board never navigates).

### Changed

- **Extracted a shared `<DashboardGrid>`** — the read-only panel grid (and
  its fit-mode math) is now a standalone component used by both the
  dashboard viewer and the kiosk, with its styling co-located in
  `DashboardGrid.scss` / `PanelText.scss` instead of scoped to the viewer
  page. No behavior change for the viewer.

## [0.25.0] — 2026-06-01

### Added

- **Dashboard Variable (connection-swap).** A dashboard can define a
  variable — a dropdown in the viewer header, next to the dashboard
  name — that re-scopes every panel to a selected connection at view
  time. One "system dashboard" can then serve many hosts/systems: pick
  a host and all panels read from that host's connection. Enabled per
  dashboard (Dashboard Settings → Dashboard Variable toggle) on top of a
  global admin switch (`dashboard_variable.enabled`).
- **Candidate discovery by tag.** The dropdown lists connections that
  carry *all* of the variable's configured tags (AND match), discovered
  across namespaces by default (a "Same namespace only" toggle restricts
  it). The connection the panels currently use is always offered. A
  schema-compatibility check annotates candidates (defaults to matching
  connection type).
- **Per-panel connection pin.** Every panel follows the variable by
  default; a panel can opt out via "Pin connection" in its edit menu
  (e.g. a shared overview panel that shouldn't swap).
- **"Dashboard Variable" text-panel content type** — a native text panel
  can display the currently-selected connection's name, updating live as
  the host changes.
- **Selection persistence** — the chosen host is remembered per user per
  dashboard, and is shareable via a `?var_…` URL parameter (URL wins).
- New endpoint `GET /api/dashboards/:id/variable-candidates`.

### Changed

- The default-dashboard lookup now goes through the authenticated API
  client instead of a bare `fetch` (the old path 401'd silently).

### Fixed

- **Dashboard name field in edit mode** no longer stretches its focus
  underline across the whole header or force-wraps the edit toolbar — the
  input now sizes to its content.

## [0.24.1] — 2026-06-01

### Added

- **Editor "Zoom to fit."** The edit-mode zoom `100%` control is now a
  dropdown (100% / Zoom to fit). "Zoom to fit" shrinks the design canvas
  so the whole dashboard fits the editor's visible area (shrink-only).
- **Scale control tooltip** explaining build-scale and how it differs
  from the editor's Zoom (Scale is saved and enlarges the rendered
  dashboard; Zoom only magnifies your editing view).

### Changed

- **Component title default lowered 16px → 14px** so titles sit in
  proportion with ECharts axis/legend text (which renders at 12px). The
  `title_font_size` admin setting still scales from this new base.
- **AI prefers tooltip mode `multi` for line/area/bar charts** — the
  agent was setting `single` (per-point hover) on area charts, which
  feels unresponsive on marker-less charts.

### Fixed

- Settings changes could appear not to take effect until a second
  reload — the settings API now sends `Cache-Control: no-store`, so a
  change applies on the next page load (surfaced via `title_font_size`).
- Stray focus box on the namespace `(i)` info button after clicking it.
- "Dashboard settings" gear tooltip clipping off the right edge of the
  screen.

## [0.24.0] — 2026-06-01

### Added

- **Dashboard build-scale.** Each dashboard can be designed at a scale
  (50–200%): you author against `target ÷ scale` and the viewer
  CSS-transforms the whole canvas back up to the target dimension, so
  every chart's text and lines enlarge uniformly with proportions
  preserved. Edit mode shows a live scale control and a single boundary
  line; at 100% you see actual size. The scale travels with the
  dashboard and the AI understands it.
- **Per-dimension default scale.** A new Manage → dimension setting lets
  admins say e.g. "4K boards default to 120%." New dashboards seed their
  scale from the dimension's default (then become independent); the
  designer and the AI can override. The AI catalog reports each preset's
  cols×rows *already at its default scale*, so the agent plans to the
  adjusted budget without doing fragile rate-math.
- **AI API Usage admin page** with a unified `ai.enabled` gate and a
  per-user budget override.
- **"Measure screen size" helper** in the viewer overflow menu —
  requests fullscreen and reports the real usable width/height, since
  published dimensions overstate the area the OS actually leaves for the
  dashboard.
- **`title_font_size` admin setting** — scales component title font and
  title-band height.
- **`stream_buffer_size` admin setting** (default 1000) — client-side
  streaming buffer depth.
- **Number chart value formatting** — duration / compact / datetime
  formats and a decimal-places option, exposed to both AI agents.
- **banded_bar band-scheme selector** (±SD / Min-Mean-Max / SPC).
- **Custom-code indicator** on the dashboard edit-mode panel header.

### Changed

- **Streaming time-series default to a 1h sliding window** with a
  higher backfill paint (1000 points); the zoom slider no longer resets
  on each incoming point.
- **Auto x-axis timestamp format** for line/area/bar — granularity
  resolves from the data; explicit formats are never overridden.
- **Grid chrome corrected 109→57px** so dashboards fill the fullscreen
  viewer (no app header above a displayed dashboard — only the toolbar
  is reserved). "Actual" size is now pixel-accurate.
- **Dashboard Assistant** updated to current Claude models, reads
  connection guidance before building queries, plans the full dashboard
  before creating components, tags what it creates, and packs rows
  contiguously. Catalog now returned as markdown (no extra round-trip).
- **Both AI agents share a chart-options schema** (toolops layer) and a
  config-first / custom-only template stance aligned with spec-driven
  charts.
- **The dashboard-agent CLI was removed** — superseded by the in-app
  Dashboard Assistant.

### Fixed

- Stray focus-box on the first item of every OverflowMenu (fit-mode,
  pencil, dashboard-actions, account) when opened with the mouse — it
  was our own `:focus` override painting a ring on Carbon's programmatic
  open-focus; now scoped to `:focus-visible` (keyboard only).
- Streaming "Invalid access token" — stable dev `jwt_secret` plus a
  token refresh on the first stream error before reconnecting.
- Dev session dying after ~15 min — proxy `/api` through Vite so the
  refresh cookie is same-origin.
- AI Builder spec-driven chart previews: number-chart blank preview,
  stuck-loading, and static single-series demo.
- Spec-driven chart create regression in server codegen.
- EdgeLake database param dropped on chart save in ComponentEditor.
- Stale default-dashboard pointer now cleared (and the user notified)
  when the referenced dashboard was deleted.
- Delete-component crash from an undefined chart in a dashboard cell.

## [0.23.0] — 2026-05-29

### Changed

- **Spec-driven chart refactor complete (Stage 3).** Every chart type
  now derives its editor and render from a JSON spec + a small render
  function; the legacy per-chart-type editor JSX and the
  string-templated `getDataDrivenChartCode` branches have been removed
  (~1,200 lines), along with the `chart_editor_spec_driven` /
  `chart_codegen_spec_driven` feature flags (the spec path is now the
  only path). No user-facing behavior change — an internal cleanup that
  makes adding/maintaining chart types substantially simpler. `custom`
  remains the escape hatch for hand-written code.

## [0.22.0] — 2026-05-29

### Added

- **Spec-driven migration complete for every chart type.** banded_bar
  (Levey-Jennings) now derives its editor + render from a spec +
  `buildOption`, including all four visual styles. The two non-ECharts
  types — **number** and **dataview** — migrate via a new tagged
  view-descriptor contract + view registry (`buildOption` returns
  `{render, props}` rendered by a registered React view instead of an
  ECharts option), so they're config-driven without being forced through
  ECharts.
- **Banded-bar legend panel** — show toggle + position (top/bottom/left/
  right), default on/top.
- **Per-component "show title" toggle** — hide a chart's title on the
  dashboard to reclaim its vertical space (uniform across all chart
  types). Pairs with a Text panel for custom/giant titles.
- **Text panel font sizes up to 400px** (was 48), matching the Number
  component's range so a Text-panel title can be sized to a giant Number.

### Changed

- **Client-side transform panels grouped** under one "Client Side
  Processing" section (Filters, Aggregation & Sorting, Sliding Window,
  Time Bucket as subsections).

## [0.21.0] — 2026-05-29

### Added

- **Spec-driven chart editor + renderer (Stage 2).** Line, area,
  bar, banded-bar, scatter, pie, and gauge charts now derive their
  editor fields and ECharts options from a JSON `ChartTypeSpec` plus
  a small per-type `buildOption(values, data)` render function,
  replacing the per-chart-type hand-written JSX and string-templated
  codegen. New chart options surfaced along the way: per-column stack
  + axis assignment, y-axis range (min/max/log scale), tooltip mode,
  y-axis thresholds (markLine / visualMap), and sampling.
- **Number chart type restored to the picker.** `chart.number` is
  now registered in the backend type registry; it had been missing
  since the registry was introduced, so the catalog filtered it out
  of the selector.

### Changed

- **Chart type selector** redesigned to a card grid of icon-above-
  label tiles (matching the control type selector), all types in one
  flowing grid.
- **Dual-axis is now an explicit choice.** Adding a second y-column
  no longer auto-engages a second axis — the dual-axis toggle defaults
  off and only turns on when the user flips it. (Pre-existing
  two-column charts that relied on the old "2 columns ⇒ dual-axis"
  convention render single-axis until the toggle is set.)

### Fixed

- **Inline chart editor closed silently while dirty.** The
  discard-changes confirmation in `ComponentEditorModal` was wired up
  but never triggered; cancelling/closing a dirty editor now prompts.
- **Saved dual-axis charts could render single-axis.** The dual-axis
  flag is persisted on `options.multipleYAxis` but the renderer only
  read `data_mapping.multiple_y_axis`; the renderer now reads both, so
  an explicit dual-axis toggle survives a save round-trip.
- **Live data streams died silently on access-token expiry.** SSE and
  WebSocket connections bake the token into their URL at open time and
  can't refresh it in flight, so streams (MQTT, ts-store push, Frigate
  alerts, AI chat) stopped ~15 min in. The API client now refreshes the
  token proactively before expiry and reconnects open streams onto the
  fresh token. (Regular requests already auto-refreshed and retried.)

## [0.20.1] — 2026-05-27

### Fixed

- **SQL / EdgeLake / Prometheus / API queries failed with
  "query is required."** ComponentEditor's `fetchPreviewData`
  was POSTing the Query object flat (`{raw, type, params}`)
  instead of wrapped in `{query: {raw, type, params}}` as the
  server expects. Gin's JSON binder accepted the flat shape
  with `Query=zero` and the adapter rejected. tsstore silently
  masked the bug by falling back to "newest" + default row cap
  when `raw` was empty.
- **EdgeLake Raw mode rejected every query with "database
  parameter is required for EdgeLake queries."** Visual mode
  collected the database via `EdgeLakeQueryBuilder` but Raw
  mode had no field. Raw mode now exposes a Database `<Select>`
  populated from `list_edgelake_databases`, half-width, above
  the SQL textarea.
- **tsstore custom-code charts rendered "No data available"
  in Preview.** The editor's chart-load logic only restored
  `tsstoreQueryType` / `tsstoreLimit` when
  `query_config.type === 'tsstore'`, but agent-built charts
  save `type: "api"` while still using the tsstore DSL on
  `raw`. Dispatch now reads the raw-string shape
  (`since:DURATION` / `newest` / `oldest`) instead.
- **Custom-code mode showed a misleading Details tab.** Hidden
  entirely when `use_custom_code` is on; tabs are Preview /
  Code only. The connection + query are already shown inline
  inside the custom code, and the Details tab's Fetch Data
  button doesn't drive custom code anyway.
- **ControlEditor UI Configuration columns rendered at 37.5%
  instead of 50%.** Carbon's modern Grid is 16-column at lg+,
  so `Column lg={6}` was 6/16 not 6/12. Override the grid
  container to 12 columns inside `.ui-config-section` so
  `lg={6}` = 50%, `lg={4}` = 33%, `lg={3}` = 25% — without
  rewriting 27 Column instances.
- **EdgeLake Raw mode showed a generic SQL placeholder** that
  didn't match the bare-SQL form the adapter wraps. Placeholder
  updated to bare SQL.

### Changed

- **DisplayEditor tile treatment** consistent with the chart
  side. Display Type tile + Frigate Alerts / Frigate Camera /
  Weather config tiles all use the shared `.mapping-section`
  bordered card. Tiles cap at 600px (half the editor
  reference width); form controls inside cap at 580px so
  they have a slight inset from the card padding.
- **ControlEditor tile treatment** matches DisplayEditor.
  Control Type, Connection, Command Configuration, UI
  Configuration all wrapped in `.mapping-section` at 600px.
- **ControlEditor Connection section** now mirrors the
  chart-page picker — H4 header + hover `(i)` Tooltip
  exposing the connection's description, hidden-label Select,
  tag chips beneath (type chip + user tags with a Toggletip
  "+N" overflow when more than 4 chips).
- **ControlEditor Command Configuration** replaced Carbon Grid
  + Column with a flex stack. Device Topic combobox no longer
  truncates inside the narrow tile.
- **ControlEditor Command Configuration empty-state.** Shows
  "Select a connection first." when no connection is
  selected — before, the legacy non-MQTT command form
  (Action / Target / Payload Template) was showing by default
  regardless of control type.

## [0.20.0] — 2026-05-27

### Added

- **Dashboard Assistant (chat agent).** A third AI agent surface, a
  persistent chat sidecard reachable from a header launcher.
  Where the existing Component AI agent lives inside the editor
  and is scoped to one component, the assistant operates across
  the deployment — connections, components, dashboards,
  namespaces. Tiered tool surface: Tier-A tools always loaded,
  Tier-B tools revealed via `describe_tool`. Large tool results
  stored server-side and summarized inline; the agent fetches
  the verbatim payload via `get_full_result` only when it needs
  it. Two-switch gate (`ANTHROPIC_API_KEY` env at deployment +
  the user's `design` capability); the `assistant.enabled`
  admin setting acts as a master kill-switch that defaults to
  on, flip it off to disable the feature deployment-wide.
- **Surface context.** The assistant sees the user's current
  mode (VIEW / EDIT), surface (DASHBOARD / COMPONENT /
  CONNECTION), panel list, and active edits. The agent refuses
  to `update_*` a surface the user is mid-editing.
- **Layout-planning workflow in the assistant's system prompt.**
  Probe data → pick canvas from `get_type_catalog` → outline
  sections → use text-header panels → size by role → create
  components THEN dashboard. Replaces the prior "build it"
  framing that produced sparse layouts.
- **Per-type connection guidance (shared).** The
  `connectionguidance` package now keys on the registry type
  ids (prior ts-store key was unreachable). ts-store guidance
  rewritten with the REST DSL reference (`newest` / `oldest` /
  `since:` / `range:`), default row caps, SQL silent-downgrade
  trap callout, and json / schema / text store-data-type
  variants.
- **Guidance bundled on `get_connection` /
  `get_connection_schema`** in `internal/ai/toolops`. External
  callers (MCP, dashboard-agent CLI, future surfaces) see the
  same cheat sheet alongside the connection or column data.
- **New `GET /api/registry/connections/{typeId}/guidance`
  endpoint.** Surfaces the same text to the human UI; legacy
  short types (`tsstore`, `mqtt`, `sql`) are normalized
  server-side to their registry ids so older callers keep
  working.
- **`ConnectionGuidanceHint` React component.** Renders the
  per-type cheat sheet beside the connection picker in the
  ComponentEditor and on the ConnectionDetailPage as a
  Tooltip-driven (i) hover hint.
- **Catalog exposes `layout_dimensions[]`.** Server computes the
  cell-grid budget for each preset (matching the viewer's fit
  math) so the assistant picks deployment-correct preset names
  instead of guessing canonical ones.
- **Server-side auto-codegen on `create_component`.** When an
  external caller creates a component with `use_custom_code=false`
  and a canonical `chart_type` but no `component_code`,
  `ComponentService.CreateComponent` writes the raw chart
  template server-side. Closes a footgun where agent-built
  charts rendered as "Add" buttons until manually opened + saved.
- **Conversation export (Markdown / JSON).** Cog popover on the
  assistant sidecard exports the active conversation locally.

### Changed

- **ComponentEditor restructured.** "Connection" tab renamed
  "Details". The connection picker and per-type guidance now
  share the Details tab inside `.mapping-section` cards. The
  connection description moves into an (i) hover Tooltip
  alongside the Connection label.
- **Header form pairs Chart Name + Title** (1/2 + 1/2) and
  **Namespace + Tags** (1/4 + 3/4); Description spans the full
  reference width. Frees several rows of vertical space.
- **Chart Type tile and Query / Data Mapping sections** all use
  the shared bordered-card treatment with consistent labeled H4
  headers.
- **Full-width yellow warning above DATA MAPPING** when no
  sample is loaded — clicking "Fetch Data" in the warning runs
  the same handler as the Query section's header button.
  Warning subtitle is connection-aware (SQL/EdgeLake lists only
  Data Mapping; other types list Data Mapping + Filters +
  Aggregation + Sliding Window).
- **Filters / Aggregation / Sliding Window hidden for SQL and
  EdgeLake.** The query language already expresses what those
  sections do; the redundant UI added cognitive load without
  earning its keep. Streaming + REST + Prometheus + MQTT keep
  them.
- **Unified "Fetch Data" button label** across every connection
  type (MQTT mid-capture keeps its dedicated "Stop Capture"
  affordance).
- **Pre-fetch + modify hints normalized** ("No filters
  configured." / "Fetch data to modify filters.") across Data
  Mapping / Filters / Aggregation / Time Bucket. Three
  duplicate `.run-query-hint` SCSS rules consolidated.

### Fixed

- **Drag-frame surface-registration storm** in the dashboard
  viewer. The assistant-surface memo's dep was the live panels
  array; every `setEditablePanels` during drag triggered a
  JSON.stringify + provider re-render at 30+ Hz. Fixed by
  keying the memo on a stable signature (geometry doesn't go
  into the payload, so the memo no-ops while only x/y/w/h
  change).
- **`Intl.DateTimeFormat` allocation hot path.** A chart that
  renders 100 timestamps per refresh tick was constructing 100
  fresh ICU formatters; `formatTimestamp` now caches formatter
  instances per (preset, locale, timezone). Hit ~7s out of 15s
  on the Pi sensehat dashboard's profile.
- **`useAssistantSidecardState` 401 on cold load.** Hook fired
  its `/api/config/user/:id` GET before the auth bootstrap
  completed. Now gates on `apiClient.getAccessToken()` and
  re-fires on `apiclient-authenticated` event.
- **`get_full_result` infinite cycle.** The chat agent's
  result-store re-summarized the meta-tool's payload, producing
  a new result_id the agent then chased. One-line exclusion in
  the agent loop.
- **Loop detector + raised maxTurns.** Builder workflows need
  10-15 turns; previous cap of 8 cut multi-component builds
  short. New cap is 50, with a duplicate-tool-call fingerprint
  detector as the structural defense.
- **NamespacePicker visibility.** Gated on Design capability
  so view-only users don't see authoring affordances.

### API

- New: `GET /api/ai/availability` — exposes `enabled`,
  `component_agent_enabled`, `chat_agent_enabled`.
- New: `POST /api/ai/sessions` (kind=chat),
  `GET /api/ai/sessions/:id/ws`,
  `POST /api/ai/sessions/:id/save`, etc. — chat-agent surface.
- New: `GET /api/registry/connections/{typeId}/guidance` —
  per-type query-config guidance.
- Changed: `GET /api/registry/catalog` (and `.md`) now include
  `layout_dimensions[]`.

### Migration

Existing components created by external callers with empty
`component_code` continue to render the raw template until they
are opened + saved in the editor (the per-column substitution
that `ComponentService.CreateComponent` doesn't do today). The
proper fix — share a single codegen between editor and server
— is captured in `chart-codegen-consolidation-todo` for a
future release.

## [0.19.6] — 2026-05-26

### Added

- **Snippets panel (generic, iTerm-style).** A right-hand
  saved-commands library inside the EdgeLake terminal page. User
  snippets are private; global snippets are visible to everyone and
  editable only by Manage-capable users. Single-click pastes the
  command into the terminal input; double-click pastes and runs.
  Tags become flat folders — a snippet with multiple tags appears
  under each.
- **Six EdgeLake starter snippets** seeded on first boot of any
  deployment that doesn't already have globals for the
  `edgelake-terminal` context: `GET STATUS`, `GET CONNECTIONS`,
  `GET SERVERS`, `TEST NETWORK`, `BLOCKCHAIN GET OPERATOR`,
  `SET DEBUG ON`. Admins who delete a starter keep it deleted.
- **iTerm-style snippet search.** `title:foo`, `text:foo`, `tag:foo`,
  `-foo` negation, `foo|bar` OR, AND-by-default across tokens. Help
  popover behind a `?` icon explains the operators.
- **Generic-by-design snippets API.** New collection + endpoints
  (`GET/POST/PUT/DELETE /api/snippets`) keyed off a `context` field
  so future surfaces (MQTT publisher, ad-hoc SQL tool) can mount the
  same panel without bleeding snippets across. Design in
  `docs/design-notes/snippets-panel.md`.
- **Colorized JSON response renderer in the EdgeLake terminal.**
  Response bodies that parse as JSON now render as a syntax-colored,
  collapsible tree. Carbon semantic tokens for colors so the palette
  tracks the active theme.
- **Five-button JSON action bar** (top-right of every JSON body
  with more than one container): collapse-all, collapse-one-level,
  expand-one-level, expand-all, reset. The level buttons act
  uniformly on every container at the matching depth, so one click
  reveals every operator record's fields on a `blockchain get *`
  payload.

### Changed

- **EdgeLake terminal layout.** Two-column flex when the snippets
  panel is open; transcript and input column shrink to make room.
  Panel toggle lives immediately to the right of the existing Clear
  button. Panel-open state persists per user across devices.

## [0.18.3] — 2026-05-23

### Added

- **AI agent availability gating.** New unauthenticated endpoint
  `GET /api/ai/availability` returns `{ enabled: bool }` derived
  from whether the server was started with `ANTHROPIC_API_KEY`.
  A new client-side `AIAvailabilityContext` reads it once at app
  boot. When AI is disabled, the "Edit with AI" / "New with AI"
  items in the dashboard panel edit menu, the "Create with AI"
  item in the Components-page create menu, and the per-row "Edit
  with AI" wand icon in the Components list (both list and tile
  views) are hidden entirely. The `/design/components/ai/:chartId`
  route redirects to `/design/components` so stale bookmarks
  short-circuit cleanly.
- **`AIBuilderPage` code-split via `React.lazy`.** The AI builder
  is no longer in the initial JS bundle — deployments without an
  API key never download it.

### Changed

- **Copy-id button on dashboard tiles.** Forced the Carbon Tooltip
  open while the "Copied!" label is visible so the click feedback
  is actually seen (the tooltip was closing on click before the
  swap could land).
- **Chart-data modal (AG Grid)**: long column headers wrap onto
  multiple lines instead of truncating, and the header row grows
  to fit. Cell tooltips remain truncation-only via
  `tooltipShowMode="whenTruncated"`.

### Docs

- New "Dashboard commands (MQTT)" section in
  `docs/architecture/frontend.md` covering message shape, current
  frigate-alert-only scope, and the global-topic / multi-instance
  broadcast caveat. The `CLAUDE.md` admin-settings table
  cross-references it.

## [0.18.2] — 2026-05-22

### Added

- **ts-store alert rule wizard reorganized**: Name → Type → Store →
  Send-to → Condition → Policy → Target, with Cancel / Save in the page
  header to match the Connection and Component editors.
- **MQTT alert sink**. New "Type" radio (Webhook or MQTT). MQTT sink
  picks an MQTT-type connection for broker credentials; topic
  auto-prefills to `trve/alerts/<rule-name-slug>` and is overridable;
  QoS 0/1/2 selectable. WebSocket sink intentionally omitted (alerts
  and telemetry would mix on the same socket).
- **Restart-policy radios** on alert rules with an optional max-replay
  window. Defaults preserve old behavior ("start from now, no replay").
- **View-only alert-rule details page** (eye icon on the list) renders
  the editor layout with every field read-only — replaces the previous
  in-place modal.
- **`control` capability**. Independent of `view`; gates the
  control-execution endpoints (button presses, toggles, sliders,
  Frigate "Mark Reviewed"). Existing humans are backfilled to preserve
  behavior; system users default to read-only with an opt-in "Control"
  checkbox for interactive kiosks. View-mode controls render disabled
  with a tooltip when the user lacks `control`; the server enforces
  with a route rule on `POST /api/controls/:id/execute`.
- **Kiosk mode via URL payload**. `?dashboards=id1,id2,id3` locks a
  session to a specific dashboard set in a specific order. URL is
  cleaned after read; cached in sessionStorage so reloads keep the
  lock. Tile picker shows only the locked set with a purple
  "Kiosk mode" badge; the viewer's prev/next arrows walk only the
  locked set. `?clearKiosk=1` resets.
- **Dashboard ID copy** icon next to the dashboard name on every tile
  (Design list, View tile grid, picker modal). Tooltip shows the full
  UUID; click copies to clipboard.
- **Shared `<DashboardTile>` component** with `badge` and `actions`
  slots, drag-and-drop props, descriptionMode, and onClick /
  onDoubleClick. Replaces three separate tile implementations across
  the View grid, Design grid, and the alert-rule dashboard picker
  modal. Uniform tile height regardless of description or tag count;
  reserved meta-row area with anchored bottom row for the comps + conns
  chips.

### Changed

- **Manual sort on the Design dashboards page** ("Manual (drag to
  reorder)") shares the per-user order keys with View mode — change
  order in one place, the other sees it.
- **Tile-page filters persist across navigation** (namespace, tags,
  connection, search) via sessionStorage. The viewer's prev/next
  arrows honor the filtered set.
- **DataView (table chart)** components render newest rows first by
  default.
- **Refresh affordance only when refreshable**: the toolbar Refresh
  button and "Data refresh: Ns" pill hide on streaming-only
  dashboards.
- **Prev / Next dashboard tooltips** show the keyboard shortcut
  (`⌥←` / `⌥→` on macOS, `Alt←` / `Alt→` elsewhere).
- **Connection-list display** collapsed from inline connection names
  to a "N conns" chip with a tooltip listing names (matches the
  alert-rules dedupe pattern). Component count on tiles only counts
  panels with a `component_id`, not total panel slots.

### Fixed

- Notification panel rendering in fullscreen, and several System Users
  page copy fixes.

## [0.18.1] — 2026-05-20

### Added

- **ts-store schema discovery from any tsstore connection** (WS or
  API, json or schema data type). Server samples the 10 newest records
  and unions their keys so the alert-rule editor can render field
  pills with drag-and-drop and click-to-insert above the condition
  textarea.
- **Zoom Slider toggle** on the line/area/bar component editor, with
  reserved `grid.bottom` room for axis labels and the slider stack.

### Changed

- **Alert-rule list collapses by backend**, so WS+API connections
  pointing at the same ts-store backend no longer show duplicate rows.
  Aggregated rule type carries a `tsstore_connection_ref` for the deep
  link.
- **`chartOptions` participates in dirty tracking** so chart-option
  toggles enable Save.
- **Sliding-window**: always renders the duration + timestamp Select
  when enabled; non-empty timestamp column is validated on save.
- **Dashboard-agent stamps the runtime namespace** on
  `create_component` / `create_dashboard` / `create_connection`, so
  `--namespace` is honored.
- **Agent prompt** adds the canonical time-axis pattern (prevents
  `formatTimestamp(NaN)` tooltips).
- **Connections list "Charts" column renamed to "Components"** to
  match the v0.11 rename.

### Fixed

- Duplicate `chartOptions` key in the dirty-state diff snapshot (lint
  caught a no-dupe-keys violation).
- Dashboards-list panel-count tooltip omits empty panels.
- Components-list namespace filter no longer treats an empty namespace
  selection as "matches every namespace."

## [0.18.0] — 2026-05-19

### Added

- **TLS skip-verify extended to every TLS-capable connection type**
  (was REST-only in v0.16.0). Same two-gate model: per-connection
  `insecure_skip_verify` flag AND server-level
  `api.allow_insecure_tls`. Now applies to MQTT, WebSocket, Socket,
  Prometheus, EdgeLake, and ts-store. Both gates must be true for
  verification to be skipped.
- **Generic primitive setting editor**. Settings without a bespoke
  modal (e.g. `auth.access_token_ttl_seconds`,
  `extensions.tsstore_alerts.enabled`) now auto-detect
  boolean/number/string from `typeof setting.value` and render the
  appropriate Carbon input. Future primitive settings added to
  `user-configurable.yaml` become editable without UI follow-up.

### Changed

- **Manage → Settings table-body scroll**. TableContainer is height-
  bounded with a sticky `thead`; the body scrolls inside the page
  shell instead of pushing the page past the viewport.
- **AI agent prompt rendering rules tightened**: titles render as an
  HTML div outside `<ReactECharts>` (not via `option.title`), and the
  canonical `grid.top` guidance tightens from 60 to
  `${legend ? 35 : 10}`. AI codegen also restored — `title` was
  missing from the chart-code useMemo deps, so title edits weren't
  regenerating the component code.
- **AI configure-first hallucination guard**. Configure-first rule
  now names its limits explicitly ("no tool for y-axis min/max, no
  tool for log scale, no tool for custom tooltip formatters"). New
  tool-call self-check requires the agent to verify each call's
  params actually addressed the user's request, with three PASS/FAIL
  examples. `set_custom_code` rule loosened for the no-tool-exists
  case.

### Fixed

- **AI draft create dropped fields**. `AISessionService.CreateSession`
  built a new draft from the latest final but only copied a hand-listed
  subset, so Title, Namespace, ComponentType, ControlConfig, and
  DisplayConfig all landed as zero values. Now copies every
  user-visible field.
- **AI editor 409-loop**. When an orphan draft existed,
  `POST /api/ai/sessions` returned 409 and the page's start-on-mount
  effect kept retrying forever. `useAISession` now keeps `startingRef`
  set on 409 specifically so the effect can't redrive.

## [0.17.8] — 2026-05-16

### Security

- **docker-compose.prod.yml / docker-compose.deploy.yml** now set
  `ENV=production` and `DASHBOARD_AUTH_ALLOW_LEGACY_GUID=false` on the
  server service. Previously they inherited the dev config-merge
  fallback because neither set those vars — anyone running them from a
  fresh clone got a server that accepted `X-User-ID` auth at
  `/api/auth/session`. `docker-compose.yml` (local dev) is unchanged.

### Added

- **`BUILDING.md`** at repo root: source-build instructions for
  evaluators / customers / contributors. Covers prereqs, one-shot
  local-platform build, multi-arch build matching the published
  images, image contents, sha256 verification against the published
  image, building only the Go binary without Docker, reproducible-
  build notes, and troubleshooting.

## [0.17.7] — 2026-05-16

### Changed

- **Favicon swapped to Carbon `ChartMultitype` glyph** (Apache 2.0)
  from `@carbon/icons-react`. The previous `brain.svg` was purchased
  with personal-use rights only — not redistributable under Apache
  2.0. Same icon Carbon already uses in the in-app header logo, so the
  favicon and header now match. Unused sourced SVGs removed from
  `images/`.

### Fixed

- **ComponentEditor Connection dropdown empty on hard refresh.**
  `fetchDatasources` and the preview-query path used raw `fetch()`
  without auth headers; under session-token middleware those 401'd.
  Swapped to `apiClient.getConnections()` and
  `apiClient.queryConnection()` so the access JWT (or API key)
  attaches automatically.

## [0.17.6] — 2026-05-16

### Security

- **`LegacyGUIDIdP` gated behind `auth.allow_legacy_guid`** (default
  `false`). Previously the X-User-ID / `?user_id=` IdP was registered
  unconditionally. Override channels: base `config.yaml` is false (the
  secure default); `config.development.yaml` sets true for local dev;
  `DASHBOARD_AUTH_ALLOW_LEGACY_GUID` env var overrides per-deployment.
  Server logs the posture on boot.

## [0.17.5] — 2026-05-16

### Fixed

- **Bootstrap race on hard refresh of design pages**. `App.jsx` did
  `getUsers()` BEFORE `createSession()`, so the directory call 401'd
  during the brief window before the access token was minted. Moved
  `getUsers()` to AFTER `createSession()`. Also fixed
  `EnabledTypesProvider`'s initial `getRegistryCatalog()` firing above
  the route tree — it now skips when no credential is set and listens
  for `apiclient-authenticated` (dispatched by `apiClient.setAccessToken`
  / `setApiKey` on no-cred → has-cred transitions).

### Changed

- **`docs/architecture/auth-modes.md` fully rewritten** for the
  v0.17.x model: two-layer architecture diagram, bootstrap funnel +
  IdP registry, session service (issue / refresh / revoke / admin
  TTLs), authentication middleware shape-dispatch, authorization with
  `DoesUserHavePriv` + view-as-floor + route-rules table + path-param
  authz pattern, client-side credential precedence, Adding-a-new-IdP
  template against the new `IdentityProvider` interface.

## [0.17.4] — 2026-05-15

### Security

- **Bundle export and editor GET now use distinct sanitizers.**
  `SanitizeForAPI` passes the `SecretMaskedValue` sentinel (editor
  round-trip: empty=no secret, `********`=keep, anything else=replace).
  `SanitizeForExport` passes `""` — bundles never carry secrets in any
  form.
- **Import-create path now strips placeholder secrets**
  (`stripPlaceholderSecrets()`) before insert, so leftover `********`
  literals from old bundles don't land in the DB and produce confusing
  upstream errors like ts-store's "invalid API key format."
- **Import-update path now preserves every secret from the existing
  record** (`preserveAllSecretsFromExisting()` instead of
  `preserveSecrets()`) — bundles can never clobber existing credentials,
  even when an explicit `""` is in the bundle.
- **New migration `strip_literal_secret_sentinels_v1`** walks every
  connection record and clears any secret field that literally equals
  `********`. Cleans up wreckage from prior buggy imports on next boot.

## [0.17.3] — 2026-05-15

### Fixed

- **Clerk Sign-Out menu item restored.** After the v0.17.0 bootstrap
  collapse, `ClerkLegacyIDBridge` stopped firing the
  `clerk-user-resolved` event because it tried to call `/api/auth/me`
  BEFORE the access token existed → 401 → `synced=true` → no event →
  `clerkActive` stayed false → `AccountMenu` received
  `onSignOut=undefined`. The bridge was redundant after the refactor
  and now broken — dropped. `App.jsx` snapshots `tokenProvider` before
  `createSession` runs and flips `clerkActive=true` after success.

## [0.17.2] — 2026-05-15

### Changed

- **API key takes precedence over JWT on every request.** Kiosks
  authenticate with an API key in localStorage; the v0.17.0 JWT-pair
  lifecycle (15-min access, 7-day refresh) was the wrong mechanism for
  a never-die display — a >7-day network outage would expire the
  refresh and kill the kiosk. Now `apiClient.request()`,
  `streamAuthQuery()`, and the 401-retry-with-refresh path all prefer
  `this.apiKey` over `this.accessToken` when set. Browser users
  without a personal API key are unchanged.

## [0.17.1] — 2026-05-15

### Fixed

- **API-key bearers no longer rejected.** The v0.17.0 middleware only
  accepted access JWTs, so ts-store webhooks, dashboard-agent, and any
  caller using a `trve_…` API key as a Bearer were rejected.
  Middleware now shape-dispatches on the bearer: `trve_…` validates
  against `api_keys`, anything else verifies as our access JWT. Both
  human-minted keys and admin-minted system-user keys take this path
  identically.
- **Malformed bearer no longer panics.** `jwt.VerifyToken` was
  unconditionally dereferencing `parsed.Claims` and panicked on garbage
  input. Guarded both that site and the `parsed.Valid` check below;
  failures return 401 instead of 500.

## [0.17.0] — 2026-05-15

### Added

- **Session-token unification.** Replaces the four-channel credential
  zoo (Bearer API key, Bearer JWT, X-User-ID, `?user_id=`) with a
  signed access+refresh JWT pair, issued at bootstrap and accepted by
  every transport (REST, SSE, WS). Every authz check is a synchronous
  claim check via `DoesUserHavePriv(claims, needed)` — no DB roundtrip
  on the hot path.
- **Pluggable `IdentityProvider` registry** at the bootstrap endpoint
  (`apikey`, `clerk`, `legacy-guid`). New IdPs are one-file additions.
- **New auth endpoints**: `/api/auth/session` (bootstrap),
  `/api/auth/refresh` (rotation with family-replay detection),
  `/api/auth/logout` (revoke family). Refresh tokens ride an httpOnly
  cookie scoped to `/api/auth`.
- **Admin-settable TTLs**: `auth.access_token_ttl_seconds` (default
  900 / 15min) and `auth.refresh_token_ttl_seconds` (default 604800 /
  7days).
- **SSE / WebSocket transports carry `?st=<accessToken>`** since
  EventSource and WebSocket can't set headers. Single helper formats
  the fragment.

### Changed

- **`view`-as-floor authz default.** Routes without an explicit
  capability rule now require `CapabilityView`. Webhook-only system
  users (`capabilities=[webhook]`) cannot snoop the read surface; they
  hit `/api/webhooks/*` only. `CreateSystemUser` no longer force-injects
  `view`.
- **View mode in the ModeToggle gated on `can_view`** (previously
  hidden for view-only users on the theory they couldn't switch
  anywhere — wrong).
- **`/` default route cascades by permitted capability**: view first,
  then manage, then design.

## [0.16.10] — 2026-05-15

### Fixed

- **Bell panel "Clear all" now clears connection/server notifications.**
  `clearAll` was routing through `HYDRATE` with only pinned rows in the
  payload, which intentionally preserves local-only rows
  (those without `alertId`). Connection-unreachable and server-
  unreachable notifications never acquire an `alertId` — so they stuck
  forever. New `CLEAR_UNPINNED` reducer action drops every unpinned
  row regardless of origin.

## [0.16.9] — 2026-05-14

### Added

- **Bell-row alert deep link.** When an alert carries a `dashboard_id`
  (decoded server-side from the rule's `external_ref` in v0.16.5's
  Phase 2 step 1), the bell row renders an "Open dashboard" button
  (Launch icon) that closes the panel and navigates to
  `/view/dashboards/<id>`. Does NOT auto-mark the alert seen — dismiss
  stays explicit.

### Changed

- **"Connection unreachable" notifications identify the connection.**
  When the name cache misses, the subtitle now reads
  "Connection abc12345 did not respond..." (UUID prefix) instead of the
  generic copy, and fires `getConnection()` in the background to
  populate the cache.

## [0.16.8] — 2026-05-14

### Fixed

- **Kiosk SSE auth.** API-key-only kiosks (no GUID in URL, no Clerk
  session) lost their default-dashboard redirect, star, and weather /
  garage tiles after v0.16.5's auth-required default. Two fixes:
  `App.jsx` Tier-0 bootstrap now calls `apiClient.setCurrentUser`
  after `/auth/me` resolves; `streamConnectionManager` and
  `ComponentEditor` (MQTT capture) prefer `?token=<apiKey>` over
  `?user_id=<guid>` when building SSE URLs. Pattern points at the
  session-token unification work that landed in v0.17.0.

## [0.16.7] — 2026-05-14

### Security

- **`/api/config/user/:user_id` now self-only.** New `requireSelf`
  guard at the handler enforces `caller.GUID == path user_id` for GET
  and PUT. Admin cleanup on user delete flows through
  `UserService.DeleteUser`, which cascades to
  `ConfigRepository.DeleteUserConfig` directly (not via this HTTP
  surface).

### Fixed

- **`ViewDashboardsPage` and `ViewModeNav` raw fetches**. Both pages
  called `fetch()` directly against `/api/dashboards`; raw fetch sends
  no `Authorization` / `X-User-ID`, so under the auth-required default
  the kiosk silently got 401 → empty list → no tiles → no place to
  render the star. Swapped both to `apiClient.getDashboards()`.

## [0.16.6] — 2026-05-14

### Fixed

- **Bootstrap Tier-3 lookup**. The SPA reads
  `/api/settings/default_browser_user_guid` before identity is
  resolved, so kiosk-style `?key=trve_…` deployments could
  auto-identify as the admin-configured default. Per-key settings
  GETs are now explicitly `Public:true`. Bonus: closed a latent
  write-escalation — `PUT /api/settings/<key>` was passing the
  auth-required default with no capability check. Now Manage-only.
- **Frigate camera widgets**. `<img src=…>` and `<video src=…>` fetch
  without an `Authorization` header, so the auth-required default
  returned 401 every second in the widget retry loop. Explicit
  `Public:true` for the whole `/api/frigate/` GET surface. POST stays
  gated. Trade-off: knowing a `connection_id` UUID is sufficient to
  read media, so deployments must rely on perimeter access control
  (tailnet, LAN, VPN).

## [0.16.5] — 2026-05-13

### Security

- **`/api` routes now require authentication by default.** Routes
  without an explicit `RouteCapability` rule were allowing
  unauthenticated callers — `/api/dashboards`, `/api/connections`,
  `/api/alerts`, `/api/components`, `/api/devices`, `/api/namespaces`,
  `/api/registry`, `/api/tags`, `/api/events/stream` and ~10 more
  reads were open to anyone who could reach the port. `Authorize` now
  treats "no rule" as "authenticated user required, no specific
  capability." Public exemptions are explicit and limited to the
  bootstrap chain (`/api/health`, `/api/auth/me`,
  `GET /api/config/system`).

### Fixed

- **Bootstrap default-dashboard redirect** now waits for identity to
  resolve, so kiosk-style `?key=trve_…` auth loads the user's own
  configured default rather than racing to the alphabetical-first
  dashboard.

### Added

- **`external_ref` pass-through on ts-store alerts** (Phase 2 step 1).
  Dashboard ingests the field verbatim and opportunistically decodes
  the JSON dashboard convention (`{"dashboard_id":"<uuid>"}`) so
  future bell-row deep links have the data ready.

## [0.16.4] — 2026-05-13

### Added

- **Alert persistence.** ts-store webhook alerts now persist to a new
  `alerts` collection. The bell hydrates from there on app load so
  alerts fired while nobody was watching aren't lost. Visibility is
  "first reader clears it for everyone" with a per-record pin
  override — anyone can pin to keep an alert visible for other users,
  anyone can unpin. Records expire 30 days after receipt via a
  MongoDB TTL index. New routes: `GET /api/alerts`,
  `POST /api/alerts/:id/seen`, `POST + DELETE /api/alerts/:id/pin`.
- **Notification bell in fullscreen.** The App-level header is hidden
  in fullscreen, which used to hide the bell too. The bell now also
  renders in the viewer toolbar when fullscreen is on (and only then).

### Fixed

- **Copy-to-clipboard fallback** (`utils/clipboard.js`).
  `navigator.clipboard.writeText` is only available on secure contexts
  (HTTPS / localhost); the homelab runs over plain HTTP so the system-
  user API-key copy button (and the Prometheus / SQL query-builder
  copy buttons) silently failed in deployed use. New helper wraps the
  modern API with a hidden-textarea + `execCommand` fallback.

## [0.16.3] — 2026-05-12

### Changed

- **`Mint` renamed to `Generate`** in the system-user key flow to
  match the rest of the dashboard's API-key UI surface. UI copy,
  doc-comments, and Swagger summaries.

## [0.16.2] — 2026-05-12

### Added

- **Capability selector on the New System User modal.** Operators can
  mint a tighter-scoped key when an integration doesn't need to
  receive inbound webhooks. `view` is locked on; `webhook` is a
  checkbox defaulting on; `design` and `manage` stay hidden in the
  modal but are accepted on `POST /api/system-users` for the rare
  legitimate case. System-user cards now show capability chips (the
  webhook chip is blue).

## [0.16.1] — 2026-05-12

### Added

- **ts-store alert webhook receiver (Phase 1).** External services
  `POST /api/webhooks/tsstore/:connection_id` with a Bearer token
  issued to a system user; the dashboard validates routing, publishes
  to an in-process event hub, and fans the event out to every logged-
  in browser via SSE for surfacing in the notification bell.
- **System users** — new non-interactive `User.Kind`. Admins create
  them to own API keys for inbound integrations. No interactive
  sign-in path; IdP/Clerk and X-User-ID both reject. Manage → System
  Users page exposes the full lifecycle (create, delete, mint key,
  revoke key) with a one-time-reveal token modal.
- **Explicit `webhook` capability.** Humans don't get it by default;
  system users do at creation time. `/api/webhooks/*` is gated on it
  so the contract is self-documenting.
- **Event hub + SSE** — in-process pub/sub; each browser opens
  `/api/events/stream` once and dispatches `alert` events onto the
  existing `NotificationContext.addNotification` (bell panel only —
  no corner toast in Phase 1).

## [0.16.0] — 2026-05-11

### Added

- **REST API adapter TLS skip-verify** with a strict two-gate opt-in.
  Deployment-wide kill switch (`api.allow_insecure_tls` in
  `config.yaml` or `DASHBOARD_API_ALLOW_INSECURE_TLS` env, default
  false), AND a per-connection `insecure_skip_verify` toggle on the
  api.rest config (default false, surfaced in the UI only when the URL
  begins with `https://`). Both gates must be true. Single
  `BuildAPIHTTPClient` helper centralizes `http.Client` construction
  so the registry-path adapter, the legacy `APIDataSource`, and the
  connection-test service all honor the same TLS posture.

## [0.15.2] — 2026-05-11

### Security

- **`/api/users/*` Manage-only.** Every method on `/api/users/*` now
  requires the Manage capability. There is no self-management UI
  today, so no reason for non-admin callers to ever hit those routes.
  Knowing a GUID or Mongo `_id` is not a permission to read another
  user's record.

### Changed

- **`/api/auth/me` carries self-identity.** Response gains `id`, `guid`,
  and `active` alongside capabilities — a single call, no follow-up
  directory lookup. App bootstrap refactored to `resolveSelf()` on
  every identity tier. Stale admin-default GUIDs that no longer
  resolve are cleared from localStorage instead of being persisted as
  dead `X-User-ID` headers.

## [0.15.1] — 2026-05-11

### Security

- **`/api/config/system` returns only whitelisted public keys** (today:
  `current_layout_dimension`). Other keys, including any future
  admin-set values, are dropped from the response.
- **`/api/users` (list-all) requires Manage.** Single-user reads
  (`/:id` and `/by-guid/:guid`) stay open to any authenticated caller
  but redact email / Clerk linkage / capabilities for non-Manage.
- **New `GET /api/users/by-guid/:guid`** lets the SPA bootstrap resolve
  a localStorage or admin-default GUID claim into a User record
  without going through the Manage-only list endpoint.
- **`/api/settings` (list-all) requires Manage.** Per-key reads
  (`/api/settings/:key`) stay open because View/Design code reads
  individual runtime values on every page load.

## [0.15.0] — 2026-05-11

### Added

- **AI builder configure-first rendering.** When the agent finishes a
  session without calling `set_custom_code`, the preview pane and save
  handler now materialize the same React component code that the
  manual `ComponentEditor` would emit. AI-built and human-built
  components render identically.
  `generateComponentCodeFromConfig` builds runnable component code
  from `query_config`, `data_mapping`, `options`, `parser`, and the
  sliding window — including ts-store streaming variants — and
  persists it on save.

### Changed

- **`ComponentEditor` custom-code mode keeps the Connection tab
  visible** (connection still governs runtime data shape), with the
  no-longer-load-bearing data-mapping and chart-options subsections
  hidden inside that tab.
- **App shell handles off-mode routes** (`/account/*`) correctly: the
  mode pill is unlit and the side-nav is hidden.

## [0.14.9] — 2026-05-10

### Added

- **Connection filter on the Select Component modal** — mirrors the
  Design-mode component-list page's filter so picking a component for
  a dashboard panel can scope by data source. Fans out across
  `connection_id` / `display_config.frigate_connection_id` /
  `mqtt_connection_id`.

## [0.14.8] — 2026-05-09

### Added

- **Tile views show a `NamespaceChip` on every entity card.** Added
  to Design-mode dashboards / connections / components tile views,
  the View-mode dashboard tile grid, and the Select Component modal.
- **Type-filter dedup**: `ComponentsListPage` now consumes the shared
  `TypeHierarchyFilter` widget instead of reimplementing it inline
  (~250 lines removed). `frigate_alerts` and `banded_bar` were
  missing from the inline copy — both now flow through automatically
  since the catalog lives in one place.

### Changed

- **`UserService.DeleteUser` cascades to API keys and per-user
  `app_config` rows**, so deleted users can't leave live API tokens
  resolving to a missing `user_id`. Admin UI confirmation spells out
  the consequences up front.
- MCP `create_dashboard` / `update_dashboard` tool descriptions now
  document the native `text_config` panel schema (content,
  display_content, size, align).

### Fixed

- Type-filter trigger styled to match Carbon MultiSelect neighbors
  (`--cds-field` fill + 1px border).
- Dashboard rename inline input grows up to 720px wide on the viewer
  toolbar.
- `ComponentEditorModal` pins `scrollTop` on `focusin` so Carbon's
  implicit focus-scroll doesn't re-center buttons under the cursor.

## [0.14.7] — 2026-05-07

### Added

- **Banded bar (Levey-Jennings) chart type** with four visual styles
  (`time_series` + three column variants) and a per-row mean / ±1/±2
  SD data contract.
- **AI agent shifted to configure-first**; `set_custom_code` is
  last-resort. Guardrails: `chart_type` validation,
  `update_component_type` refuses changes on populated components,
  `formatTimestamp` enum validated. `update_data_mapping` accepts
  `band_columns`. Y-axis cap exempted for `banded_bar` / `dataview`.
- **ts-store streaming default backfill = newest 100 records.**
- **New aggregation-and-filtering architecture doc.**

### Fixed

- **PNG export composites ECharts canvas with native Canvas 2D
  `fillText` for the title** — html2canvas's text shaper was
  stretching titles.
- **Data-table modal**: AG Grid `valueGetter` for dot-key columns,
  timestamp hoisted to first column, time format honors chart's
  `x_axis_format`, gauges now get the data-table action.
- **`useData` column-union**: streaming records can grow the column
  set without dropping prior rows.
- **`DynamicComponentLoader` translates parser keys** snake_case →
  camelCase.

## [0.14.6] — 2026-05-05

### Changed

- **AI guardrails.** Refuse `update_component_type` changes on
  already-populated components (the most common failure mode is the AI
  silently converting the user's chart into a control or display on an
  ambiguous prompt). Refuse `chart_type` writes when the value isn't a
  known chart subtype, or when the component isn't a chart. New enum
  on `update_data_mapping.x_axis_format` so the AI can't ship invented
  presets through the API. System prompt expanded with
  "Refining vs. converting existing components" and explicit
  callouts that the three component-type subtype namespaces don't
  cross over.
- **`useData` injects a default backfill** (`{raw:'newest', limit:100}`)
  for ts-store streaming connections when the caller doesn't pass one.
  Fills the chart immediately instead of leaving it blank until the
  next push arrives. Caller can opt out with `backfill: false` or
  override with explicit value.
- **Removed the dashboard switch-indicator overlay popup.** Predates
  the toolbar prev/next/home arrows.

### Fixed

- **`formatTimestamp` default branch falls back to `chart_time`** (time
  only) instead of `toLocaleString` (date + time), and emits a one-time
  `console.warn` naming the bad preset.

## [0.14.5] — 2026-05-04

### Added

- **Hoverable list-page counts.** Panels column on dashboards / Charts
  column on connections / Dashboards column on components all show
  named-item lists in their tooltips (with `(empty panel)` /
  `(missing component)` placeholders so the count stays honest). New
  global `.tooltip-multiline` class preserves embedded `\n` line breaks
  via `white-space: pre-line`.

### Changed

- **Column reorder for at-a-glance scanning.** Dashboards: Tags before
  Description. Components: Description after Type; Dashboards before
  Connection. Connections: Charts after Description.

## [0.14.4] — 2026-05-04

### Changed

- **`drop_mask_secrets` migration moved to the in-process framework.**
  v0.14.3 shipped it as a standalone `cmd/migrate-*` binary which
  forced an out-of-band `scp + ssh + exec` on prod — wrong choice for
  a simple `$unset` against one collection. New `Database Migrations`
  section in CLAUDE.md establishes the in-process framework as the
  default and documents when a standalone binary is justified
  (structural rewrites, pre-boot data conversion, multi-hour sweeps).

## [0.14.3] — 2026-05-03

### Security

- **Removed the `mask_secrets` per-connection flag.** API never returns
  unmasked credentials; secrets remain write-only over POST/PUT with
  the existing `preserveSecrets` round-trip semantics. One-shot
  migration `cmd/migrate-drop-mask-secrets` `$unset`s the legacy field
  from existing connection documents (idempotent; recorded as
  `drop_mask_secrets_v1`). (See v0.14.4 for the move into the in-process
  framework.)
- **Go toolchain bumped 1.24 → 1.26**, closing 10 reachable Go stdlib
  vulnerabilities reported by govulncheck. Dockerfile + CLAUDE.md
  prereqs updated.
- **Frontend deps**: removed unused `@antv/g2plot` + `@antv/g2`, ran
  `npm audit fix` — 15 vulns (10 high, 5 moderate) → 0.

### Added

- **`SECURITY.md` at repo root** with vulnerability reporting,
  scanning tools (`npm audit`, `govulncheck`, `gitleaks`), the
  2026-05-03 scan result, and the 3 acknowledged-unreachable Go
  advisories.

### Fixed

- **Viewer prev/next list now respects the saved sort key + direction**
  from the View Mode tile page (not just the manual drag order).
  Reloads on visibility/focus change so a sort change on the tile page
  propagates back to an already-open viewer.

## [0.14.2] — 2026-05-03

### Added

- **Referential-integrity guards on delete.**
  `DELETE /api/connections/:id` returns 409 Conflict if any components
  or devices still reference the connection. `DELETE /api/components/:id`
  returns 409 Conflict if any dashboards have a panel pointing at the
  component. Both 409 bodies include a `usage` object enumerating
  blockers so the UI can show "cannot delete — still used by N items"
  inline.

## [0.14.1] — 2026-05-03

### Changed

- **`panel.chart_id` renamed to `panel.component_id`**, completing the
  v0.11.x charts → components rename. Same data, more honest name.
  Standalone migration `cmd/migrate-panel-component-id` rewrites
  existing data; must run BEFORE deploying the new server because the
  binary won't find anything under the old field name. Also drops the
  unused `chart_id` indexes on the `ai_sessions` collection.

## [0.14.0] — 2026-05-03

### Changed

- **Connections now use UUID `_id`** instead of MongoDB ObjectID-hex,
  matching the convention used by dashboards / namespaces / users.
  Component → connection references are rewritten to UUIDs. Orphan
  refs (connection deleted) are nulled out. Bundle export/import works
  on UUIDs going forward; v0.13.x bundles do not round-trip into
  v0.14.x. Migration: standalone
  `server-go/cmd/migrate-uuid-ids/main.go` runs BEFORE the new server
  can start cleanly. Local + prod migrated 26 connections + 142
  component references.

## [0.13.3] — 2026-05-03

### Fixed

- **Refetch-without-remount for streaming-safe dashboard refresh.**
  The toolbar Refresh button and dashboard-to-dashboard navigation no
  longer force a full panel remount. Streaming charts keep their
  rolling buffer through navigation (`StreamConnectionManager`
  grace-period reconnect now works as intended), polling charts do an
  out-of-band refetch via `useData`.
- **Component expand modal**: download dropdown items no longer
  clipped; oversized charts still can't blow out the modal (overflow
  moved off the modal body onto inner panel/display wrappers).

## [0.13.2] — 2026-05-02

### Added

- **Double-click expand modal in view mode.** Double-click any chart,
  weather display, or frigate camera to open it in a large expand
  modal. The modal renders an independent live instance (streaming
  keeps streaming, polling keeps polling) and carries the panel's
  data-table + download (PNG/CSV/JSON) actions. Scales with the
  viewport on large displays.

### Fixed

- **View-mode toolbar**: refresh icon moved before the download icon
  so it groups with the refresh-pill + last-refresh text.
- **Mode toggle**: switching to View from a design-origin preview no
  longer flickers and snaps back to Design.
- **30 legacy components with empty `component_type`** backfilled to
  `chart` on local + prod databases; defensive fallback added in the
  viewer.

## [0.13.1] — 2026-05-01

### Added

- **AI builder `config` prop.** Components now receive a `config`
  prop with `{ title, name, description }`. AI-generated code reads
  `config.title` so charts track user renames automatically. `useData`
  also returns `config` as a fallback so existing AI charts that
  destructured `config` keep working without per-chart fixes. System
  prompt + tool descriptions updated to require `config`-prop usage
  and `tooltip.appendToBody` on every chart.

### Fixed

- **Frigate connection count on the Connections list** (display
  components reference connections via
  `display_config.frigate_connection_id` and `mqtt_connection_id`,
  which the previous count missed).
- **Saving a new component after picking a connection / editing data
  mapping no longer drops those edits** — fixed a stale-closure bug in
  `useImperativeHandle`'s deps array.
- **Dirty tracking covers every field `handleSave` writes** (title,
  namespace, componentType, controlConfig, displayConfig, queryType,
  tsstore/edgelake, sliding window, time bucket, parser config,
  columnAliases, visibleColumns, componentCode).
- **ECharts tooltips no longer clip at panel borders** (theme +
  template changes set `tooltip.appendToBody`).
- **Background "connection unreachable" alerts now go to the bell
  only**, not toast + bell.

### Changed

- Connection-picker double-click commits the selection.
- View-mode tile list: Reset Order button repositioned next to the
  sort dropdown.
- Dashboards list page renamed "Data Sources" header column to
  "Connections" and added a connection filter on both Design-mode
  list and View-mode tile pages.
- `ComponentEditor` "Display Title" field renamed to "Title" so the
  UI label matches the backing field name.

## [0.13.0] — 2026-05-01

### Added

- **Reset Filters icon** on all list pages + dashboard tile view +
  Select Existing Component modal.
- **Tile-mode SortMenu** (Name / Last modified / Namespace) on three
  Design list pages + the View-mode dashboard tile page (with a
  Manual option that toggles drag-reorder back on).
- **`ComponentPickerModal`** gains namespace filter, sort menu, and a
  toolbar that wraps on narrow widths.
- **Custom-code editor mode polish.** Connection tab and Chart Type
  card hidden; Code tab pre-selected; component-type selector locks
  Display/Control as disabled; banner with "Switch to Generated Code"
  action button replaces the on-entry warning modal.

### Changed

- **`TypeHierarchyFilter` groups start collapsed** — Chart's subtype
  list was long enough to push the others off-screen.
- **Save button gated on `hasChanges`** in `ComponentEditor`,
  `ComponentEditorModal`, `ComponentDetailPage`, and
  `ConnectionDetailPage` (was active on first load).
- **Embedded-component edits no longer mark the parent dashboard
  dirty** — only panel-level changes (chart_id swap, w/h growth) flip
  `editHasChanges`.

### Fixed

- **Rename-sweep stragglers cleaned up.** `ListConnections` JSON key
  `datasources` → `connections`. `TagHandler` aggregations:
  collection names `datasources` / `charts` → `connections` /
  `components` (these were nonexistent collections, so tag counts
  were always 0). `DashboardRepository` `$lookup` from `datasources`
  → `connections` (incidentally fixes the `include_connections`
  `panel_count = 0` bug).

## [0.12.0] — 2026-04-30

### Changed

- **`datasource` → `connection` rename completed across the stack.**
  The umbrella entity for an external data/device endpoint is
  **Connection** everywhere — collection, BSON field, Go identifier,
  JSON wire format, route, runtime adapter interface. The dual-tag
  hack (`bson:"datasource_id" json:"connection_id"`) that bridged
  old storage to new wire is gone. Renames span: `models.Datasource`
  → `models.Connection`; `DatasourceID` → `ConnectionID`;
  `DataSource` runtime adapter interface → `ConnectionAdapter`;
  repository, service, handler, factory, directory
  (`internal/datasource/` → `internal/connection/`),
  `IncludeDatasources` → `IncludeConnections`,
  `/api/streams/inbound/:datasourceId` → `:connectionId`,
  `BucketConfig.DatasourceID` → `ConnectionID`, etc.
- **Collection `datasources` → `connections`.** Field
  `datasource_id` → `connection_id` on every component document.
  Stored chart code (`component_code`) rewritten to use
  `connectionId:` instead of `datasourceId:` in the `useData` hook
  prop.
- **`POST/GET/PUT/DELETE /api/datasources/*` removed.**
  `/api/connections/*` is the only path. The deprecated alias was
  removed in this release.

### Migrations

- `rename_datasources_to_connections_v1` (collection rename via admin
  `renameCollection`).
- `rename_datasource_id_field_v1` (aggregation-pipeline `UpdateMany`
  copies `datasource_id` → `connection_id` and unsets the old key).
- `rename_datasourceId_in_component_code_v1` (regex-narrow scan over
  stored component code, replaces `datasourceId:` with
  `connectionId:`).

## [0.11.0] — 2026-04-29

### Changed

- **`Chart` → `Component` umbrella rename across the entire stack.**
  Component is now the generic term; chart, control, and display are
  the three sub-types via `component_type`. The word "chart" is
  reserved for ECharts visualizations going forward.
  - `models.Chart` → `models.Component` (and every `Create*` /
    `Update*` / `*ListResponse` / `*QueryParams` / `*Summary` /
    `*VersionInfo` companion type).
  - `repository.ChartRepository` → `ComponentRepository`,
    `service.ChartService` → `ComponentService`,
    `handlers.ChartHandler` → `ComponentHandler`,
    `hub.ChartHub` → `ComponentHub`.
  - `AISessionResponse.Chart` → `.Component`;
    `AIChartUpdateEvent` → `AIComponentUpdateEvent`.
  - HTTP routes `/api/charts/*` → `/api/components/*` (no alias).
  - MongoDB collection `charts` → `components`, via the new
    `rename_charts_to_components_v1` migration.
  - Frontend file/component renames mirror the server (file by file,
    api method by api method, CSS class by CSS class). Route
    `/design/charts` → `/design/components`.

### Added

- **Connection-failure notifications.** When a request fails in any
  of these shapes (TypeError from `fetch`, 15s timeout, HTTP 502 /
  503 / 504, HTTP 500 with body matching connection-failure hints),
  the user gets a toast + a persistent bell-panel notification,
  debounced per-connection to 30s so a 12-panel dashboard fires once,
  not 12 times. SSE/EventSource onerror routes through the same
  helper. Connection-aware: the toast renders the connection's human
  name when known.
- **`apiClient.request()` wraps `fetch()` in an `AbortController` with
  a 15s default timeout.**
- **`TagInput` suggestions list now portals to `document.body`** so
  the dropdown escapes modal-body overflow and stacking context. The
  silent backspace-deletes-last-chip shortcut is gone.
- **`ComponentDetailPage` gates Cancel on `hasUnsavedChanges`** and
  shows a Discard-changes confirmation modal when dirty.

## [0.10.1] — 2026-04-28

### Fixed

- **Viewer prev/next arrows** now walk dashboards in the same
  sequence the user arranged via drag-and-drop on the View Mode tile
  page. Previously used name-alphabetical, ignoring the user's
  reordering. Both surfaces share one ordering implementation in
  `utils/dashboardOrder.js`.

### Removed

- **Dead "Preview" placeholder section** from the control editor.
  Never populated; added visual noise to the form.

## [0.10.0] — 2026-04-27

### Added

- **Optional Clerk-backed browser sign-in.** Soft switch via
  `CLERK_SECRET_KEY` + `CLERK_PUBLISHABLE_KEY`: when both are set, the
  SPA renders Clerk's hosted sign-in widget (email + Google + Apple)
  and the server validates Clerk's session JWTs on every request.
  When unset, the v0.9.x bootstrap chain is in effect — zero behavior
  change for existing deployments.
- **`IdentityVerifier` interface** (`internal/auth/`) that decouples
  the auth middleware from any specific IdP. Clerk is the first
  implementation; future generic OIDC and trusted reverse-proxy
  become drop-in additions.
- **Bearer dispatch by shape**: `trve_…` → API key (v0.9 path);
  anything else → `IdentityVerifier` (Clerk JWT today). Both paths
  coexist; API keys keep working unchanged.
- **Hybrid user resolution**: try `ClerkUserID` lookup first; on
  miss, match by verified email and JIT-persist the Clerk subject
  onto the user record. No auto-create — admins pre-provision users.
- **New Clerk user-ID field on the user edit page** lets admins
  manually re-link or break a stale link.
- **Sign-out item in the account menu** (only when Clerk is the
  active auth path).

## [0.9.1] — 2026-04-27

### Fixed

- **Component-list `name=` filter** now uses `regexp.QuoteMeta` + a
  `\b` word-prefix anchor. Searching "ts" matches "TS-Store…" but no
  longer "Lights" / "Alerts"; searching "." returns nothing instead
  of everything; case-insensitive behavior preserved.

### Added

- **"Versions and drafts" section** in user-guide AI builder docs
  explains how AI sessions checkpoint as draft versions and promote
  to final on Save / discard on Discard. Manual-edit vs AI-builder
  versioning contrast in `creating-components.md`. Corrected
  `data-model.md` — manual PUT updates the latest version in place;
  only AI sessions create new draft versions.

## [0.9.0] — 2026-04-27

### Added

- **API keys.** New `/api/api-keys` (bcrypt-hashed `trve_…` tokens
  with prefix-indexed lookup). Per-user CRUD plus admin list-all.
  Auth middleware now accepts `Authorization: Bearer trve_…`;
  precedence is Bearer → X-User-ID → `?user_id=` → unauthenticated.
- **`/mcp/sse` and `/mcp/message` now require authentication**,
  matching the rest of `/api`. mcp-proxy / Claude Desktop must pass
  the Bearer header.
- **Account menu** (avatar dropdown) shows name + email + API Keys
  link. API Keys page moved out of Manage Mode → `/account/api-keys`.
  Dev-only `DevUserSwitcher` pill replaces the impersonation
  dropdown that previously lived in the avatar.
- **`dashboard-agent --api-key` flag** (or `DASHBOARD_API_KEY` env
  var). MCP client + prompt builder send Bearer auth when set.
  `--user` is now legacy.
- **`docs/postman/` tooling**: Swagger→Postman v2.1 converter with
  collection-level Bearer auth. `make api-docs` (`swag init` +
  builder) is wired into `make release`.

### Changed

- **Chart thumbnail field removed** (captured on every save but never
  read). Idempotent migration strips it from existing rows on first
  boot.
- **Production header shows the user's name inline** next to the
  avatar (was tooltip-only).

## [0.8.5] — 2026-04-26

### Added

- **Browser-mode identity bootstrap.** Production browsers resolve
  identity via a four-tier chain: `?user_id=<guid>` in URL →
  localStorage → admin setting `default_browser_user_guid` →
  "Sign-in not configured" stub. URL parameter is consumed and
  stripped after first read. Admin setting + editor modal for the
  deployment-wide default identity, with an explicit "identity
  assertion, not authentication" warning.
- **Dashboard config refresh.** New deployment-wide
  `dashboard_config_refresh_interval` (default 300s) drives a
  slow-poll re-fetch of the dashboard record so kiosks pick up edits
  made by another author without a manual reload. Visibility-gated;
  paused while editing; only triggers re-render on real diffs.

### Changed

- **Dev-time user-switching dropdown hidden in production bundles**
  (gated on `import.meta.env.DEV`).
- **Orphan cleanup**: removed the dead
  `dashboard.config_refresh_interval` base-config key.

## [0.8.4] — 2026-04-25

### Removed

- **Four fields from the Dashboard Settings modal** that didn't do
  anything at runtime (Theme — app hardcoded to g100 dark; Make
  dashboard public — no access-control consumer; Allow export — no
  export-permission consumer; Title Scale — only affected a legacy
  chart type the editor no longer creates). Fields persist on the
  model as no-ops so existing records round-trip without data loss.

### Fixed

- **Auto Refresh actually works.** Chart code generator no longer
  hardcodes `refreshInterval=30000`; the dashboard's
  `settings.refresh_interval` now drives every chart's polling cadence
  via `DynamicComponentLoader`. `useData` polling pauses on
  `document.visibilitychange` and refetches immediately when the tab
  returns to visible. Toolbar's Refresh button now forces a real
  chart-data refetch (was reloading the dashboard record itself).
  New dashboards default to a 30s refresh; legacy dashboards with no
  value default to 30s on load. Set to 0 to disable entirely.
  Streaming sources (MQTT, ts-store push, bidirectional WebSocket)
  are unaffected.

## [0.8.3] — 2026-04-25

### Fixed

- **Tile-view click-after-drop.** After drag-and-drop, the source
  tile became un-clickable until the user clicked some other tile
  first. Scoped suppression to source tile + 250ms window.
- **Mode pill on VIEW switch.** Clicking VIEW from a clean design
  preview used to leave the header pill on DESIGN until a second
  click forced a remount. Viewer's mode guard now clears `fromDesign`
  when accepting a switch into view mode.

### Changed

- **User-facing documentation sync.** The udoc/ Docusaurus site had
  drifted from running app behavior across several v0.7 / v0.8
  releases. Full rewrites of `viewing-dashboards.md`,
  `viewer-controls.md`, `grid-layout.md`, `system-settings.md`,
  `modes.md`, `getting-started.md`, `keyboard-shortcuts.md`, and the
  user-guide landing README. Added new `mcp.md` and
  `dashboard-agent.md` user-facing pages.

## [0.8.2] — 2026-04-25

> Tagged as a planned interim cut for the v0.8.1 follow-up fixes; no
> images were published. Rolled forward into v0.8.3 along with the
> user-guide sync.

## [0.8.1] — 2026-04-25

### Added

- **View-mode tile drag-and-drop reorder.** Whole-tile drag with
  native HTML5 DnD (no library). Drop target's left or right half
  decides insertion side; a 4px blue bar previews insertion. Order
  persists per-user at `app_config.settings.dashboard_tile_order`.
  Partial coverage — only explicitly-placed tiles are pinned; the
  rest fall through to the default sort. New dashboards prepend to
  the front so unseen tiles surface naturally. "Reset order" header
  button wipes the manual sequence. Touch reorder intentionally
  unsupported for now.
- **`/view/dashboards` default tile order** matches design-mode
  (most-recently-updated first).

## [0.8.0] — 2026-04-24

### Added

- **`cmd/dashboard-agent` CLI.** A reference MCP client (shipped in
  the repo) that drives the same `/mcp/sse` surface external clients
  use, producing complete dashboards from natural-language prompts.
  See `examples/dashboard-agent/` for an end-to-end walkthrough of a
  14-panel Prometheus monitoring dashboard built in 12 turns.
- **Dashboard tile-view filters.** Namespace + tag dropdowns on
  `/view/dashboards` matching the design-mode list, while keeping
  view-mode-only tile UI (default-star, "Set as Default" overflow,
  no edit/delete).
- **`default_dashboard_fit_mode` admin setting** controls the
  deployment-wide default for any dashboard a user has not
  explicitly set. Per-user, per-dashboard preferences are now
  strictly scoped — fit-mode picks no longer bleed across users or
  untouched dashboards.

### Changed

- **MCP "Grid contract" preamble corrected** to match what the
  viewer actually does (32×32 px cells, 4px gaps, fixed chrome
  budget; `cols = floor(w / 36)`, `rows = floor((h - 105) / 36)`).
  A 2560×1440 canvas is 71×37 cells, not the 12×45 some docs
  implied.
- **Prometheus adapter accepts bare durations** (`-1h`, `-30m`, `1h`)
  for `start`/`end` values, in addition to the existing `now-1h`
  form.
- **Compact ack envelope on `create_component` / `update_component`**
  removes ~85% of bytes the LLM was re-shipping in subsequent turns.
  `get_connection_schema` gains `metric_prefix` / `metric_contains` /
  `max_metrics` filters so a schema fetch on a busy Prometheus
  doesn't return 2000+ metrics.
- **Agent retry logic** treats transient network errors (DNS
  failure, connection reset) the same way it treats 429s.

## [0.7.9] — 2026-04-22

### Fixed

- **Dashboard tile-view selection page** (`/view/dashboards`) now
  scrolls on mobile and narrow viewports. Previously tiles past the
  fold were clipped with no scroll capability.

### Security

- **Hardened datasource sanitizer rollout** (from v0.7.8 — see below
  for full detail).

## [0.7.8] — 2026-04-22

### Security

- **Closed seven credential-leak gaps in the export path.** The
  export bundle was honoring a per-connection `MaskSecrets` flag —
  connections created with `MaskSecrets=false` (allowed for any
  Designer role) would ship credentials in cleartext inside the
  exported bundle. The sanitizer also had type-specific holes that
  leaked even with `MaskSecrets=true`. Fixed:
  - `PrometheusConfig.Password` had no sanitize branch.
  - `TSStoreConfig.Headers` were never masked.
  - Auth-header allowlist expanded and made case-insensitive
    (`Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`,
    `X-API-Key`, `X-Auth-Token`, `X-Access-Token`).
  - URL userinfo (`user:pass@`) stripped from API, Socket,
    Prometheus, and MQTT URL fields.
  - `SQLConfig.Options` now redacts `password=` / `sslpassword=`
    segments.
  - `APIConfig.Body` and `APIConfig.QueryParams` masked whole on
    non-empty values.
- **New `SanitizeForExport()` method** always masks regardless of the
  `MaskSecrets` flag. (`SanitizeForAPI` unchanged for the edit-form
  round-trip path.)

## [0.7.7] — 2026-04-21

### Changed

- **Documentation and diagrams only — no code changes.** New layered
  architecture diagram at
  `docs/architecture/dashboard-architecture-layered.drawio`. README
  and `ARCHITECTURE.md` now show the MCP surface as a first-class
  external-client channel (Claude Desktop via mcp-proxy →
  `/mcp/sse`). Reconciled stale references to a removed stdio binary
  (`cmd/mcp-server`) — the backend exposes a single MCP surface over
  SSE at `/mcp/sse` + `/mcp/message`. Linked `docs/mcp.md` from the
  README. Internal LAN/Tailscale IPs and hostnames scrubbed from
  CLAUDE.md per the "no IPs in artifacts" rule.

## [0.7.6] — 2026-04-21

### Fixed

- **Caddy directive ordering for `/docs`.** v0.7.5's `handle /docs`
  blocks were defeated by Caddy's directive ordering: when `root`,
  `file_server`, and `try_files` sit at the server level next to
  sibling `handle` blocks, `try_files` is hoisted ahead of the
  `handle` evaluation, so the SPA rewrite fired first. Fix: wrap the
  SPA fallback (root + try_files + file_server + asset-header
  matchers) in its own terminal `handle {}` block.

## [0.7.5] — 2026-04-20

### Fixed

- **Wire `/docs` through Caddy.** v0.7.4 bundled the Docusaurus docs
  into the server image, but the `/docs` route was still unreachable
  in deployed environments because the client Caddy config had no
  handler for it. Added `handle /docs` and `handle /docs/*` blocks
  that reverse-proxy to `server:3001`.

## [0.7.4] — 2026-04-20

### Added

- **Bundled docs.** The `/docs` site is now built into the server
  container image, so the Help button in the header resolves on
  homelab deploys (previously 404'd outside of local dev). Server
  Dockerfile gains a Node 20 docs-build stage that runs the
  Docusaurus build and copies the output next to the binary.

### Changed

- **Namespace picker in the app header is hidden for users without
  Design or Admin privileges** — it's an authoring-only control and
  has no meaning for view-only users.

## [0.7.3] — 2026-04-20

### Added

- **Dataview chart defaults + per-user overrides.** Column order and
  widths are first-class on dataview charts. Authors pick the order /
  default widths in the editor; each user's resize + reorder actions
  persist per-chart under `app_config`.
- **Long-mask placeholder for populated secret fields.** Password /
  API-key / token fields on every connection type render a long mask
  when the backend returned "a secret is set." Click to edit clears
  for fresh input; leave without typing to preserve.
- **Component picker hierarchical type filter** extracted to shared
  `TypeHierarchyFilter` component.
- **Stream connection debounce.** MQTT / streaming connections now
  coalesce a burst of topic-change reconnects (dashboard mount wiring
  N controls) into one reconnect. Eliminates `N-1` canceled-SSE
  "CORS request did not succeed" noise in dev consoles.
- **Safe-subnet `DASHBOARD_HOST` autodiscovery** for ts-store push
  connections. Server autodiscovers a reachable IP from a safe
  subnet allowlist (Tailscale overlay + LAN, excluding Docker
  ranges); an explicit env still wins.

### Changed

- **Chart title + plot alignment**: line / area / bar titles now
  render in React above the ECharts canvas, and the plot area uses a
  fixed left gutter so different charts on the same dashboard line
  up regardless of y-axis label width. **Re-save existing charts to
  pick up the new alignment.**
- **Mode toggle no longer jumps.** Clicking a row or eye icon in the
  Design-mode dashboard list opens the editor / preview at
  `/view/...` but keeps the header pill on DESIGN via a new
  `ModeGuardContext` signal. Cancelling routes back to the design
  list; saving flips to VIEW.

### Fixed

- **`FrigateCameraViewer` no longer throws
  `streamConnectionManager is undefined`** when subscribing to MQTT
  alerts.
- List-page toolbar order now mirrors column order:
  `Search → Namespace → Type → Tags → Connection → View switcher`.

## [0.7.2] — 2026-04-19

### Added

- **Full user-facing docs coverage for namespaces + export/import.**
  New Namespaces and Export & Import pages in the user guide; new
  "Sharing & Organization" sidebar category.
- **Persistent toast system.** Errors stay until dismissed;
  success/info/warning auto-dismiss after 5s. Separate from the
  bell-panel queue.

### Changed

- **Header namespace pill** gains chevron caret + tooltip so it
  reads as a dropdown.
- **Boolean "Current/All namespaces" toggle on list pages becomes a
  multi-select `NamespaceFilter`** (mirrors `TagFilter` shape).
- **Default namespace's slug is locked in the management UI** with
  helper text explaining why.
- **Import target namespace defaults to active namespace**; inline
  notices offer one-click "Use" or "Create" actions for the source
  namespace.
- **Switching to View while editing dashboard X lands on X
  specifically** (not the user's default).
- **Save+switch failure** (e.g., duplicate name) now blocks the mode
  switch instead of silently swallowing.

### Fixed

- **Inline name-error badge on dashboard editor** with a custom red-
  on-dark tooltip, portaled to escape the toolbar's clipping.

## [0.7.1] — 2026-04-19

### Added

- **View icon (eye)** on both tile actions and list actions column.
  Clicking jumps straight to `/view/dashboards/:id`.

### Changed

- **Tile clicks in export mode now toggle selection** instead of
  opening the editor — matches the list view's existing behavior.
  Selected tiles get a blue border + shadow and a visible checkbox
  overlay. Action row hides in export mode.
- **Tile grid viewport gains a small top padding** so the tile hover
  lift doesn't clip under the toolbar / export-mode bar.

## [0.7.0] — 2026-04-19

### Added

- **First-class `Namespace` entity.** Every connection, component,
  and dashboard belongs to a namespace; uniqueness becomes
  `(namespace, name)` instead of bare name, so two namespaces can
  each have a dashboard called "Home" without colliding. CRUD at
  `/api/namespaces`; delete guard returns 409 with per-type usage
  counts when records still reference the namespace. Rename cascades
  into every connection / component / dashboard row.
- **Active namespace is per-user preference** (`active_namespace` in
  `app_config`). Header picker shows the current namespace as a
  colored chip; picking another namespace swaps context for create
  forms and list-page filters.
- **List pages (dashboards, components, connections) gain a
  namespace column** with a colored chip and a "Current / All
  namespaces" toggle.
- **Namespaces management page** at `/manage/namespaces` with a
  swatch-palette color picker.
- **Dashboard export/import.**
  `POST /api/dashboards/export` builds a portable JSON bundle that
  walks the dashboard → component → connection dependency graph.
  Latest final chart version only; secrets ride out masked.
  `POST /api/dashboards/import/preflight` classifies every object
  as identical / conflict / new / blocked so the UI can narrate what
  would change before the user commits. Apply endpoint rewrites
  conflicting records in dependency order (connections first),
  refuses to apply when blocked items remain. Import UI:
  drop-to-upload, target-namespace cascade with inline "create this
  namespace" for non-local source namespaces, unified-diff review
  modal via jsdiff, per-conflict overwrite decisions.

### Migrations

- `namespacing_v1` backfills existing records into the new
  `default` namespace, resolves name collisions within the default
  bucket by auto-renaming younger duplicates, and swaps the legacy
  name-only unique indexes for compound `(namespace, name)` uniques.

## [0.6.3] — 2026-04-17

### Added

- **Per-column Y-axis label overrides** (`data_mapping.y_axis_labels`, a
  parallel array to `y_axis`). For single-y charts the override renames
  the axis `name`. For dual-y charts the override renames the series in
  the legend at the top of the chart (axis itself remains nameless so
  legend toggling hides the label with its line). Raw DB/MQTT column
  names are often terse — this gives users a place to rename them.
  Legacy `y_axis_label` (singular) is kept populated from index [0] for
  back-compat.

### Changed

- **Y-axis column count capped at 2** for chart types that render with
  axes (dataview/table unaffected). Enforced in three places: the
  ChartEditor MultiSelect clamps selection to 2, the `update_data_mapping`
  AI tool truncates any y_axis array longer than 2, and the AI system
  prompt now instructs splitting into separate charts when more than 2
  values need to be shown together.
- **Dual-y axis names removed from the sides**; colored tick labels and
  axis lines remain. Rationale: ECharts keeps an axis `name` visible
  when its series is legend-hidden, which looks broken. Legend at the
  top already carries series identity and toggles cleanly.
- **X-axis name is now opt-in** (rendered only when `x_axis_label` is
  explicitly set). Most dashboard charts are time-based and don't
  benefit from an x-axis name.
- **Single-y axis always gets a name** — the user's override if set,
  otherwise the column name as a default.

### Fixed

- **Axis labels were being clipped** because the grid had
  `left: 0, bottom: 0` while `containLabel: true` only reserves space
  for tick labels, not the axis `name`. Grid margins now expand
  dynamically to fit the label when one is present.
- **Legend rendering empty when overrides were set**. Legend `data`
  was hardcoded to the raw column names, but the series were renamed
  to the override strings — ECharts' legend-to-series matching failed.
  Legend now reads from the same `seriesNames` array that drives the
  series.

## [0.6.2] — 2026-04-17

### Fixed

- **Long "Connecting → Connected" delay on idle SSE streams.** The
  non-aggregated `/api/connections/:id/stream` handler didn't flush
  anything to the response until the first record or heartbeat, so
  the browser's `EventSource.onopen` callback didn't fire until ts-
  store or the upstream source pushed data — up to 30 seconds for
  quiet streams. Fix: emit an `event: connected` SSE frame + flush
  at the very top of the handler so `onopen` fires immediately.
  (The aggregated variant already flushed an initial `config` event
  and was unaffected.)

## [0.6.1] — 2026-04-17

### Fixed

- **SSE streams killed by 30s `WriteTimeout`**. The global HTTP
  `WriteTimeout` set on the Gin server was being enforced on
  long-lived `/api/connections/:id/stream` responses, terminating the
  stream after exactly 30 seconds. The browser auto-reconnected
  behind the scenes, but Firefox logged a "can't establish a
  connection" error on every reconnect cycle — visible as a flood of
  errors while viewing ts-store / WebSocket-backed charts. Fixed by
  calling `http.ResponseController.SetWriteDeadline(time.Time{})` at
  the top of both the standard and aggregated SSE handlers to
  disable the deadline for SSE responses only. Global `WriteTimeout`
  stays in place for every other handler.

## [0.6.0] — 2026-04-17

### Added

- **Type Availability gating**. Admins can enable or disable connection
  types, chart subtypes, control subtypes, display subtypes, and named
  integrations from a hierarchical Type Availability editor in
  Manage → Settings. Disabled items disappear from creation pickers,
  the AI agent's prompt and tool enums, and the MCP catalog. Existing
  dashboard components keep rendering regardless — gating is creation
  / suggestion only.
- **Integrations registry**. New `IntegrationInfo` metadata bundles
  related types under one toggle. Frigate (connection + camera viewer
  + alerts grid) and Weather (display) ship as integrations.
- **`enabled_types` / `known_types` settings** with seed-on-first-sight:
  new types added in a release auto-enable on first boot while
  admin-disabled items persist across upgrades.
- **WebSocket Bidirectional checkbox** in the connection editor. When
  set, the connection resolves to `stream.websocket-bidir` and gains
  write capability for control commands.
- **Connection-level parser** for WebSocket and TCP. Configure
  `data_path`, `timestamp_field`, and `timestamp_scale` once on the
  connection (point-to-point streams have one shape, so unwrap once
  on the server). Includes a ts-store preset that covers both MQTT
  and WebSocket push transports, plus a live test panel with side-by-
  side sample input and extracted output. MQTT keeps its existing
  per-component parser because broker multiplexing means each topic
  may carry a different shape.
- Dynamic AI agent prompt + tool enums — `BuildSystemPrompt(catalog)`
  and `GetAnthropicTools(catalog)` rebuild per message from the
  filtered catalog so admin toggles take effect on the next user turn.
- New MCP tool `list_integrations`.
- New REST endpoint `GET /api/registry/integrations` (with
  `?include_disabled=true` for the settings editor).
- Backend tests for WebSocket and TCP socket adapters
  (`internal/datasource/socket_streaming_test.go`), including the new
  TCP parser path.

### Changed

- Frigate connection type is now surfaced through the integrations
  registry's `OwnedConnectionType` rather than being a free-floating
  `DatasourceType` constant. The proxy handler is unchanged.
- ts-store parser preset renamed from `tsstore_mqtt` → `tsstore`. One
  preset covers both MQTT and WebSocket transports because both
  ts-store push paths use the same `{"timestamp": <ns int64>, "data":
  {...}}` envelope. Existing chart records that wrote `tsstore_mqtt`
  keep working.
- WebSocket / TCP `message_format` options reduced to `json` and
  `text`. Binary frames carrying JSON still parse transparently.
- `SocketParserConfig` gained a `TimestampScale` field (`ns` / `ms` /
  empty for auto-detect).

### Removed

- **UDP connection support**. The legacy `stream.udp` adapter,
  `udp.go`, the protocol option, and related model fields are gone.
  Realistic dashboard telemetry is overwhelmingly MQTT / WebSocket /
  REST, and the legacy connected-socket implementation couldn't
  receive unsolicited packets in any case.
- **Binary message_format** option for WebSocket and TCP. There was
  never a true binary mode for WebSocket, and TCP's binary mode had
  no consumers. Future binary protocols (MessagePack, protobuf)
  should be purpose-built typed adapters, not generic raw-bytes.

### Fixed

- Custom-mode parser preset on the connection editor briefly enabled
  inputs then re-derived the preset back to "none" before the user
  could type — fields are now sticky on explicit user selection.
- Component-type switcher (Chart / Display / Control) used to default
  new Display components to `frigate_camera` regardless of whether
  Frigate was enabled. Now picks the first enabled display type.
- Display tab in the component-type switcher now hides entirely when
  no display types are enabled (and same for the Control tab).
- Connection-type filter now correctly maps the bare legacy names
  (`sql`, `socket`, `mqtt`, ...) to the dotted registry families
  (`db.*`, `stream.*`, ...) so disabling a registry-side type
  collapses the matching dropdown options.

### Notes

- Internal Go signature changes (`BuildCatalog`, `GetAnthropicTools`,
  `NewAgent`, `NewToolRegistry`, `NewRegistryHandler`) are
  source-compatible only — any external Go consumers will need to
  pass the new parameters. There are no API-side breaking changes.
- The settings system migrates seamlessly: `SyncSettingsFromConfig`
  inserts the new `enabled_types` / `known_types` keys with empty
  defaults on first boot, then `SeedKnownAndEnabledTypes` populates
  them from the live registries — every type ends up enabled for
  existing deployments.
