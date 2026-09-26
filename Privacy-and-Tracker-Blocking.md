# 🔒 Privacy & Tracker Blocking

> **How MailVoyage protects your read-state: CSP hardening plus an optional email tracker blocker, ON by default.**

---

## What are email trackers?

Senders embed **invisible tracking pixels** in HTML mail — typically a 1×1
(or ≤2×2) transparent image whose `src` points at a dynamically generated
URL with no file extension, for example:

```
https://email.daytona.io/e/o/eyJlbWFpbF9pZCI6...==
https://email.scraperapi.com/e/o/eyJlbWFpbF9pZCI6...==
https://ibfffeh.r.bh.d.sendibt3.com/tr/op/I0Au4ILZky0NyLKDositkhRq...
https://www.facebook.com/email_open_log_pic.php?mid=...
http://tracking.rdphostings.info/tracking/open?msgid=...
```

When your browser fetches that image, the sender learns:

- Your email address is **active** (you're a valuable target for more spam)
- The **exact time** you opened the mail
- Your **IP address, user agent, and approximate location** (from the request headers)

These pixels are part of the analytics division of email campaigns —
they come with dynamic URLs, not real image files, which is exactly what
makes them detectable.

---

## How MailVoyage blocks them

The blocker has **two cooperating layers** in `src/lib/trackerBlocker.ts`:

### 1. Scrubber (primary defense)

`stripTrackersFromHtml()` removes tracker `<img>` tags from the mail HTML
**before it renders** — the browser never even makes the request, so the
read-receipt never fires.

### 2. Detector (drives the notice)

`countTrackersInHtml()` runs the same heuristics and returns the number of
pixels found. When at least one was scrubbed, the email view shows a
yellow banner above the mail body:

> ⚠️ *Blocked N tracking image(s) in this email. You can disable this from
> Privacy Settings.* — with a blue **Open Settings** button that navigates
> to `/settings`.

---

## Detection heuristics

The pattern list is intentionally **conservative** — a false positive
removes a real image (users notice); a false negative just means one
sender learns the mail was opened. We prefer under-blocking.

| Signal | Examples |
|---|---|
| ESP open-track paths | `/e/o/`, `/tr/op/`, `/tr/c`, `/track/open`, `/open_log`, `/open_log_pic.php` |
| Generic pixel paths | `/pixel.gif`, `/beacon/`, `/spacer.gif`, `/1x1.png`, `/clear.gif` |
| Tracking-style hostnames | `tracking.*`, `email.*`, `pixel.*`, `beacon.*` (when the path has no image extension) |
| Fingerprinted CDN chains | `*.r.bh.d.*` subdomain patterns (Sendibt3-style) |
| Size heuristic | ≤2×2 images with no real file extension (`.png`, `.jpg`, `.webp`, …) |

**What is NOT blocked:**

- Real remote images (even tiny layout spacers with image extensions)
- Personalised click links — `unsubscribe` buttons and promo CTAs still
  work. We never rewrite `<a>` targets, only images.
- `data:`, `cid:`, `blob:` URLs (local content, no network leak)

---

## The setting

- **Location:** Settings → Privacy → "Block email trackers"
- **Default:** ON
- **Persistence:** stored server-side in the existing `user_settings`
  key/value table under the key `block_trackers` (`"1"`/`"0"`) — the same
  table the inbox cache limit uses. No dedicated table, no migration.
- **Client cache:** mirrored in localStorage (`mailvoyage_block_trackers_v1`)
  so the first paint doesn't wait on the network; the server is the
  source of truth.
- **Sync:** fetched during the boot-sync (`/api/inbox/settings` returns
  `blockTrackers` alongside `inboxCacheLimit`); toggling it fires the
  existing `settings_updated` WebSocket signal so other tabs react
  without a reload.
- **In-app notice:** when a mail's pixels are removed, a yellow banner
  appears above the mail body with a shortcut to the Privacy page.

---

## Why not just CSP?

The Content-Security-Policy (`index.html` meta tag in dev, `nginx.conf`
header in production — identical strings) allows `img-src http: https:`
because mail HTML is rendered **in-page** and legitimately contains
remote images. CSP cannot express "block tracking but allow real
images" — both are HTTPS image URLs, sometimes from the same host. The
decision must be content-aware, which lives in the HTML-rewriting layer.

The CSP still provides the hard security backbone: `script-src 'self'`
kills any injected script, `object-src 'none'` and
`frame-ancestors 'self'` prevent embedding, and `base-uri`/`form-action
'self'` prevent hijack.

---

## Related pages

- [[API Reference]] — `GET`/`PUT /api/inbox/settings`
- [[Database Schema]] — `user_settings` table and known keys
- [[Frontend Architecture]] — render pipeline and `sanitizeEmailHtml`
- [[System Overview]] — CSP enforcement points
