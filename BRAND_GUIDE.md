# Brand Guide: Image Specs

Image dimensions for profile pictures, headers and banners, and post or link preview cards across X, LinkedIn, Substack, Slack and my own website.

## 1. Master image

Create one square master image and reuse it everywhere.

- **Size:** 1024 × 1024 px
- **Framing:** subject fills about 60% of the frame, with breathing room on all sides
- **Use for:** every profile picture or mark (X, LinkedIn, Substack, Slack, website)

## 2. Profile pictures, headers and banners

| Platform | Profile picture | Header / banner | Notes |
| --- | --- | --- | --- |
| X (Twitter) | 400 × 400 px (1:1) | 1500 × 500 px (3:1) | Avatar is a circle and overlaps the lower-left of the header. Keep text in the middle band. JPG, PNG, GIF. |
| LinkedIn (personal) | 400 × 400 px minimum; 800 × 800 px recommended (1:1) | 1584 × 396 px (4:1) | Avatar is a circle and covers the lower-left of the banner on desktop. JPG or PNG, up to 8 MB. |
| Substack | 256 × 256 px or larger (1:1); about 600 × 600 px+ for welcome/intro images | 1600 px wide or wider for header cover; 1344 × 256 px+ for wordmark; 1100 × 220 px PNG for email banner | Transparent PNG works best for logos, wordmarks and email headers. |
| Slack | 512 × 512 px to 1024 × 1024 px (1:1) | None (Slack has no profile banner) | Avatar appears in every channel and DM, so keep face or mark clear at small sizes. |
| Own website | 400 × 400 to 800 × 800 px (1:1) | 1600–2400 px wide (16:9, about 1920 × 1080) | Also: 512 × 512 px favicon / app icon (or 32 × 32 and 180 × 180). Design heroes so mobile does not clip faces or text. |

## 3. Feed posts, essays and link preview cards

| Platform | Post image | Link preview card | Notes |
| --- | --- | --- | --- |
| X | 1200 × 675 px (16:9) or 1200 × 1200 px (1:1) | 1200 × 628 px (1.91:1) | X Articles long-form: 1600 × 900 px (16:9). |
| LinkedIn | 1080 × 1080 px (1:1) or 1080 × 1350 px (portrait) | 1200 × 627 px (1.91:1) | Portrait variants are for feed images only. |
| Substack | Keep in-post images at 1:1, 3:2 or 16:9 | 1200 × 630 px or larger (social / post preview) | Prevents thumbnails from clipping. |
| Own website (Open Graph) | n/a | 1200 × 630 px (1.91:1) | Drives the preview card when a link is pasted into X, LinkedIn or Slack. |

## 4. Rules

1. **Never upscale.** If a file is smaller than the target, make a new one at full size.
2. **Keep the safe zone.** Keep faces, text and logos in the center. On X and LinkedIn, leave the bottom-left corner clear for the avatar.
3. **Crop before you resize.** Match the aspect ratio first, then scale down to the target size.
4. **One master, many crops.** Build every platform version from the same master so the brand stays consistent.
5. **Check the flowchart** in `FLOWCHART.md` before reusing a picture on a new platform.

## 5. Brand and privacy

- **Positioning:** Name and role, focus areas (sectors, stages, functions), and tone. Direct, practical, analytical, non-hype, respectful of founder and operator time.
- **Visual system:** Colors and fonts live in `tokens/brand-tokens.json`. Photos and avatars are clean, well-lit headshots or marks, with the subject centered and room for circular crops.
- **Privacy:** Never include non-public fund metrics, LP details, confidential founder numbers or unannounced deals in any public image or copy.

## 6. Repository layout

- `tokens/brand-tokens.json`: palette, typography and platform dimensions
- `masters/`: the 1024 × 1024 avatar master, wordmark SVG, and 1200 × 630 OG master
- `exports/<platform>/`: exact-size crops for each platform, generated from the masters

## 7. Source

Dimensions were transcribed from my own reference notes. Platform specs change, so re-check Substack and LinkedIn before a big update.
