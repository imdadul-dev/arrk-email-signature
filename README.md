# ARRK Europe — email signature

HTML email signature built from the Figma artboard
[*Artboard 1 copy — Email Signature*](https://www.figma.com/design/uCJKTKMsX21vBgiUms0C3P/ARRK-Email-Signature-%E2%80%94-Artboard-1-copy?node-id=11-3)
(node `11:3`, 700 × 177).

![preview](preview.png)

## Files

There are **two versions** — pick the one that matches how you're installing it (see "Which file do I use" below).

| Path | What it is |
| --- | --- |
| `signature.html` | Full table-based signature: live, selectable text; scales fluidly on any screen size. Correct wherever raw HTML is injected as-is (a signature management tool, a mail-merge system, most desktop clients' paste-from-browser flow). **Breaks in Gmail's own signature editor** — see below. |
| `gmail-signature.html` | Gmail-safe version: the whole card flattened into one image, plus three plain hyperlinked text lines (phone/web/email) underneath. Use this if you're pasting into Gmail's Settings → Signature box (web or app — they share one stored signature). |
| `images/signature-full.png` | The flattened card used by `gmail-signature.html`, rendered with the real Poppins font (baked into pixels, so Gmail's lack of webfont support doesn't matter here). |
| `images/left-panel.png` | Left half of `signature.html`'s card, pre-rendered: white ground + blue wedge + ARRK logo. |
| `images/icon-phone.png`, `icon-web.png`, `icon-mail.png` | Contact icons, 11 × 11. Used by `signature.html` only. |
| `images/badges.png` | Accreditation strip, 164 × 35. Used by `signature.html` only. |
| `tools/` | Build and verification scripts, plus their source images/fonts. Not shipped (not pushed to the hosted repo). |

### Which file do I use?

**Gmail's signature editor rewrites pasted HTML on the way in** — it strips `<table>`/`<tr>`/`<td>` structure and drops background colors on cells, regardless of how correct the source markup is. This happens identically whether you edit the signature on gmail.com or in the Gmail app (same stored value, same editor). So:

- **Pasting into Gmail's own Settings → Signature box** (the common case if everyone sets their own signature by hand) → use **`gmail-signature.html`**. Edit the signature via Gmail on desktop (gmail.com → Settings → See all settings → General → Signature) rather than the Gmail mobile app's own editor — desktop has the more capable paste handling, and Gmail syncs the signature to the app automatically once saved, no need to redo it on mobile.
- **A signature management tool injects it server-side** (Exclaimer, CodeTwo, Xink, or similar — no one touches Gmail's editor by hand) → use **`signature.html`**. It renders correctly everywhere, including the Gmail app, once the raw HTML reaches the client without going through Gmail's own paste sanitizer.
- **Outlook desktop, Apple Mail, or any client where you paste directly into its own signature editor** (not Gmail's) → use **`signature.html`**.

## Hosting on jsDelivr

Images are served from jsDelivr's GitHub-backed CDN — no separate upload step,
jsDelivr just mirrors files out of a public GitHub repo:
[github.com/imdadul-dev/arrk-email-signature](https://github.com/imdadul-dev/arrk-email-signature),
already pushed and tagged. Current tags:

- **`v1.0.0`** — the five assets `signature.html` uses (`left-panel.png`,
  the three icons, `badges.png`).
- **`v1.1.0`** — adds `signature-full.png`, the flattened card
  `gmail-signature.html` uses. `v1.0.0`'s files are unchanged/still valid.

jsDelivr accepts the tag with or without its leading `v` — `@v1.1.0` and
`@1.1.0` both resolve to the same files, so either form in a URL is fine.

jsDelivr caches aggressively (its CDN layer refreshes roughly every 7 days,
sometimes slower). That's fine for a versioned tag, which should never change
contents once pushed — but it means **don't overwrite files under an existing
tag**. To update an image later, replace the file, commit, tag a new version
(`v1.2.0`), push the tag, and bump the version in the relevant `.html` file's
image URLs to match. Pinning to `@main` instead of a tag is possible but not
recommended — it also gets cached for a while, and installed signatures would
silently show stale images during that window.

To add a new version yourself:

```sh
# 1. from this folder, after editing/adding files under images/
git add images/ signature.html gmail-signature.html
git commit -m "describe the change"
git push origin main

# 2. tag the release the URLs should pin to
git tag v1.2.0
git push origin v1.2.0
```

You can sanity-check a URL resolves with:

```sh
curl -I https://cdn.jsdelivr.net/gh/imdadul-dev/arrk-email-signature@1.1.0/images/signature-full.png
```

(the first request after a tag is pushed can take a minute or two to
propagate — a 404 immediately after pushing isn't necessarily wrong. Force it
along with `curl https://purge.jsdelivr.net/gh/imdadul-dev/arrk-email-signature@1.1.0/images/signature-full.png`
if it's still 404 after a couple of minutes.)

## Installing

Repo's already pushed and tagged — the URLs in both files work as-is. If you
ever re-host the images elsewhere, find/replace the `cdn.jsdelivr.net/...`
prefix in the relevant `.html` file with your own HTTPS host.

**Gmail** (web or app — pick one file first, see "Which file do I use" above):

1. On desktop, go to gmail.com → Settings → See all settings → General → Signature.
2. Open `gmail-signature.html` in a browser, select the rendered signature
   (not the source), copy, and paste into the signature box.
3. Send yourself a test email and check it on both desktop and the Gmail app —
   Gmail's paste handling can still vary by version, so confirm the image and
   all three links survived before rolling it out further.
4. The Gmail app picks up the same signature automatically; nothing to
   configure there separately.

**Outlook / Apple Mail / most desktop clients:**

- Open `signature.html` in a browser, select the signature, copy, and paste
  into the client's own signature editor.
- If the client has a raw HTML source field instead (Outlook Web, some others),
  paste the markup between the `COPY FROM HERE` / `COPY TO HERE` comments.

**Company-wide signature tools** (Exclaimer, CodeTwo, Xink, etc.): feed them
`signature.html`'s markup between the `COPY FROM HERE` / `COPY TO HERE`
comments directly — these inject raw HTML without going through any editor's
paste sanitizer, so the full table version is correct here, Gmail app included.

## How it was built

The artboard's background is a `#3265AE` rectangle rotated 29.46°, so the
white/blue boundary is a diagonal. Email HTML has no reliable way to render a
rotated shape — no transforms, no clip paths, no SVG in Outlook — so the layout
splits at **x = 232**:

- **Left of 232** is flattened into a single raster (`images/left-panel.png`):
  white ground, anti-aliased blue wedge, and the ARRK logo composited at its
  design position. Rendered at 2× (464 × 354) and displayed at 232 × 177 so the
  diagonal stays clean on high-DPI screens.
- **Right of 232** is a plain table cell with `bgcolor="#3265AE"`, so all the
  text stays live: selectable, searchable, and linked (`tel:`, `mailto:`,
  `https:`). Only the icons and the badge strip are images there.

Everything is tables with inline styles and explicit `width`/`height`
attributes — no flexbox, no positioning, no external stylesheet — which is what
Outlook's Word rendering engine needs.

## Mobile responsiveness

`signature.html` shrinks fluidly on any screen width instead of overflowing.
This is deliberately **not** done with a `<style>`/media-query breakpoint —
whatever install path you use (paste into a signature editor, or "COPY FROM
HERE"/"COPY TO HERE" as a fragment), everything outside that copied `<table>`
— `<head>`, `<style>`, the viewport meta tag — gets left behind, so a media
query would just never apply. Every mobile client already understands the
two things this actually relies on:

- **Percentage widths, not fixed pixels.** Each column is a `%` of its
  parent (e.g. the left panel is `width="33%"` of the 700px design, ≈232/700)
  instead of a literal `px` value, both as the HTML `width` attribute and in
  the inline `style`, at every level the layout splits.
- **`table-layout:fixed` on every splitting table.** Without it, a table's
  default sizing algorithm (`table-layout:auto`) always grows past a declared
  percentage/`max-width` rather than shrink content to fit — a single
  unbreakable token (the email address, `giles.mason@arrkeurope.com`, is the
  worst offender) is enough to hold the entire card at its full desktop width
  on a phone screen. `table-layout:fixed` forces columns to honor the
  percentages regardless of content, letting text wrap instead.
- **Images get `width:100%;max-width:<design-px>;height:auto`** (plus the
  original `width`/`height` HTML attributes for Outlook), so they scale down
  with their cell rather than overflowing it.
- **`word-break:break-all` on the phone/web/email cells** — not
  `overflow-wrap`/`word-break:break-word`. Those only change *where a line
  breaks once the available width is already known*; they don't factor into
  the browser's minimum-content-width calculation that `table-layout:fixed`
  is trying to constrain, so a table can still be forced wide by an
  unbreakable string even with `overflow-wrap:anywhere` set. `break-all` is
  the one that actually shrinks the reported minimum width.
- **An `<!--[if mso]>` conditional wrapper** pins Outlook desktop (the one
  client that ignores `max-width` outright) to an exact 700px pane, so it
  keeps rendering pixel-identical to before — conditional comments are
  invisible, ordinary HTML comments to every other client, so this costs
  nothing elsewhere and survives being copied as a fragment.

`gmail-signature.html` doesn't need any of this: it's a single `max-width`-
constrained image, so it's fluid by construction.

Verifying this needed a specific workaround: headless Chrome's
`--window-size` flag has a floor around 500px in this environment — it won't
actually lay out a page narrower than that, so a naive
`--window-size=375,300 --screenshot` looks identical no matter what changes.
Real sub-500px verification loads the target file in an `<iframe width="320">`
inside a wrapper page instead — an iframe's width is ordinary CSS box sizing,
not subject to the browser window's minimum — and checks for zero horizontal
overflow at 320/375/700px. See `tools/viewport-test.html` if you rebuild this
check (regenerate it with `sed` per the pattern in git history — it isn't kept
in the repo since it's just a test harness, not a build artifact).

### Two deliberate deviations from Figma

- **Text starts at x = 232, not 228.5.** The 3.5px shift is what buys the exact
  diagonal: the raster/live-text seam has to fall on a whole pixel, and putting
  it at 232 keeps the wedge geometry pixel-accurate rather than introducing a
  visible notch at the top of the artboard. The address line shifts 5.3px for
  the same reason.
- **Poppins falls back to Arial.** Poppins is a webfont; Outlook and most
  desktop clients will not load one in a signature, so the stack is
  `'Poppins', Arial, Helvetica, sans-serif`. Clients that happen to have Poppins
  installed get the real thing. Line wrapping in the two "SPECIALISTS" lines is
  pinned with explicit `<br>` so it matches the design in either font.

## Rebuilding

Regenerate the left panel after changing the logo or the wedge geometry:

```sh
node tools/build-left-panel.js
```

Verify placement against the Figma reference (`tools/figma-ref.png`):

```sh
chrome --headless --disable-gpu --force-device-scale-factor=1 \
  --screenshot=render1x.png --window-size=748,225 --hide-scrollbars signature.html
node tools/diff.js
```

`diff.js` compares measured geometry — the diagonal's sub-pixel position and the
bounding boxes of each block — rather than raw pixels, since the local font
fallback makes a pixel diff meaningless. Last run:

```
edge @ y=0     figma 231.88   built 231.84   delta -0.04
edge @ y=40    figma 209.25   built 209.25   delta  0.00
edge @ y=160   figma 141.43   built 141.47   delta +0.04
contact block  figma 527,22   built 527,22   delta +0,+0
badges         figma 514,77   built 514,77   delta +0,+0
```

The scripts use a small dependency-free PNG codec in `tools/png.js`, so no
`npm install` is needed — Node's built-in `zlib` does the work.
