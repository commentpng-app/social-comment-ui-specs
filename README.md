# Social Comment UI Specs

Reference measurements for recreating **TikTok, Instagram, YouTube, and Reddit comment UI** — fonts, font weights, sizes, corner radii, and colors — for designers, video editors, and front-end developers who need pixel-accurate comment overlays.

These values are the reference numbers used by the open rendering engine behind [CommentPNG](https://commentpng.com), a free browser-based comment & reply sticker PNG generator. They were measured against native app screenshots (2026) and are meant as a practical starting point, not official platform documentation.

> Want to skip the math? Generate any of these cards as a 4x transparent PNG at [commentpng.com](https://commentpng.com) — free, no watermark, no sign-up.

---

## Contents

- [TikTok](#tiktok)
- [Instagram](#instagram)
- [YouTube](#youtube)
- [Reddit](#reddit)
- [Font stacks](#font-stacks)
- [Machine-readable specs](#machine-readable-specs)
- [Rendering tips](#rendering-tips)

---

## TikTok

### Video Reply Sticker ("Reply to username's comment")

| Property | Value |
| --- | --- |
| Corner radius | `10px` (bottom-left corner is square and flows into the speech tail) |
| Avatar | `50 × 50px` circle, `20px` top offset |
| Header line | `"Reply to username's comment"` · `20px` · weight `600` · `#5A5A5A` |
| Comment body | `27.5px` · weight `700` · tight tracking · `#000000` (light) / `#FFFFFF` (dark) |
| Verified badge | Cyan check placed right after the username in the header |
| Creator tag | Not shown on reply stickers |

### Feed Comment Row

| Property | Value |
| --- | --- |
| Username | weight `600`, muted gray |
| Body | weight `400`–`500`, primary text color |
| Meta | timestamp + `Reply`, with like heart and count right-aligned |
| Blue search highlight | Selected phrase in TikTok link blue followed by a magnifier icon |

Generator: [TikTok comment generator](https://commentpng.com)

---

## Instagram

### Reels Comment Reply Sticker

| Property | Value |
| --- | --- |
| Corner radius | `6px` |
| Layout | Comment text on **top**, `"Replying to username"` on the **bottom** |
| Themes | Light, Dark, and Gradient (purple → pink → amber) |
| Author tag | Not shown on Reels reply stickers |

### Post Comment Row

| Property | Value |
| --- | --- |
| Layout | Avatar · bold username inline with comment text |
| Meta | timestamp · likes · `Reply`, heart icon right-aligned |

Generator: [Instagram comment generator](https://commentpng.com/instagram-comment-generator)

---

## YouTube

### Video Comment Card

| Property | Value |
| --- | --- |
| Corner radius | `8px` |
| Avatar | `36px` circle |
| Body | `13px` · Roboto · weight `400` |
| Username | Shown exactly as entered (no forced `@`) · `13px` · weight `500` |
| Thread connector | `20px`-radius curve from below the avatar into `"N replies ›"` |
| Action row | 👍 count · 👎 · reply icon |

### Shorts Comment Sticker

| Property | Value |
| --- | --- |
| Corner radius | `16px` |
| Header | `"Comment from @Username"` above the body |
| Body | `17px` · Roboto · weight `500` |
| Pinned tag | Not shown on Shorts stickers |

Generator: [YouTube comment generator](https://commentpng.com/youtube-comment-generator)

---

## Reddit

### Story Post Card

| Property | Value |
| --- | --- |
| Font | IBM Plex Sans stack |
| Header | `r/Subreddit` badge · `u/username` |
| Action bar | Pill buttons: upvotes · comments · share |
| Award | Gold award shown; OP tag hidden |

### Nested Reply

| Property | Value |
| --- | --- |
| Thread line | Vertical indentation bar on the left |
| Tags | OP tag and Gold award both supported |
| Dark mode surface | `#1A1A1B`, upvote accent `#FF4500` |

Generator: [Reddit comment generator](https://commentpng.com/reddit-comment-generator)

---

## Font stacks

```css
/* TikTok reply stickers */
font-family: "TikTok Sans", "Proxima Nova", "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, sans-serif;

/* YouTube & Instagram */
font-family: "Roboto", -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif;

/* Reddit */
font-family: "IBM Plex Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
```

---

## Machine-readable specs

All values above are also available in [`specs.json`](./specs.json) for use in design tokens, Figma plugins, or canvas renderers.

---

## Rendering tips

1. **Render at 4x, then scale down.** Comment overlays are usually placed on 1080×1920 or 4K timelines; a 1x screenshot will look soft.
2. **Keep a real alpha channel.** Export PNG with transparency instead of cropping a screenshot with background video frames.
3. **Wait for fonts before drawing on canvas.** Call `await document.fonts.ready` before `fillText`, otherwise the first render falls back to system fonts.
4. **Apply letter-spacing explicitly.** Use `ctx.letterSpacing` (Chrome 99+) for the tight tracking TikTok uses on reply-sticker body text.
5. **Use official-shape SVG icons via `Path2D`.** Hand-drawn hearts and checkmarks are the fastest way to make an overlay look fake.

---

## Disclaimer

TikTok, Instagram, YouTube, and Reddit are trademarks of their respective owners. This project is not affiliated with or endorsed by any of them. Measurements are provided for design reference, mockups, and creative video editing.

## License

[MIT](./LICENSE)
