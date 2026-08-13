# ARRK Europe — email signature

HTML email signature built from the Figma artboard
[*Artboard 1 copy — Email Signature*](https://www.figma.com/design/uCJKTKMsX21vBgiUms0C3P/ARRK-Email-Signature-%E2%80%94-Artboard-1-copy?node-id=11-3)
(node `11:3`, 700 × 177).

![preview](preview.png)

## Files

| Path | What it is |
| --- | --- |
| `signature.html` | The signature. Open in a browser to preview; the markup between the `COPY FROM/TO HERE` comments is what gets installed. |
| `images/left-panel.png` | Left half, pre-rendered: white ground + blue wedge + ARRK logo. |
| `images/icon-phone.png`, `icon-web.png`, `icon-mail.png` | Contact icons, 11 × 11. |
| `images/badges.png` | Accreditation strip, 164 × 35. |
| `tools/` | Build and verification scripts, plus their source images. Not shipped. |

## Hosting on jsDelivr

Images are served from jsDelivr's GitHub-backed CDN — no separate upload step,
jsDelivr just mirrors files out of a public GitHub repo.
`signature.html` already points at
`https://cdn.jsdelivr.net/gh/imdadul-dev/arrk-email-signature@v1.0.0/images/...`,
which resolves once this repo is pushed and tagged:

```sh
# 1. create an empty PUBLIC repo named arrk-email-signature under imdadul-dev
#    on github.com first (no README/license — this folder already has one)

# 2. from this folder:
git remote add origin https://github.com/imdadul-dev/arrk-email-signature.git
git push -u origin main

# 3. tag the release the URLs pin to
git tag v1.0.0
git push origin v1.0.0
```

jsDelivr caches aggressively (its CDN layer refreshes roughly every 7 days,
sometimes slower). That's fine for a versioned tag like `@v1.0.0`, which should
never change contents once pushed — but it means **don't overwrite files under
an existing tag**. To update an image later, replace the file, commit, tag a
new version (`v1.0.1`), push the tag, and bump the version in `signature.html`'s
image URLs to match. Pinning to `@main` instead of a tag is possible but not
recommended — it also gets cached for a while, and installed signatures would
silently show stale images during that window.

You can sanity-check a URL resolves with:

```sh
curl -I https://cdn.jsdelivr.net/gh/imdadul-dev/arrk-email-signature@v1.0.0/images/left-panel.png
```

(the first request after a tag is pushed can take a minute or two to
propagate — a 404 immediately after pushing isn't necessarily wrong, retry
shortly after)

## Installing

1. **Push and tag the repo** — see "Hosting on jsDelivr" above. Skip this if
   you're hosting images elsewhere and find/replace the `cdn.jsdelivr.net/...`
   prefix in `signature.html` with your own HTTPS host instead.
2. **Install it.**
   - *Outlook / Apple Mail / most desktop clients:* open `signature.html` in a
     browser, select the signature, copy, and paste into the signature editor.
   - *Gmail, Outlook Web, or any client with an HTML source field:* paste the
     markup between the `COPY FROM HERE` / `COPY TO HERE` comments.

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
