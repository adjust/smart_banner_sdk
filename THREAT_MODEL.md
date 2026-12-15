1. Overview

adjust/smart_banner_sdk is the browser SDK that Adjust customers embed on their own mobile websites to show an "install / open the app" smart banner. It runs as first-party JavaScript inside the customer's origin, on pages Adjust does not control. It is distributed in two ways: as the npm package `@adjustcom/smart-banner-sdk` (`sdk/package.json`), and as a UMD bundle on `https://cdn.adjust.com/` that customers load with the async loading snippet (`loading-snippet.js`, minified to `sdk/dist/loading-snippet.min.js`, and reproduced in `README.md`). The snippet loads `adjust-smart-banner-latest.min.js` by default, so a change to the CDN object reaches every customer page that uses it within the CDN cache window (about 30 minutes according to `README.md`).

Review basis: this model is based on the repository source, not on the README alone. Files examined: `sdk/src/main.ts`, `sdk/src/types.ts`, `sdk/src/globals.ts`, `sdk/src/domain/smart-banner.ts`, `sdk/src/domain/dismiss-handler.ts`, `sdk/src/domain/banner-provider.ts`, `sdk/src/domain/banners-filter/{banner-selector,display-rules,types}.ts`, `sdk/src/domain/link-builder/{tracker-builder,impression-link-builder}.ts`, `sdk/src/data/{api,types,data-source}.ts`, `sdk/src/data/converters/*.ts`, `sdk/src/data/repositories/smart-banner-repository.ts`, `sdk/src/data/storage/{local-storage,storage-factory}.ts`, `sdk/src/network/*.ts`, `sdk/src/utils/{template-interpolation,parse-get-params,get-url-path-and-params,language,json,snake-to-camel-case,detect-platform}.ts`, `layout/index.ts`, `layout/src/*.ts` and `layout/src/*/index.ts`, `sdk/webpack.config.js`, `package.json`, `sdk/package.json`, `loading-snippet.js`, `.github/workflows/*.yml`, `CHANGELOG.md`, `README.md`, the fixtures in `fake-data/`, and `test/domain/link-builder/tracker-builder.spec.ts`. The Adjust backend that serves `/smart_banner`, the dashboard where banners are configured, the CDN bucket configuration and the npm org settings are outside this repo and were not reviewed.

Runtime flow:
1. The customer page calls `AdjustSmartBanner.init({ appToken, language, iosDeepLinkPath, androidDeepLinkPath, context, bannerParent, onCreated, onDismissed, logLevel })` (`sdk/src/main.ts`). Before the bundle loads, calls are queued by the snippet in `window.AdjustSmartBanner_q`.
2. `getPlatform()` (`sdk/src/utils/detect-platform.ts`) picks `ios` or `android` from the UA, UA-CH and touch capability. On any other platform the SDK stops.
3. `SmartBannerApi.retrieve` (`sdk/src/data/api.ts`) sends `GET https://app.adjust.com/smart_banner?app_token=…&platform=…&data_version=v1` through `XhrNetwork` (`sdk/src/network/xhr-network.ts`; endpoint set in `sdk/src/network/network-factory.ts`). The request uses `XMLHttpRequest` and sends `Client-SDK` and `Content-Type` headers. It does not set `withCredentials`. The response is cached in memory, keyed by app token (`sdk/src/data/repositories/smart-banner-repository.ts`).
4. `convertResponseToSmartBanners` normalises the banner list. `DisplayRules` (`sdk/src/domain/banners-filter/display-rules.ts`) compiles each backend-supplied `display_rules` string with `new RegExp(rule, 'i')` and tests it against `window.location.href`. `BannerSelector` picks one matching banner at random, taking dismissal state into account.
5. `SmartBanner.prepareDataForRender` (`sdk/src/domain/smart-banner.ts`) builds:
   - the view data (`sdk/src/data/converters/smart-banner-for-view.ts`): every remaining backend field, converted to camelCase and merged with the localisation;
   - the click/tracker URL (`TrackerBuilder.build`);
   - the impression URL (`ImpressionLinkBuilder.build`).
   Both URLs come from backend `{placeholder}` templates, filled by `interpolate()` (`sdk/src/utils/template-interpolation.ts`) from a merged context of page query parameters, backend context, customer-supplied deep link paths and context, and derived values (`adj_link`, `web_url_path`, `separator`).
6. The layout package (`layout/src/*`) creates the DOM: a `div` root attached to `document.body` or to the customer's `bannerParent`, the app icon `<img>`, title and description (`innerText`), an action `<a target="_top" href=trackerUrl>`, a 0x0 impression `<img src=impressionUrl>`, and one `<link rel=stylesheet href=font.source>` in `document.head` for each custom font (`layout/src/font-loader.ts`). Component CSS is injected by webpack `style-loader` (`sdk/webpack.config.js`).
7. On dismiss, `DismissHandler` (`sdk/src/domain/dismiss-handler.ts`) writes `localStorage["adjust-smart-banner.<banner.id>"] = <timestamp>` on the customer origin (`sdk/src/data/storage/local-storage.ts`). If localStorage is not available it falls back to in-memory storage.

Key components:
- Public API and bootstrap: `sdk/src/main.ts`, `loading-snippet.js`.
- Banner fetch: `sdk/src/data/api.ts`, `sdk/src/network/xhr-network.ts`, `sdk/src/network/network-factory.ts`.
- Banner selection and targeting: `sdk/src/domain/banners-filter/display-rules.ts`, `sdk/src/domain/banners-filter/banner-selector.ts`.
- Link construction (deep links, click IDs, impression): `sdk/src/domain/link-builder/tracker-builder.ts`, `sdk/src/domain/link-builder/impression-link-builder.ts`, `sdk/src/utils/parse-get-params.ts`, `sdk/src/utils/get-url-path-and-params.ts`, `sdk/src/utils/template-interpolation.ts`.
- DOM rendering: `layout/src/smart-banner-view.ts`, `layout/src/banner-body/index.ts`, `layout/src/action-button/index.ts`, `layout/src/app-icon/index.ts`, `layout/src/text/index.ts`, `layout/src/impression-pixel/index.ts`, `layout/src/dismiss-button/index.ts`, `layout/src/font-loader.ts`.
- Persistence on the customer origin: `sdk/src/data/storage/*`.
- Build and release: `sdk/webpack.config.js`, `package.json` (`build`, `build:ci`, `build:ci:artifacts`, `publish:sync-repos`), `.github/workflows/{createRelease,npmPublish,cdnPublish,createPullRequest,inspections}.yml`. The committed `sdk/dist/*` files are the released bundle.
- Not shipped: `demo/*` (a local dev playground that uses `innerHTML`), `fake-data/*`, `test/*`.

Security goals for this repo:
- Customer-origin integrity: nothing the SDK fetches or reads may run script or inject markup or CSS into the customer's page beyond the banner itself. The SDK runs with the full privileges of the customer's origin (cookies, DOM, same-origin APIs), so an XSS here is an XSS on every customer site that serves the affected banner.
- Distribution integrity: the bytes served from `cdn.adjust.com/adjust-smart-banner-*.js` and published to npm must be exactly what was reviewed and built from this repo. A supply-chain compromise here is one change with a blast radius across all customers. This is the highest-impact asset in the repo.
- Link integrity: the click URL must point at the Adjust link domain and campaign configured by the customer. A visitor or a crafted inbound URL must not be able to change where the banner sends the user (open redirect or phishing via a trusted customer page), and must not be able to replace attribution parameters (tracker, campaign, click IDs) that the backend or customer set. `CHANGELOG.md` 1.3.2 records an earlier attribution-hijacking fix in this area.
- Privacy minimisation: the SDK should send Adjust only what the banner needs. Today the page URL (`adj_link`, `web_url_path`) and page query parameters can flow into click and impression URLs, and the impression pixel fires on render. Sensitive tokens in customer URLs (reset links, session IDs, emails) must not be forwarded unintentionally.
- Availability of the host page: a bad banner config must not hang or break the customer's page.

2. Threat model, Trust boundaries and assumptions

Adjust backend → SDK (banner configuration). The JSON from `GET {app.adjust.com}/smart_banner` is the main input. Every field is used without validation, including `icon_url`, `background_image_url`, `title_font.source` and the other `*_font.source` values, the colours, `display_rules` (raw regex source), `tracker_url.template`, `tracker_url.impression_url` and `tracker_url.context`, and the `localizations` texts. The content is written by customer users in the Adjust dashboard, or by Adjust staff. So the effective trust boundary is "any dashboard user who can edit banners for an app token → script-adjacent capabilities on the customer's live site". The SDK treats this channel as trusted. Text goes through `innerText`, but URLs, CSS-bearing values and regexes are not constrained.

Customer page code → SDK (integrator input). `init` options, `setContext`, `setIosDeepLinkPath`, `setAndroidDeepLinkPath`, `setLanguage` and `bannerParent` are trusted integrator input. Many integrations feed these values from the current URL (for example a product ID). Values are interpolated into the tracker URL without URL-encoding, except `deep_link`, which is encoded. Customer-side data therefore becomes link structure.

Page URL / inbound visitor → SDK (attacker-controllable). `window.location.href` is captured in `SmartBanner.url` and is untrusted: anyone can send a victim a link to the customer's page with any query string or fragment. It reaches:
- `parseGetParams` (`sdk/src/utils/parse-get-params.ts`). This splits on the first `?` and on `&`/`=` and does no decoding. Because it does not strip the fragment, the text after `#` is also parsed into the last parameter or into new parameters.
- The tracker and impression contexts, at the lowest priority (they fill only placeholders the backend or customer did not supply).
- `addNetworkClickIds`. Values for `fbclid`, `gclid`, `ttclid` and similar are appended raw as `&<id>=<value>`, using the highest-priority context source.
- `web_url_path`, the raw `pathname + search` from `getUrlPathAndParams`, which is not encoded.
- `adj_link`, the full URL with `encodeURIComponent`.
- `DisplayRules` regex evaluation.

SDK → Adjust endpoints and other third parties (egress from the visitor's browser). The SDK sends:
- the banner fetch (app token, platform);
- the impression pixel (`<img src>`, fired automatically on render);
- the click navigation (`target=_top`);
- requests to whatever hosts the backend names in `icon_url`, `background_image_url` and font `source`. These can be any origin. They receive the visitor's IP, UA and Referer, according to the customer's referrer policy.

SDK → customer-origin storage. localStorage keys `adjust-smart-banner.<id>` hold a dismissal timestamp. No cookies are written by this code. Other same-origin scripts can read or overwrite these keys. The only effect is on banner display timing.

Build and distribution boundary (repo → GitHub Actions → npm / GCS-backed CDN). A published GitHub release triggers:
- `npmPublish.yml`: it runs `npm ci` and `npm run build`, packs the `sdk` workspace and runs `npm publish` with `id-token: write`. No `NODE_AUTH_TOKEN` appears in the workflow, so publishing relies on npm trusted publishing (OIDC) or on configuration outside this file.
- `cdnPublish.yml`: it runs `npm ci` and `npm run build:ci`, authenticates to Google Cloud project `websdk` through Workload Identity Federation (`id-token: write`), and uploads `sdk/dist/artifacts` to bucket `adjust-sb-sdk`. That includes the overwrite of `adjust-smart-banner-latest*.js`.
Each job rebuilds from source with `npm ci`, so the devDependency tree (webpack, terser, loaders, sass and so on, pinned only through `package-lock.json`) runs with OIDC credentials that can write the CDN bucket. Third-party actions are pinned by mutable tag (`actions/checkout@v4`, `actions/setup-node@v4`, `google-github-actions/auth@v3`, `google-github-actions/upload-cloud-storage@v3`, `ncipollo/release-action@v1`). `createRelease.yml` (contents: write) creates a draft release from `main` when `VERSION` changes. `createPullRequest.yml` interpolates `${{ github.ref_name }}` into bash for pushes to `v*` branches. `package.json` `publish:sync-repos` and the `repository` URL point at an upstream `adjust/smart_banner_sdk_dev` repository that is mirrored here, so the real source of truth for releases may sit outside this repo.

Assumptions (not enforced in this repo):
- The `/smart_banner` backend authenticates dashboard writes, scopes banner configs per app, and validates URLs (scheme `https`, allowed hosts for `domain`, fonts and images), templates and regexes before serving them. The SDK assumes it does.
- `tracker_url.context.domain` and `tracker` are always supplied by the backend. If either were missing, a page query parameter of the same name would fill the placeholder.
- `app.adjust.com` and `cdn.adjust.com` are served only over HTTPS with valid certificates. The loading snippet hard-codes https and has no Subresource Integrity. SRI could not work with `-latest` anyway.
- The GCS bucket `adjust-sb-sdk` and the CDN in front of it accept writes only from the WIF principal bound to this repo's workflow, and the WIF provider is restricted by repository (and ideally by ref or environment). Those conditions live in GCP, not here.
- The npm package `@adjustcom/smart-banner-sdk` has 2FA or trusted-publisher restrictions and a small maintainer set.
- Releases are cut only by trusted maintainers. Branch protection on `main` and release permissions are configured in GitHub.
- Customers decide their own CSP. The SDK needs `script-src cdn.adjust.com`, `connect-src app.adjust.com`, and `img-src`/`style-src` for whatever the backend names.

3. Attack surface, mitigations and attacker stories

3.1 DOM rendering of backend-supplied banner content (customer-origin XSS and CSS injection)

Attack surface:
- `layout/src/text/index.ts` writes `title` and `description` with `innerText`. `layout/src/action-button/index.ts` writes `buttonText` with `innerText` and sets `link.href = trackerUrl`. `layout/src/app-icon/index.ts` writes the first letter of `appName` with `innerText`.
- `layout/src/app-icon/index.ts` sets `image.src = iconUrl`. `layout/src/banner-body/index.ts` sets `style.backgroundImage = url(${backgroundImageUrl})` (unquoted, through CSSOM) and `style.backgroundColor`.
- Colours and font families are set through `element.style.*` in `layout/src/text/index.ts`, `action-button`, `dismiss-button` and `banner-body`.
- `layout/src/font-loader.ts` appends `<link rel="stylesheet" href=font.source>` to `document.head`. This is a stylesheet from a backend-chosen origin, and it applies to the whole customer page, not only to the banner. It is reachable through `titleFont`, `descriptionFont` and `buttonFont`. These are not declared in `SmartBannerResponseData`, but they pass through because `convertSmartBannerDataForView` spreads `...rest` (`sdk/src/data/converters/smart-banner-for-view.ts`).
- `layout/src/dismiss-button/index.ts` uses `innerHTML = cross`. `cross` is a static SVG bundled at build time through `svg-inline-loader`, not data.
- `convertSmartBannerDataForView` and `snakeToCamelCase` (`sdk/src/utils/snake-to-camel-case.ts`) copy every unknown backend key into the view data, so a new layout field becomes backend-controlled the moment it is added.

Mitigations:
- No `innerHTML`, `insertAdjacentHTML`, `document.write`, `eval` or `new Function` is applied to data in `sdk/src` or `layout/src`. All text goes through `innerText`.
- Styles are set through CSSOM properties, not `style` attribute strings or `<style>` text. An invalid value is dropped instead of breaking out into new rules. Class names come from CSS modules with a hashed `adjust-sb_` prefix.
- `parseJson` (`sdk/src/utils/json.ts`) wraps `JSON.parse`. There is no reviver and no prototype-merging of the parsed object into shared state.

Attacker stories:
- A dashboard user, or anyone who can write a banner config for the app token, sets a font `source` to an attacker-hosted stylesheet. `FontLoader.addFontStylesheet` loads it into `document.head` of the customer's site. Global CSS can restyle or overlay the customer's login or checkout UI, or exfiltrate attribute values through attribute selectors and `url()`, for example CSRF tokens in hidden inputs or prefilled emails. The SDK does no host allow-listing on `font.source`. Whether this is reachable depends on whether the dashboard/backend exposes or validates font sources, which is not visible in this repo.
- A banner config whose `tracker_url.template` evaluates to `javascript:...` would be written into `<a href>` by `ActionButton.applyUrl` and run in the customer's origin when tapped. `target="_top"` would also run it in the top frame when the banner sits in an iframe. Nothing in `TrackerBuilder` or `ActionButton` checks the scheme. The same applies if the template begins with a placeholder that ends up filled from a lower-trust source (see 3.2).
- A future layout change renders a new backend string with `innerHTML`, or as an attribute that takes a URL (`srcdoc`, `formaction`). Because `smart-banner-for-view.ts` passes through every key, the backend could reach that sink with no converter change. Scanners should flag any new HTML or URL sink in `layout/src` that reads from `SmartBannerViewData`.

3.2 Tracker, deep link and impression URL construction (parameter injection, open redirect, attribution hijacking)

Attack surface:
- `TrackerBuilder.build` (`sdk/src/domain/link-builder/tracker-builder.ts`) merges, from lowest to highest priority: `parseGetParams(pageUrl)`, backend `context`, the backward-compatible aliases, the customer's `iosDeepLinkPath`/`androidDeepLinkPath`, the customer's `context`, and then `adj_link`, `web_url_path` and `separator`. It then runs `interpolate()`. Values are substituted verbatim with `String(value)` and no per-component encoding, except `adj_link` and `deep_link`, which are encoded. Missing placeholders become the literal `none`.
- `buildDeeplink` interpolates the backend deep link template twice: first `{iosDeepLinkPath}` becomes the customer's path, then that path's own placeholders are filled from backend and customer context. The result goes into the template as `deep_link_path` without encoding (the iOS path segment) and as `deep_link` with encoding (Android).
- `adaptTemplate` replaces the first `?` in the template with `&` on iOS when the deep link path contains `?`.
- `web_url_path` (`sdk/src/utils/get-url-path-and-params.ts`) is the raw path and query string of the current page. It includes `&`-separated parameters chosen by whoever crafted the inbound link. Added in 1.3.0 for "Web URL based deep link routing" (`CHANGELOG.md`).
- `addNetworkClickIds` appends `&fbclid=…&gclid=…&ttclid=…` and similar values taken from the merged context. Page parameters are matched case-insensitively and appended without encoding.
- `parseGetParams` does not strip `#fragment`, so values from the fragment, which servers never see, enter the context.
- `ImpressionLinkBuilder.build` (`sdk/src/domain/link-builder/impression-link-builder.ts`) uses the same page-parameter merge for the impression pixel URL. The pixel fires on render, without any user interaction.

Mitigations:
- Since 1.3.2, page query parameters have the lowest priority, so they cannot override backend `context` keys such as `tracker`, `campaign` or `domain` that are present (comment in `tracker-builder.ts`; fix recorded in `CHANGELOG.md`).
- Values in `parseGetParams` cannot contain a raw `&` (split) or a second `=` (truncated by `split('=')` destructuring). Values come from `location.href`, which the browser has already percent-encoded for spaces, quotes and angle brackets.
- `adj_link` and the Android `deep_link` are `encodeURIComponent`-encoded.
- The backend templates in `fake-data/smart_banners.json` and `test/domain/link-builder/tracker-builder.spec.ts` start with `https://{domain}/`, so the scheme and host are fixed when `domain` comes from the backend.

Attacker stories:
- Redirect or parameter smuggling through `web_url_path`. If a banner template uses `{web_url_path}`, an attacker sends victims to `https://customer.example/promo?adj_redirect=https://evil.example&adj_t=<attacker tracker>`. The raw query is copied into the Adjust link, so the click from the customer's trusted page carries attacker-chosen Adjust link parameters. Depending on how Adjust's link servers resolve duplicate keys, that can mean a redirect target, a tracker or a campaign. The 1.3.2 lowest-priority fix does not cover this path, because `web_url_path` is a single derived value, not a context key.
- Placeholder fill-in. A template references a placeholder the backend does not set (for example `{adgroup}` or `{utm_source}` as in `fake-data/smart_banners.json`). Any inbound query string can then set it. This is intended for UTM pass-through. It is a vulnerability if the placeholder sits in a structural position, such as the start of the template or the host. Then `?domain=evil.example` or a leading-placeholder value like `javascript:` would control the destination.
- Customer-context injection on iOS. A customer calls `setIosDeepLinkPath('product/{id}')` and `setContext({ id: new URLSearchParams(location.search).get('id') })`. `URLSearchParams` decodes, so `?id=x%3Fadj_redirect%3Dhttps://evil` becomes `x?adj_redirect=https://evil`. That is written unencoded into the iOS path segment, and `adaptTemplate` then turns the template's own `?` into `&`. The attacker has added query parameters to the Adjust link. This needs the customer to pass URL-derived data, which the API encourages.
- Click-ID spoofing. `?gclid=<value>` on an inbound link is appended to every click, so an attacker can attribute installs to arbitrary ad-click IDs. This is low on its own, because click IDs are attacker-supplied by nature.

3.3 Banner targeting with backend regex (availability of the customer page)

Attack surface: `DisplayRules.and` and `DisplayRules.or` (`sdk/src/domain/banners-filter/display-rules.ts`) compile backend strings with `new RegExp(rule, 'i')` and test them against `window.location.href`, which is attacker-controlled through the inbound URL length and content. `PlacementCondition` nesting is recursive, with no depth limit.

Mitigations: the regexes come from the authenticated backend. Evaluation happens once per fetch (and again on `show()` after a URL change).

Attacker stories:
- A catastrophic-backtracking rule (for example `(a+)+$`), configured by mistake or by a hostile dashboard user, combined with a long crafted query string on an inbound link, hangs the main thread of the customer's page. This is ReDoS on the customer's origin. An invalid regex throws inside `fetchBanner`'s promise chain. That silently fails the banner without breaking the page.
- A deeply nested `display_rules` object causes unbounded recursion. This needs a malicious or buggy backend.

3.4 Data fetch, network and egress (privacy)

Attack surface:
- `XhrNetwork` (`sdk/src/network/xhr-network.ts`) sends `GET` with `Client-SDK` and `Content-Type: application/json` headers. That is a non-simple CORS request, so it is preflighted. It sends no cookies. The app token is public by design.
- Responses are parsed only if the status is 2xx. Error bodies are logged through `Logger.error` with `JSON.stringify(error)`.
- The endpoint is the constant `https://app.adjust.com`. `_DEV_ENDPOINT_` is used only when `_DEV_MODE_` is true at build time (`sdk/webpack.config.js`). In the committed production bundle `sdk/dist/adjust-smart-banner.js` both are `false`/`undefined`.
- Egress:
  - the impression pixel to a backend-defined URL, fired on every render, with the page parameters merged in;
  - the click URL, with `adj_link` = full page URL including query and fragment, plus `web_url_path`;
  - image and font fetches to arbitrary hosts named by the backend.
  Each of these gives the visitor's IP, UA and, depending on the customer's `Referrer-Policy`, the page URL to the target host.

Mitigations: no credentials (`withCredentials` unset), no customer cookies read, no fingerprinting beyond platform detection, and the language comes from `navigator.languages`. The SDK reads no device identifiers.

Attacker stories:
- A customer page URL carries a secret, for example `?reset_token=…`, `?email=…` or an OAuth `#access_token=…`. A template that uses `{adj_link}`, `{web_url_path}` or a matching placeholder forwards it to Adjust's click and impression servers. That is a privacy leak to Adjust logs that neither party intended. The fragment is included because `parseGetParams` and `adj_link` use the full `href`.
- A hostile banner config points `icon_url` or the impression template at an attacker-owned host. That host collects visitor IPs and Referer headers from every customer page view. This is tracking-pixel injection, which needs dashboard write access.

3.5 Persistence on the customer origin

Attack surface: `LocalStorage` (`sdk/src/data/storage/local-storage.ts`) writes `adjust-smart-banner.<banner.id>` with a JSON timestamp. `banner.id` comes from the backend. `StorageFactory.isLocalStorageSupported` writes and removes a probe key named after `new Date().toString()`.

Mitigations: values are parsed with `parseJson` and type-checked (`typeof dismissedDate !== 'number'` in `dismiss-handler.ts`). No cookies are set. Keys are namespaced.

Attacker stories: same-origin script, which already has full control of the page, can suppress the banner or force it to show. There is no cross-origin impact. Long dismissal periods are clamped in `scheduleCreation` (`MAX_TIMEOUT_DELAY`) to avoid a `setTimeout` overflow that would cause an immediate show (fixed in 1.3.3).

3.6 Global namespace and loading snippet

Attack surface: `loading-snippet.js` defines `window.AdjustSmartBanner` and `window.AdjustSmartBanner_q`. It reuses existing values if present (`window[sdkName] || {}`), loads the script from `https://cdn.adjust.com/adjust-smart-banner-latest.min.js` without `integrity` or `crossorigin`, and on load replays the queued calls with `apply`. It checks only that the method exists on the module.

Mitigations: the method list is fixed, so replay cannot call arbitrary properties outside `window.AdjustSmartBanner.default`. HTTPS is hard-coded.

Attacker stories: any change to the CDN object runs on every snippet integration within about 30 minutes (see 3.7). A page with DOM clobbering, such as an element with `id="AdjustSmartBanner"`, could pre-populate `window.AdjustSmartBanner` before the snippet runs. The snippet then attaches the queue methods to that element, which at worst breaks initialisation. This is low.

3.7 Build, release and CDN/npm supply chain

Attack surface:
- The release-triggered workflows `npmPublish.yml` and `cdnPublish.yml` both have `id-token: write`. Both rebuild from source with `npm ci`, so every build-time dependency in `package-lock.json` (webpack, terser, sass, the loaders, `npm-run-all`, api-extractor) runs with the ability to mint the GCP WIF token and the npm OIDC token.
- The CDN upload overwrites `adjust-smart-banner-latest*.js`, which is the file most customers load.
- `createRelease.yml` builds and attaches artifacts from `main`, with `contents: write`.
- `createPullRequest.yml` puts `${{ github.ref_name }}` into a `run:` script (`BRANCH="${{ github.ref_name }}"`). It runs only on pushes to `v*` branches, which needs write access.
- `inspections.yml` runs on `pull_request`, not `pull_request_target`, with default token permissions, and checks out the PR head.
- The released bundle is also committed under `sdk/dist/`. `createPullRequest.yml` checks that it matches a fresh build. The npm and CDN jobs publish a fresh build, not the committed dist.
- The mirror relationship with `adjust/smart_banner_sdk_dev` (`package.json` `repository`, `publish:sync-repos`) means a commit that lands there and is synced becomes a release here.

Mitigations: workflows are gated by `if: github.repository == 'adjust/smart_banner_sdk'`. OIDC is used instead of long-lived cloud keys. `npm ci` uses the lockfile. Node is pinned to an exact version (`node-version: '24.22.1'`, though with `check-latest: true`). The npm and CDN jobs have `contents: read`. The dist-drift check makes hidden edits to the committed bundle visible in review.

Attacker stories:
- A compromised transitive devDependency (a typo-squat or a hijacked maintainer of a webpack plugin), installed by `npm ci` in `cdnPublish.yml`, injects a payload into `sdk/dist/adjust-smart-banner.min.js` during the build. The artifact is not compared with the committed dist, so the payload goes to `adjust-sb-sdk/adjust-smart-banner-latest.min.js` and runs on every customer site. The same dependency could also use the WIF credential directly to overwrite other objects in the bucket.
- A moved tag on a third-party action (`google-github-actions/upload-cloud-storage@v3`, `ncipollo/release-action@v1`) runs attacker code in a job that holds the OIDC token.
- A maintainer account takeover lets the attacker publish a GitHub release, which triggers both publishes with no further approval. Neither job uses a GitHub `environment:` with required reviewers.
- The WIF provider `github-actions-sb-sdk` is configured too broadly in GCP (for example, not restricted to this repository or to release refs). Another repo or workflow in the org could then mint credentials for the bucket. This depends on GCP configuration that is not visible here.

3.8 Non-applicable / limited relevance

- Server-side classes (SQL injection, SSRF, server-side authz, multi-tenant data access, deserialization on a server): the repo has no server component. `/smart_banner` is implemented elsewhere. Tenant isolation of banner configs is the backend's responsibility.
- CSRF: the SDK makes only credential-less GET requests and holds no session. Not applicable.
- Secrets in code: the only identifier the SDK handles is the customer's public app token, which is visible in every customer page by design. No API keys, signing keys or tokens are embedded. CI uses OIDC rather than stored secrets (`secrets.GITHUB_TOKEN` only in `createPullRequest.yml`).
- Cookie theft or session fixation by the SDK: it neither reads nor writes cookies (the only mention is a code comment about `fbpid`).
- Prototype pollution: `parseGetParams` builds objects with spread syntax and computed keys. A `__proto__` key in a spread literal creates an own property, not a prototype write, and `snakeToCamelCase` uses `Object.fromEntries`. There is no deep-merge utility, so impact is limited. A new deep-merge helper over backend JSON or URL data would change this.
- The demo app (`demo/src/**`), which uses `innerHTML` freely, is a local development tool and is not published. It is out of scope unless it is deployed.
- `_DEV_ENDPOINT_` / `http://localhost` endpoint override: build-time only, compiled out of production bundles. Operator-only build configuration, not a remote injection path.

4. Criticality calibration (critical, high, medium, low)

Calibration rule: severity follows reachability and blast radius. The SDK runs in third-party customer origins, so "who can reach the sink" matters more than how severe the sink sounds.
- **Critical**: an unauthenticated or boundary-crossing compromise of the core asset, with a direct path and no extra prerequisite.
- **High**: needs one additional real-world prerequisite (a hostile or compromised dashboard user, a compromised dependency, a maintainer token), but is realistic.
- **Medium**: a policy or hardening gap that matters only under a specific condition, or that degrades the system without granting access.
- **Low**: a defence-in-depth gap with no demonstrated path to impact.

Critical (example issue types):
- Script execution in customer origins triggered only by an inbound URL, for example page query or fragment data reaching an HTML sink or a `javascript:` href through the tracker template, with no dashboard access needed.
- Any path that modifies the published CDN `-latest` bundle or the npm package without maintainer credentials: a WIF provider usable by other repos, a writable bucket, or a hijacked action tag running in the publish jobs.
- A compromised build dependency or action that silently ships malicious code to `cdn.adjust.com`.

High (example issue types):
- Banner config fields that a customer dashboard user (a lower-trust actor than Adjust) can set and that lead to script or global CSS execution on the live site: an unvalidated `font.source` stylesheet, or a `javascript:`/`data:` tracker template. One prerequisite (dashboard write access), but it crosses from the Adjust dashboard into the customer's web origin, and potentially into another tenant's origin if backend scoping fails.
- Open redirect or Adjust-link parameter smuggling from an inbound URL into the banner's click target (for example through `web_url_path` or unencoded customer context), so that a trusted customer page sends visitors to an attacker destination.
- Attribution hijacking where inbound query data overrides backend-set `tracker` or `campaign` values (a regression of the 1.3.2 fix).
- Publishing workflow changes that remove OIDC scoping or add long-lived publish secrets.

Medium (example issue types):
- Forwarding sensitive customer URL contents (tokens, emails, fragment data) to Adjust or third-party hosts through `adj_link`, `web_url_path` or the impression pixel.
- ReDoS or unbounded recursion from backend `display_rules` against long inbound URLs, which freezes customer pages but grants no access.
- Inbound-URL click-ID spoofing (`gclid`, `fbclid` and so on) or placeholder fill-in for non-structural fields such as `adgroup`, affecting attribution data quality.
- Tracking-pixel or image-host injection through backend config (`icon_url`, `background_image_url`, impression template) that leaks visitor IPs and Referers to third parties.
- Third-party actions pinned by mutable tag instead of SHA, or a missing environment approval gate on the release-triggered publish jobs.

Low (example issue types):
- `${{ github.ref_name }}` interpolated into a shell script in `createPullRequest.yml`. This needs repo write access to push a `v*` branch, so it is operator-only and not remotely reachable. It is explicitly rejected from Critical/High.
- localStorage dismissal-key tampering by same-origin script, which already owns the page.
- DOM clobbering of `window.AdjustSmartBanner` causing initialisation failure.
- Missing SRI on the loading snippet. This is inherent to the `-latest` model, and the HTTPS-only CDN is assumed. Treat as Low unless combined with a demonstrated CDN or transport weakness.
- Verbose logging of URLs or errors at non-default log levels (`logLevel` defaults to `error`).
- Dev-only `_DEV_ENDPOINT_` and the `demo/` playground's `innerHTML` use: build-time or developer-only, not shipped, and not remotely reachable.
