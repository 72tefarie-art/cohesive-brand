# Cohesive Brand

Cohesive Brand is my one place for how I look online. It holds my colors, my fonts, my pictures, and the rules for where each picture can go, so I don't have to guess sizes every time I update a profile or post.

## Why it's useful

- **No guessing sizes.** The rules list how big each picture should be for each site.
- **No stretched or blurry pictures.** Each spot has a clear check for size and shape.
- **One look everywhere.** Using the same pictures and colors makes me recognizable across X, LinkedIn, Substack, Slack and my website.

## Start here

1. Open `index.html` in a web browser (double-click it).
2. Drop in a picture.
3. Tick the three questions.
4. Read the answer for each spot:
   - **YES**: use it there.
   - **YES after cropping**: crop it as the note says, then use it.
   - **NO**: don't use it there. The note says why.

Nothing is uploaded. The check runs on my computer.

## The decision flowchart

Follow this path for each spot before using a picture there. The checker runs the same steps.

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

- If a site changes its picture sizes, update the `PLACES` list at the top of `index.html` and the table in `BRAND_GUIDE.md`.
- When I make a new main picture, save it in `masters/`, then make the copies for each site in `exports/`.
