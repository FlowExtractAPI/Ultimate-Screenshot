**[Ultimate Screenshot](https://apify.com/dz_omar/ultimate-screenshot?fpr=smcx63)** captures **any web page as a JPEG, PNG, PDF, MP4 or GIF** — the visible window or **the whole page**, on desktop or **131 phone and tablet presets**, with **cookie banners and chat widgets hidden** and **lazy-loaded content scrolled into view** first.

Perfect for **agencies** archiving client sites, **QA and product teams** building visual checks, and **marketers** who need a scroll-through clip of a landing page.

[![Ultimate Screenshot](https://raw.githubusercontent.com/FlowExtractAPI/Ultimate-Screenshot/refs/heads/main/Ultimate%20Screenshot.png)](https://apify.com/dz_omar/ultimate-screenshot?fpr=smcx63)

## What does Ultimate Screenshot do?

| Format | What you get | Typical use |
|---|---|---|
| **JPEG** | Compressed image, quality you choose | Bulk archiving, thumbnails, previews |
| **PNG** | Lossless image | Design review, pixel comparisons |
| **PDF** | Printable document — paper size, margins, orientation | Reports, invoices, compliance records |
| **MP4** | Up to a 30-second recording | Landing-page walkthroughs, demos |
| **GIF** | Up to a 10-second looping animation | Social posts, docs, changelog entries |

- **Full page or window** — every format, top to bottom or as the visible window.
- **131 device presets** — screen size, pixel density and browser identity in one setting.
- **Clean captures** — hide cookie banners, chat bubbles and sticky headers by CSS selector; wait for a selector before capturing.
- **Signed-in pages** — pass cookies for pages your own account can access.
- **Honest results** — the `notes` field reports anything the Actor did that you didn't ask for (a clipped tall page, a scroll stopped at the limit, a shortened recording).

### What does each result contain?

| Field | What it tells you |
|---|---|
| `status` | `success` when a file was produced, `failed` when the page returned nothing |
| `screenshot_url` / `screenshot_image` | Direct download link for the file |
| `content_Type`, `fileName`, `fileSizeBytes` | What the file is and how big |
| `linkUrl` / `finalUrl` | What you asked for, and where the page ended up after redirects |
| `pageTitle`, `httpStatus` | The page's own title and status code |
| `frames`, `durationSeconds` | Recordings only |
| `captureMs` | Time from opening the page to saving the file |
| `error`, `notes` | What went wrong, or what the Actor adjusted |

Files are grouped in the run's storage as **Screenshots** (`screenshot-`), **Videos & GIFs** (`video-`) and **PDF documents** (`document-`).

### Why use Ultimate Screenshot on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks), **file storage** and **proxies** without managing browsers.

## How to capture web pages

1. Open [Ultimate Screenshot](https://apify.com/dz_omar/ultimate-screenshot?fpr=smcx63) in Apify Console.
2. Add the addresses to **Link URLs**, one per line (a bare domain like `example.com` is fine).
3. Pick the **Output format** and whether to capture the **full page**.
4. Optionally choose a **device**, **hide selectors**, turn on **scroll to bottom**, or set the recording length.
5. Click **Start**, then open each file link, or fetch the results over the API.

## How much does it cost to capture web pages?

You pay per capture — platform usage is included, and there's no start fee:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Page capture (per saved file) | $0.007 | $0.006 | $0.0055 | $0.005 |
| Extra attempt (only when a site refuses datacenter addresses) | $0.005 | $0.0045 | $0.004 | $0.0035 |
| Video frame (per MP4/GIF frame) | $0.00035 | $0.0003 | $0.00025 | $0.00025 |

| Run | Frames | Total on BRONZE |
|---|---|---|
| One screenshot or PDF | — | $0.006 |
| Ten screenshots | — | $0.060 |
| 5-second GIF at 10 fps | 50 | ~$0.021 |
| 10-second MP4 at 30 fps | 300 | ~$0.096 |

- A slow page costs the same as a fast one; stills and PDFs never pay the frame charge.
- Addresses that produce no file are never charged the capture fee.

## Input and output examples

### Input

```json
{
    "linkUrls": ["https://example.com"],
    "outputFormat": "png",
    "fullPage": true,
    "scrollToBottom": true,
    "maxScrollSeconds": 15,
    "device": "iPhone 15 Pro",
    "waitForSelector": "#main-content",
    "hideSelectors": ["#cookie-banner", ".chat-widget", ".sticky-header"]
}
```

A scroll-through video:

```json
{
    "linkUrls": ["https://example.com"],
    "outputFormat": "mp4",
    "recordingMode": "scroll",
    "recordSeconds": 10,
    "fps": 15
}
```

| Setting | Default | What it does |
|---|---|---|
| `waitUntil` | `load` | When the page counts as ready |
| `timeouT` | `30` s | Page load timeout per attempt |
| `maxRetries` | `2` | Extra attempts when a page fails to load |
| `delayBeforeScreenshot` | `1000` ms | Pause after the page is ready |
| `waitForSelector` | — | CSS selector to wait for |
| `scrollToBottom` / `maxScrollSeconds` / `delayAfterScrolling` | `false` / `15` s / `500` ms | Scroll so lazy content loads |
| `hideSelectors` | — | CSS selectors to hide, applied as soon as the page opens |
| `recordingMode` / `recordSeconds` / `fps` | `scroll` / `5` / `10` | Video & GIF (GIF ≤10 s/15 fps, MP4 ≤30 s/30 fps) |
| `jpegQuality` | `85` | JPEG only |
| `printBackground` / `formaT` / `landscape` / `toP` `righT` `bottoM` `lefT` | `true` / `A4` / `false` / `0` mm | PDF options |
| `device` | — | One of 131 presets; replaces the window size |
| `window_Width` / `window_Height` | `1920` × `1080` | Browser window |
| `userAgent`, `cookies`, `proxyConfig`, `enableSSL` | — | Identity, session, proxy, certificate checks |

### Output

```json
{
    "status": "success",
    "format": "jpeg",
    "linkUrl": "https://example.com",
    "finalUrl": "https://example.com/",
    "screenshot_url": "https://api.apify.com/v2/key-value-stores/.../records/capture-001-....jpg",
    "screenshot_image": "https://api.apify.com/v2/key-value-stores/.../records/capture-001-....jpg",
    "content_Type": "image/jpeg",
    "fileName": "capture-001-20260904211602-nyyjjkaa.jpg",
    "fileSizeBytes": 24576,
    "pageTitle": "Example Domain",
    "httpStatus": 200,
    "width": 1920,
    "height": 1080,
    "durationSeconds": null,
    "frames": null,
    "captureMs": 2388,
    "error": null,
    "notes": null,
    "capturedAt": "2026-09-04T21:16:02.463Z"
}
```

`screenshot_image`, `content_Type`, `linkUrl` and `screenshot_url` keep their version-1 names, so existing integrations need no change.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63)** | Powerful file downloader with proxy support, automatic retries, and cloud storage. |
| **[Website Screenshot](https://apify.com/dz_omar/screenshot?fpr=smcx63)** | Full-page website screenshots with custom viewports and cookie authentication |
| **[Multilingual Data Transformer](https://apify.com/dz_omar/multilingual-data-transformer?fpr=smcx63)** | JSON Translation 20+ Languages |
| **[Network Security Scanner](https://apify.com/dz_omar/network-security-scanner?fpr=smcx63)** | SSL certificate details, headers & page titles for IPs or whole subnets |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### How do I find the selector of a cookie banner?

Right-click the banner → **Inspect**, click upwards until the highlight covers the whole banner, then use its `id` with `#` or its `class` with `.`. Common ones:

| Platform | Selector |
|---|---|
| OneTrust | `#onetrust-consent-sdk` |
| Cookiebot | `#CybotCookiebotDialog` |
| Osano | `.osano-cm-window` |
| Quantcast / TCF | `.qc-cmp2-container` |
| Usercentrics | `#usercentrics-root` |
| CookieYes | `.cky-consent-container` |

Hiding is a style rule applied as the page opens, so late banners are caught too; if a selector matches nothing, `notes` says so.

### What are the limits?

Scrolling stops at your `maxScrollSeconds` (at most 60 s), full-page images are clipped at 16,000 px (the tallest a browser renders in one pass), and recordings are capped at 300 frames per page — each time with a note.

### Why was I charged an extra attempt?

A few sites (Facebook's Ad Library is the well-known one) serve an empty page to datacenter addresses, so the capture is retried from a different address, up to three times. Each attempt is a real page load and is charged; if every address is refused, the capture fee itself is not.

### Can I capture pages behind a login?

Yes, for accounts you own: pass that session's cookies (e.g. exported with Cookie Editor).

### Can I use Ultimate Screenshot in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Your access only** — public pages, or pages your own account can access through your cookies.
- **Rate limiting** — one browser session per capture, with bounded retries.
- **Data protection** — files are stored only in your own Apify storage.
- **Commercial use** — suitable for archiving, QA and marketing.
- Respect the captured sites' terms and copyright when you reuse captures.

---

*Ultimate Screenshot — by FlowExtract API. Turn any website into structured data.*
