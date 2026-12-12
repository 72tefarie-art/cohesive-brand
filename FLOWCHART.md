# Flowchart: Can I reuse this picture?

Run a candidate picture through this flowchart for each slot and platform you want to use it on. The specs come from `BRAND_GUIDE.md`.

```mermaid
flowchart TD
    Start(["Candidate picture"]) --> Rights{"Do you own it or hold a license for it?"}
    Rights -- No --> R1["REJECT: use your own image or a licensed one"]
    Rights -- Yes --> Slot{"Does the target site have this slot?"}

    Slot -- "No slot, e.g. Slack banner" --> X2["Do not use a picture for that slot"]
    Slot -- "Profile picture" --> Sq{"Is it 1:1 square?"}
    Slot -- "Header or banner" --> Hd{"Does it match the header ratio? X 3:1, LinkedIn 4:1, website 16:9"}
    Slot -- "Link preview card" --> Pv{"Is it 1.91:1?"}

    Sq -- No --> C1["Crop to a square, keeping the subject centered"]
    Sq -- Yes --> Size
    C1 --> Size

    Hd -- No --> C2["Crop to the target ratio, keeping text in the middle band"]
    Hd -- Yes --> Size
    C2 --> Size

    Pv -- No --> C3["Crop to 1200 x 630 px"]
    Pv -- Yes --> Size
    C3 --> Size

    Size{"Is it at or above the platform minimum in px?"}
    Size -- No --> S1["STOP for this slot: do not upscale. Use it only where it still fits, or make a new image"]
    Size -- Yes --> Fmt{"Is the format allowed? JPG, PNG or GIF; LinkedIn under 8 MB"}

    Fmt -- No --> F1["Convert to JPG or PNG"]
    F1 --> Fmt
    Fmt -- Yes --> Safe{"Are the face, text and logos inside the safe zone?"}

    Safe -- No --> SF1["Re-crop or move content toward the center"]
    SF1 --> Safe
    Safe -- Yes --> Brand{"Fits the brand guide, with no confidential deal, LP or internal company info?"}

    Brand -- No --> B1["HOLD: revise the image or the caption before publishing"]
    Brand -- Yes --> OK(["USE: approved for this slot and platform"])
```

## Minimum sizes to check at the Size step

| Slot | Platform | Minimum |
| --- | --- | --- |
| Profile | X | 400 × 400 px |
| Profile | LinkedIn | 400 × 400 px (800 × 800 recommended) |
| Profile | Substack | 256 × 256 px (about 600 × 600 for intro images) |
| Profile | Slack | 512 × 512 px |
| Profile | Own website | 400 × 400 px |
| Header | X | 1500 × 500 px |
| Header | LinkedIn | 1584 × 396 px |
| Header | Substack | 1600 px wide |
| Header | Own website | 1600 px wide |
| Link card | X | 1200 × 628 px |
| Link card | LinkedIn | 1200 × 627 px |
| Link card | Substack / website OG | 1200 × 630 px |

## Quick examples

- **A 1000 × 1000 headshot for Slack and X profiles:** square, meets 512 and 400, so **USE** for both.
- **A 1200 × 800 photo for an X header:** ratio is wrong for 3:1, so crop to 3:1. The crop is 1200 × 400, which is below 1500 × 500, so **STOP**. Use a larger source.
- **A 1920 × 1080 hero for the website OG card:** crop to 1.91:1 (1920 × 1005 px, no upscaling), which meets 1200 × 630, so **USE**.
