# Network Request Audit: Chrome DevTools Procedure

Companion tracker: `Network Audit Tracker.xlsx`. Each step names the sheet or column it feeds.

---

## 0. Scope and definitions

| Term | Meaning |
|---|---|
| Run | One page or flow step, in one pass (Cold or Warm), repeated once. |
| Cold pass | Empty cache, no service worker, no stored site data. Measures the cost of a first visit. |
| Warm pass | Cache populated, repeat navigation. Measures the cost of a returning visit and tests the caching headers. |
| Reported value | Median of 3 runs for each page and pass. |
| Units | DevTools shows kB = 1,000 bytes and MB = 1,000,000 bytes. The tracker uses kB and ms everywhere (MB x 1000, s x 1000). |
| Read-only | Nothing in the application is changed. What-if tests (blocking, overrides) run only in your own browser. |

---

## 1. Prerequisites

1. Use Chrome stable. Copy the version from `chrome://version` into **Settings > Chrome version**.
2. Test the production build on staging or prod, behind the real CDN. Do not test a dev server (`npm run dev`, Vite dev). Dev builds are unminified and uncompressed, open an HMR websocket, and React StrictMode double-invokes effects, which makes API calls look duplicated when they are not.
3. Use a clean browser profile: either a dedicated Chrome profile with no extensions, or a Guest window. Extensions inject extra requests and add CPU overhead.
4. Use one test account with representative data for every run. The amount of data in the account changes payload sizes.
5. Keep conditions stable: a steady network, other tabs and heavy apps closed, laptop on power.
6. Fill in the **Settings** sheet: application, environment, base URL, build, tester, Chrome version, viewport, thresholds, and first-party domains.
7. Agree with your manager on the pages and flows in scope, the throttle profile, and the budgets. Record them in **Settings**.

---

## 2. One-time DevTools configuration

### 2.1 Open and position DevTools
1. Open DevTools with `F12` or `Ctrl+Shift+I` (`Cmd+Option+I` on macOS).
2. Undock it into a separate window: ⋮ > Dock side > Undock. This keeps the page viewport fixed. Viewport width decides which responsive images load.
3. Optional: open the Device toolbar (`Ctrl+Shift+M`) and set fixed dimensions, e.g. 1366x768 for desktop or a mobile preset. Record the size in **Runs > Viewport**.

### 2.2 Network panel toolbar
| Control | Setting |
|---|---|
| Preserve log | ON. Keeps entries across navigations and redirects. |
| Disable cache | ON for the Cold pass, OFF for the Warm pass. It only works while DevTools is open. |
| Throttling dropdown | The agreed profile (e.g. Fast 4G / Slow 4G). Preset names vary by Chrome version, so record the one you used in **Runs > Network throttle**. |
| Filter options | Tick *Hide extension URLs* and *Hide data URLs*. Newer versions put these under the *More filters* dropdown. |

### 2.3 Network settings (the gear icon inside the Network panel)
| Option | Setting | Effect |
|---|---|---|
| Big request rows | ON | The Size column shows transfer size (top) and resource size (bottom). The Time column shows total time (top) and latency (bottom). |
| Show overview | ON | Shows the timeline strip above the request list. |
| Capture screenshots | Optional | Adds a filmstrip so you can match requests to what was on screen. |
| Group by frame | OFF | Turn on only if iframes are in scope. |

### 2.4 Columns
Right-click any column header and enable the following:

| Column | Purpose |
|---|---|
| Name, Path (or URL) | Identifies the request. Path/URL makes duplicates easy to spot. |
| Method, Status | Duplicates, errors, preflights. |
| Domain | First-party vs third-party. |
| Type | Filtering and totals by resource type. |
| Initiator | Shows what triggered the request. Click it to jump to the source line. |
| Protocol | http/1.1 vs h2 vs h3. |
| Priority | Browser fetch priority. |
| Size, Time, Waterfall | Core metrics. |
| Response Headers > Content-Encoding | Compression. |
| Response Headers > Cache-Control | Caching policy. |
| Response Headers > ETag, Last-Modified | Revalidation. |

Use *Response Headers > Manage Header Columns…* to add custom headers: `Age`, `Server-Timing`, and `X-Cache` / `CF-Cache-Status` (CDN hit or miss) if your CDN sends them.

### 2.5 HAR export privacy
1. DevTools Settings (gear, top-right) > Preferences > Network: leave **Allow to generate HAR (with sensitive data)** unchecked. Since Chrome 130, HAR export is sanitized by default and excludes the `Cookie`, `Set-Cookie` and `Authorization` headers.
2. A sanitized HAR still contains URLs (including tokens in query strings), request bodies and response bodies (which can hold PII). Review the file before sharing it.

### 2.6 Performance panel capture settings
1. Performance panel > gear (Capture settings): set CPU throttling to the agreed value (e.g. 4x slowdown, or a calibrated low-tier or mid-tier mobile preset if your version has one). Set network throttling to match the Network panel.
2. In recent Chrome versions, the Performance panel's landing view shows live LCP, CLS and INP for the current page. Read each run's LCP from there. If your version does not have this view, record a reload trace and read the LCP marker.

---

## 3. Run protocol

### 3.1 Naming
| Item | Rule | Example |
|---|---|---|
| Page code | A short uppercase code for each page or flow step | `DASH`, `LIST`, `PDP`, `CHK-PAY` |
| Run ID | Generated in Runs: `<PageCode>-<C or W><run#>` | `DASH-C1` |
| HAR file | `<PageCode>_<cold or warm>_r<run#>.har` | `DASH_cold_r1.har` |

### 3.2 Cold pass (repeat 3 times)
1. Application panel > Storage: tick *Unregister service workers*, *Local and session storage*, *IndexedDB* and *Cache storage*. Untick *Cookies* only if you need to stay logged in. Click **Clear site data**.
2. Network panel: turn **Disable cache** ON, then click **Clear** (the ⊘ icon) to empty the log.
3. Load the page by typing the URL into the address bar and pressing Enter. Alternatively, right-click the reload button and choose **Empty cache and hard reload** (this menu only appears while DevTools is open).
4. Do not touch the page. Wait until the **Finish** value in the bottom summary bar stops increasing, then wait the idle time set in **Settings** (default 5 s).
5. Read the summary bar: `N requests | X kB transferred | Y kB resources | Finish | DOMContentLoaded | Load`. Enter the values into **Runs**: Requests, Transferred (kB), Resources (kB), DOMContentLoaded (ms), Load (ms), Finish (ms).
6. Third-party figures: turn on the *3rd-party requests* filter, or type `-domain:*.yourdomain.com`. The summary bar now shows `filtered / total`. Enter **3P requests** and **3P transferred (kB)**, then clear the filter.
7. Read LCP from the Performance panel's live metrics or from a trace, and enter it as **LCP (ms)**.
8. Click the download icon in the Network toolbar and choose **Export HAR (sanitized)…**. Name the file by the rule in 3.1 and enter the name in **Runs > HAR file**.

### 3.3 Warm pass (repeat 3 times)
1. Turn **Disable cache** OFF. Do not clear site data.
2. Prime the cache: load the page once and wait for idle.
3. Clear the Network log.
4. Navigate to the same URL with the address bar and Enter. This simulates a returning visit. Do not use F5: a reload revalidates the main document, so it does not behave like a real repeat visit.
5. Record the run exactly as in Cold pass steps 4–8.

Expected result: static assets show `(memory cache)` or `(disk cache)` in the Size column with almost nothing transferred. Only the HTML and API calls should reach the network. Any static asset that downloads again is a caching finding (category h).

### 3.4 Interaction steps inside a flow
1. Complete the page-load run first.
2. Clear the log. Preserve log stays ON.
3. Perform one interaction: apply a filter, open a modal, submit a form, or change route.
4. Wait for idle. Record it as its own **Runs** row with its own page code (e.g. `LIST-FILTER`). Set Pass to whatever the cache state was at that moment.
5. Export the HAR.

### 3.5 Idle and polling observation (once per page)
1. Load the page, clear the log, and leave the tab focused and untouched for 60 s.
2. Any request that appears is background traffic: polling, heartbeats, analytics beacons. For websocket traffic, use the WS filter, click the socket, and open the Messages tab.
3. Switch to another tab for 30 s, then come back. Requests that fire on return are focus or visibility refetches.
4. Record findings under category **b**.

### 3.6 Variance check
**Page Summary** marks a page `UNSTABLE` when (max − min) / median of Transferred kB or LCP is above the Settings threshold (default 20%). If a page is unstable, look for background traffic, network quality problems, A/B tests, or ads and personalization. Add runs until the numbers settle.

---

## 4. Reading one request (feeds Request Log)

Click a request row to open its details pane.

| Request Log column | Where to find it in DevTools |
|---|---|
| URL / path | Headers > General > Request URL. Remove tokens, IDs and emails before pasting. |
| Domain, Method, Status, Type, Protocol, Priority | The columns of the same name in the request list. |
| Initiator | The Initiator column (file:line), or Initiator tab > Request call stack. |
| Start offset (ms) | Hover the Waterfall bar, or read the Timing tab's "Started at". In a HAR: startedDateTime minus the first entry's time. |
| Queue + stall (ms) | Timing tab > Queueing + Stalled. |
| DNS / Connect / SSL (ms) | Timing tab > DNS Lookup, Initial connection, SSL. |
| TTFB (ms) | Timing tab > Waiting for server response. |
| Download (ms) | Timing tab > Content Download. |
| Total (ms) | Time column, top value. |
| Transfer (kB) | Size column, top value: bytes over the wire, headers included. |
| Resource (kB) | Size column, bottom value: decoded body size. |
| Content-Encoding, Cache-Control | The added header columns, or Headers > Response Headers. |
| Cache source | Size column text: `(memory cache)`, `(disk cache)`, `(ServiceWorker)`, `(prefetch cache)`. Status 304 means revalidated. |
| Render-blocking | Performance panel > Network track > click the request; the Summary shows its render-blocking status. Or Insights > Render-blocking requests. |
| API records / fields returned | Preview tab: read the array length, and count the keys in one object. |
| API records / fields used | Count what the UI actually renders (manual). |

### 4.1 Interpreting the timing phases
| Phase that is high | Likely cause |
|---|---|
| Queueing | Too many requests to one origin over http/1.1 (6-connection limit), low priority, or a busy main thread. |
| Stalled | Waiting for a free connection or for proxy negotiation. |
| DNS / Initial connection / SSL | A new origin. Fix with fewer origins, preconnect, or connection reuse. |
| Waiting for server response (TTFB) | Backend processing, database query, cold start, or no CDN cache. |
| Content Download | Large payload or slow bandwidth. Fix by compressing, shrinking or paginating. |

If the backend sends a `Server-Timing` header, the Timing tab shows its breakdown. Ask the backend team to add it to slow APIs.

### 4.2 Dependency techniques
1. Hold **Shift** and hover over a request: its initiators turn green and its dependents turn red.
2. The Initiator tab shows the full chain from the document down to this request.
3. Right-click > Copy > *Copy as cURL* or *Copy as fetch* to replay an API call and compare responses.

### 4.3 Which requests to log in detail
1. Minimum: for the median run of each page and pass, log the top 10 by size, the top 10 by time, and every request involved in a finding.
2. Full log: import the HAR with Power Query (section 8).

---

## 5. Aggregation (feeds Runs and Page Summary)

1. **By type:** the filter buttons (All, Fetch/XHR, Doc, CSS, JS, Font, Img, Media, Manifest, WS, Wasm, Other) make the summary bar show `filtered / total` requests, transferred and resources for that type. Record per-type totals for the median run in Notes.
2. **By domain:** sort by the Domain column, or filter with `domain:cdn.example.com`. Wildcards work: `domain:*.example.com`.
3. **Top 10 by transfer:** click the Size column header to sort descending.
4. **Top 10 by duration:** click the Time column header.
5. **Top 10 by TTFB:** right-click the Waterfall column header > Waterfall > Latency, then sort by the Waterfall column. The other sort keys are start time, response time, end time and total duration.
6. **Critical path:** Performance panel > record a reload > Insights sidebar > **Network dependency tree**. It shows the longest chain and how long it takes.
7. **Page Summary** computes medians, budget status and stability from Runs. You only type the page code and the pass.

---

## 6. Detection procedures (feeds Checklist and Findings)

Each category is laid out as: what it is → how to find it → evidence to record → usual direction of the fix (described only, no code).

### 6.0 Filter syntax (Network filter box)
Separate terms with a space to combine them (AND). Prefix a term with `-` to negate it. Plain text matches the URL, and `/regex/` is supported.

| Keyword | Example | Use |
|---|---|---|
| `domain:` | `domain:*.example.com` | Filter by host |
| `method:` | `method:OPTIONS` | CORS preflights |
| `status-code:` | `status-code:404` | Errors and redirects |
| `larger-than:` | `larger-than:100k` | Large responses (units k / M) |
| `mime-type:` | `mime-type:application/json` | API payloads |
| `is:` | `is:from-cache`, `is:running` | Cached or still-pending requests |
| `has-response-header:` | `-has-response-header:cache-control` | Missing headers |
| `url:` | `url:/api/users/` | Path pattern |
| `resource-type:` | `resource-type:fetch` | Type |
| `priority:` | `priority:high` | Priority |
| `scheme:` | `scheme:http` | Insecure requests |

Available keywords vary by version. Start typing in the filter box and it autocompletes the supported ones.

### 6.a Duplicate requests
- **What:** the same URL + method + payload fetched more than once in one page lifecycle.
- **How:**
  1. Fetch/XHR filter > add the Path column > sort by Name. Identical neighbouring rows are candidates.
  2. For POST or GraphQL (a single endpoint), open the Payload tab of each copy and compare the body or `operationName`.
  3. Open the Initiator tab of each copy. Two different components fetching the same data means independent fetching. The same location twice means an effect is firing twice.
  4. For JS and CSS, check Performance > Insights > **Duplicated JavaScript**: the same module bundled twice, or two versions of one library.
  5. In the tracker, **Request Log > Dup count** counts each Run ID + URL + Method automatically.
- **Rule out:** StrictMode in a dev build; deliberate retries after an error (the first copy has a 5xx or `(failed)` status); range requests for media.
- **Evidence:** both row numbers, their start offsets and initiators, and proof that the payloads are identical.
- **Fix direction:** a shared query cache or deduplication (fetch once at page level under one shared cache key), corrected effect dependencies, or a single version of each library.

### 6.b Redundant API calls
- **What:** the client fetches data it already has.
- **How:**
  1. Route round trip: with Preserve log ON, navigate A → B → A. If the same GETs fire again, compare the responses (Response tab or size) to see whether anything changed.
  2. Focus refetch: section 3.5 step 3. Libraries such as TanStack Query refetch on window focus by default.
  3. Polling: section 3.5. Measure the interval between repeats and compare it with how often the data actually changes (ask backend or product).
  4. One entity served by two endpoints, e.g. `/me` and `/users/123` both returning the current user.
- **Evidence:** request counts per interaction, the polling interval, and whether the payloads were identical.
- **Fix direction:** cache with a stale time, conditional requests (ETag/304), websocket or SSE push instead of polling, a longer polling interval, or merged endpoints.

### 6.c Over-fetching
- **What:** the response contains records or fields that the UI never renders.
- **How:**
  1. Fetch/XHR filter plus `larger-than:20k` (adjust the size as needed).
  2. Preview tab: compare the array length with the number of items visible, and the keys per object with the fields displayed.
  3. Payload tab or query string: look for `limit`, `page` or `fields`. A list endpoint without pagination is a finding.
  4. Enter the returned and rendered counts in the **Request Log** API columns. **Unused records %** and **Unused fields %** are calculated for you.
- **Fix direction:** pagination or limits, field selection or trimmed DTOs, separate summary and detail endpoints.

### 6.d Waterfalls, N+1 and slow TTFB
- **How:**
  1. Waterfall column: a staircase, where each request starts only after the previous one ends, is a serial chain. Shift+hover to confirm the dependency.
  2. Performance > Insights > **Network dependency tree** lists the critical chains with their durations.
  3. N+1: many requests to the same path with different IDs. Filter with `url:/api/products/` and count them. One request per list row is N+1.
  4. Document TTFB: Doc filter > click the document > Timing > Waiting for server response. Also check Insights > **Document request latency**.
  5. API TTFB above the Settings threshold gets the `TTFB` auto-flag in Request Log.
- **Fix direction:** run independent calls in parallel, add a batch endpoint, embed related data in the parent response, cache on the server, or preload/preconnect resources that are critical but discovered late.

### 6.e Unused code
- **How:**
  1. Press `Ctrl+Shift+P`, type "coverage", choose **Show Coverage**. In the Coverage drawer, click the reload button (start instrumenting coverage and reload page).
  2. The columns are URL, Type, Total Bytes, Unused Bytes and Usage Visualization. Sort by Unused Bytes.
  3. Use the page normally before reading the results. Coverage only counts code that ran in this session, so features you did not touch will look unused.
  4. Click a file to see its unused lines highlighted in Sources.
  5. Route chunks: with the JS filter on the initial load, look for chunks that belong to other routes (e.g. `admin.*.js` on the home page). These point to missing route-level code splitting.
  6. Check Insights > **Legacy JavaScript** for polyfills that modern browsers do not need.
  7. Export the coverage report (download icon in the Coverage drawer) and attach it to the finding.
- **Evidence:** file, total kB, unused kB, % unused, and what you did on the page before reading.
- **Fix direction:** lazy-load routes and components, tree-shaking, lighter library alternatives, removing unused CSS, a modern build target.

### 6.f Images and media
- **How:**
  1. Img filter > sort by Size.
  2. For each large image: in the Elements panel, hover the `src` URL of the `<img>`. The preview shows **Rendered size** and **Intrinsic size**. If the intrinsic size is much larger than rendered size x device pixel ratio, the image is oversized.
  3. Format: check the Type column (png/jpeg vs webp/avif).
  4. Lazy loading: on a fresh load without scrolling, any below-the-fold image that is requested is not lazy-loaded. Check for `loading="lazy"` in Elements, then scroll and confirm the deferred images load.
  5. LCP image: Insights > **LCP request discovery** flags a late-discovered image, a missing `fetchpriority=high`, or an LCP image that is lazy-loaded.
  6. Insights > **Improve image delivery** estimates the savings per image.
  7. Media filter: autoplay or preloaded video downloading bytes nobody watches.
- **Fix direction:** responsive `srcset`/`sizes`, modern formats, compression, lazy-loading below the fold, `fetchpriority` on the LCP image, `preload="none"` on video.

### 6.g Fonts
- **How:**
  1. Font filter: count the files and note the weights and styles (from file names) and the domains (third-party font hosts).
  2. Elements > select a text node > Computed tab > **Rendered Fonts** shows the fonts actually used.
  3. A font file that is loaded but never appears under Rendered Fonts anywhere on the page is unused.
  4. Check Insights > **Font display**.
- **Fix direction:** drop unused weights, subset, self-host, use woff2, set `font-display: swap` or `optional`.

### 6.h Compression, caching and transport
- **How:**
  1. **Compression:** with the Content-Encoding column visible, filter Doc, CSS, JS, Fetch/XHR and SVG. A text response over about 1 kB with an empty Content-Encoding is uncompressed, and its transfer size will be about equal to its resource size. Request Log flags these as `NO-COMPRESS`.
  2. **Static cache policy:** files with hashed names (`app.3f9a1c.js`) should have a long `max-age` (e.g. one year) plus `immutable`. Check the Cache-Control column and Insights > **Use efficient cache lifetimes** (the name can vary by version).
  3. **Warm pass:** static assets must show `(memory cache)` or `(disk cache)`. Rows with status 304 are revalidation round trips, which cost latency even with no body. Filter `is:from-cache` to count cached requests.
  4. **HTML:** should be `no-cache` or have a short `max-age` so new deployments reach users.
  5. **Cacheable API GETs** (reference data, config) that send `no-store` or have no validator (ETag or Last-Modified).
  6. **Transport:** check the Protocol column. An origin serving many requests over http/1.1 causes queueing. Also check Insights > **Modern HTTP**.
  7. **CDN:** add an `X-Cache` or `CF-Cache-Status` column. A MISS on static assets in warm or repeat runs is a finding.
- **Fix direction:** brotli or gzip at the server or CDN, the correct Cache-Control for each asset class, ETags on APIs, HTTP/2 or newer.

### 6.i Failed and wasted requests
- **How:**
  1. **Errors:** sort by Status, or filter `status-code:404`, `status-code:500` and so on. A 4xx or 5xx is a wasted round trip and possibly a bug.
  2. **Redirects:** `status-code:301`, `302`, `307`, `308`. Chains (A → B → C) multiply latency. Common causes are http→https, trailing slashes and missing locales.
  3. **CORS preflights:** `method:OPTIONS` (Type = preflight). Compare their count with the real API calls; each one adds a round trip. Check `Access-Control-Max-Age` on the preflight response.
  4. **Cancelled:** status `(canceled)`. Fetches aborted by navigation or by a component unmounting point to wasted work or race conditions.
  5. **Failed:** status `(failed)` or `net::ERR_*`.
  6. **Unused preload or prefetch:** the Console warns when a preloaded resource is not used within a few seconds of the load event.
  7. **Insecure:** `scheme:http`.
- **Fix direction:** fix broken URLs, link to final URLs directly, use a same-origin API or a longer `Access-Control-Max-Age`, remove unused preloads, stop fetches that are aborted and then fired again.

### 6.j Third-party
- **How:**
  1. Use the *3rd-party requests* filter or `-domain:*.yourdomain.com`. The summary bar gives the count and kB.
  2. Sort by Domain to group requests by vendor.
  3. Performance > Insights > **Third parties** shows transfer size and main-thread time per vendor.
  4. Insights > **Render-blocking requests** shows any third-party CSS or JS that blocks the first render.
  5. **Necessity test:** right-click a vendor's request > **Block request domain**. In Chrome 145+ this opens the **Request conditions** drawer; older versions use the *Network request blocking* drawer. Reload, check that the page still works, and measure again. Blocked requests show `(blocked:devtools)`. Turn the rule off when you are done.
  6. Ask the owner (marketing or product) whether each vendor is needed on this page.
- **Evidence:** vendor, request count, kB, whether it blocks rendering, and the difference with the vendor blocked.
- **Fix direction:** remove unused tags, load scripts async or defer, load after interaction or consent, self-host critical assets, use a facade for heavy embeds (chat widgets, video players).

### 6.k Production hygiene
- **How:**
  1. **Source maps:** open a JS file > Response tab and look for a last line of `//# sourceMappingURL=...`, or a `SourceMap` response header. Open that `.map` URL in a new tab. If it downloads publicly, your source code is exposed. DevTools fetches source maps itself, so they do not appear as page requests.
  2. **Dev bundles:** JS responses that are not minified, file names like `*.development.js`, React development warnings in the Console.
  3. **Debug or mock endpoints:** scan the Fetch/XHR list for `/debug`, `/mock`, `/test`, localhost URLs, or staging hosts in prod.
  4. Verbose logging endpoints, or production analytics firing in non-production environments.
- **Fix direction:** upload source maps only to the error-tracking service or restrict access to them, use production build flags, use configuration per environment.

---

## 7. Measuring impact (before you write a savings estimate)

1. **Blocking simulation:** block the request or domain (Request conditions), run a Cold pass, and compare the Runs values with the baseline. The difference is the upper limit of the saving. This only counts if the page still works.
2. **Individual request throttling (Chrome 145+):** right-click > **Throttle request** to see how much a slow API or third party delays rendering.
3. **Header overrides (optional):** right-click a request > **Override headers**. This needs a local overrides folder. Use it to test the effect of Cache-Control or compression locally before asking the backend team.
4. **Lighthouse panel:** Mode = Navigation, Device = Mobile or Desktop (match Runs), Category = Performance. Run it 3 times. Use it to cross-check LCP, total byte weight and opportunities. It does not replace the Network data.
5. Record savings in **Findings**: Est. saving (kB / requests / ms). Set Confidence to `Confirmed` only if you measured the saving; otherwise use `Suspected`.

---

## 8. HAR → Excel with Power Query (full request log, no code)

1. In Excel: Data > Get Data > From File > From JSON. Set the file dialog to *All files* (or rename `.har` to `.json`) and select the HAR.
2. In the Power Query editor: click `log` > `entries` (List) > **To Table** > expand Column1.
3. Expand and keep these fields:

| HAR field | Request Log column | Conversion |
|---|---|---|
| `request.url` | URL / path | Remove tokens |
| `request.method` | Method | — |
| `response.status` | Status | — |
| `_resourceType` | Type | Chrome-specific field |
| `_initiator.type` / `_initiator.url` | Initiator | Chrome-specific field |
| `_priority` | Priority | Chrome-specific field |
| `startedDateTime` | Start offset (ms) | Subtract the first entry's timestamp |
| `timings.blocked` | Queue + stall (ms) | About equal to Queueing + Stalled; −1 = not applicable → 0 |
| `timings.dns` | DNS (ms) | −1 → 0 |
| `timings.connect` | Connect (ms) | Includes SSL, per the HAR spec |
| `timings.ssl` | SSL (ms) | −1 → 0 |
| `timings.wait` | TTFB (ms) | — |
| `timings.receive` | Download (ms) | — |
| `time` | Total (ms) | — |
| `response._transferSize` | Transfer (kB) | bytes ÷ 1000 |
| `response.content.size` | Resource (kB) | bytes ÷ 1000 |
| `response.headers` (name = content-encoding / cache-control) | Content-Encoding / Cache-Control | Expand the list and filter by name |
| `_fromCache` | Cache source | `memory` / `disk` when present |
| `response.httpVersion` | Protocol | — |

4. Reorder the columns in Power Query to match Request Log, then Close & Load to a scratch sheet.
5. Copy the values and paste them into **Request Log** as values only. Paste only into the input (yellow) columns so the formula (grey) columns keep working. Fill in the Run ID on every pasted row.

---

## 9. Tracker map

| Sheet | What you enter | When |
|---|---|---|
| Settings | Application info, thresholds, first-party domains | Once |
| Runs | One row per run: summary bar values, LCP, 3P figures, HAR file name | After every run |
| Page Summary | Page code and pass only; everything else is calculated | Once per page and pass |
| Request Log | Detailed requests: the median run, top offenders, finding evidence, or a HAR import | After choosing the median run |
| Checklist | Pass / Issue / N/A for each check on each page | During section 6 |
| Findings | One row per issue, with evidence, savings, severity and fix | When an Issue is confirmed |
| Lists | Dropdown values; edit them to add options | Rarely |

---

## 10. Validity rules and pitfalls

1. DevTools *Disable cache* and throttling apply only while DevTools is open, and only to that tab.
2. DevTools throttling is simulated inside the browser per request, not real network emulation. Compare a run only with runs that used the same profile.
3. localhost results do not represent production: there is no CDN, often no compression, and no real latency.
4. Service workers can serve responses (the Size column shows `(ServiceWorker)`). Unregister them for cold runs. To see the raw network temporarily, use Application > Service workers > *Bypass for network*.
5. Login state, A/B tests, feature flags and ads change which requests are made. Use the same account and flags for every run, and record the flags in Notes.
6. Finish time includes long-polling, websockets and beacons, and may never stop increasing. Apply the idle rule and note that you did.
7. "Transferred" includes headers and is close to zero for cached responses. Compare transfer with transfer and resource with resource.
8. Do not count `chrome-extension://` requests or requests made by DevTools itself.
9. One run proves nothing. Report medians and explain any page marked UNSTABLE.
10. Before a finding calls a request unnecessary, it must name what triggers the request and what uses its response, or state that nothing does.
11. Redact before sharing: URLs containing tokens, emails or IDs, and response bodies containing PII. A sanitized HAR removes only `Cookie`, `Set-Cookie` and `Authorization`.

---

## 11. Deliverable checklist

- [ ] Settings complete and thresholds agreed
- [ ] 3 Cold + 3 Warm runs for every in-scope page or step in Runs
- [ ] A Page Summary row for every page and pass; every UNSTABLE row explained
- [ ] Median run of each page logged in Request Log (or HAR imported)
- [ ] Checklist filled for every page, with no `Not checked` left
- [ ] A Finding for every Issue, with evidence, savings, severity, confidence and owner
- [ ] Sanitized HAR files and Coverage exports in one folder, with names matching Runs
- [ ] Findings sorted by Priority score, and the top items summarized for your manager
