# Cohesive Brand

Cohesive Brand is my one place for how I look online. It holds my colors, my fonts, my pictures, and the rules for where each picture can go, so I don't have to guess sizes every time I update a profile or post.

## Why it's useful

- **No guessing sizes.** The rules list how big each picture should be for each site.
- **No stretched or blurry pictures.** Each spot has a clear check for size and shape.
- **One look everywhere.** Using the same pictures and colors makes me recognizable across X, LinkedIn, Substack, Slack and my website.

## Start here

Open `index.html` in a web browser (double-click it). It has five sections. Use the Back and Next buttons at the bottom of each section to move through them in order:

1. **Level-by-level check:** pick a spot, drop in a picture, and click through the seven steps of the flowchart.
2. **Rules and guides:** links to the sizes, the flowchart, the checklist and this README.
3. **Check many pictures at once:** drop in as many pictures as you like. The page works out which spots each one fits from its size alone. Each picture gets a card with its size, type and quality score, the spots it works for grouped by use (Profile, Header, Post, Link, Hero), and a line of ✔ and ✘ marks for those uses. Reasons for the spots it misses are folded away. Tick one box to confirm permission, edges and brand. Below the results is a fit tool: pick a picture and a spot, then crop to fit, blur the background, or stretch it. It saves a JPG (or PNG) at the spot's minimum size, lowering quality only if the spot has a file-size limit.
4. **Colors and fonts:** score a picture's colors against my palette, and check the fonts I use.
5. **Check a size:** type a width and height to see which spots it fits. This checks size only.

Results are one of three answers:
- **YES:** use it in that spot.
- **YES after cropping:** crop it as the note says, then use it.
- **NO:** don't use it in that spot. The note says why.

Nothing is uploaded. The check runs in the browser.

The fit tool can stretch a picture, but the flowchart says not to stretch a small picture to make it bigger. For a picture that's too small, pick another picture. For a picture that's the wrong shape, crop or use blurred fill. Stretching is only for pictures where changed proportions don't matter, such as pictures without faces.

## The decision flowchart

Follow this path for each spot before using a picture there. The level-by-level check runs these same steps.

```mermaid
flowchart TD
    Start(["I have a picture"]) --> Q1{"Did I take it, or do I have permission to use it?"}
    Q1 -- No --> N1["STOP: don't use it"]
    Q1 -- Yes --> Q2{"Does this site have a spot for this picture?"}

    Q2 -- No --> N2["STOP: skip this spot"]
    Q2 -- Yes --> Q3{"Is it the right shape? Square for profile pictures, wide for banners"}

    Q3 -- No --> C1["Crop it to the right shape"]
    Q3 -- Yes --> Q4
    C1 --> Q4{"Is it big enough, even after cropping?"}

    Q4 -- No --> N3["STOP: too small. Don't stretch it"]
    Q4 -- Yes --> Q5{"Is it a JPG or PNG, and under 8 MB for LinkedIn?"}

    Q5 -- No --> F1["Save it as a JPG or PNG, or make it smaller"]
    F1 --> Q5
    Q5 -- Yes --> Q6{"Are faces, words and logos in the middle, away from the edges?"}

    Q6 -- No --> E1["Move it or crop it again"]
    E1 --> Q6
    Q6 -- Yes --> Q7{"Does it fit my brand and show nothing private?"}

    Q7 -- No --> H1["HOLD: fix it before posting"]
    Q7 -- Yes --> Yes(["YES: use it in this spot"])
```

## What's in the folder

- `index.html`: the picture checker
- `BRAND_GUIDE.md`: the picture sizes and plain rules
- `FLOWCHART.md`: the decision path as a diagram
- `CHECKLIST.md`: a short checklist to use before posting a new picture
- `tokens/brand-tokens.json`: colors, fonts and sizes (fill in name and role)
- `masters/`: main pictures (empty for now)
- `exports/`: ready-to-upload copies, one folder per site (empty for now)

Empty folders hold a `.gitkeep` file so git keeps them.

## Keeping it up to date

- If a site changes its picture sizes, update the `PLACES` list at the top of `index.html` and the table in `BRAND_GUIDE.md`. Those are the only two places the sizes live.
- When I make a new main picture, save it in `masters/`, then make the copies for each site in `exports/`.
