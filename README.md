# Cohesive Brand

Cohesive Brand is my one place for how I look online. It holds my colors, my fonts, my pictures, and the rules for where each picture can go, so I don't have to guess sizes every time I update a profile or post.

## Why it's useful

- **No guessing sizes.** The rules list how big each picture should be for each site.
- **No stretched or blurry pictures.** Each spot has a clear check for size and shape.
- **One look everywhere.** Using the same pictures and colors makes me recognizable across X, LinkedIn, Substack, Slack and my website.

## Start here

Open `index.html` in a web browser (double-click it). It has three sections:

1. **Rules and guides:** links to the sizes, the decision steps, the checklist and this README.
2. **Check pictures:** upload one or more pictures and pick a spot, or All spots. Each picture gets ✔ for each spot it can be used on, with a word for any change (crop, shrink), or ✘ where it can't. Tick the one box to confirm permission, edges and brand. Then click "save" on any ✔ line to get a version fitted to that spot. Crop, blurred fill and stretch are the options; stretching changes the proportions, so use it only for pictures without faces.
3. **Colors and fonts:** score a picture's colors against my palette, and check the fonts I use.

Results use three marks:
- **✔ with no word:** use it in that spot as it is.
- **✔ with a word (crop, shrink):** use it after that change.
- **✘:** don't use it in that spot. Nothing is resized for a ✘.

Nothing is uploaded. The check runs in the browser.

The save step can stretch a picture, but the flowchart says not to stretch a small picture to make it bigger. For a picture that's too small, pick another picture. For a picture that's the wrong shape, crop or use blurred fill. Stretching is only for pictures where changed proportions don't matter, such as pictures without faces.

## The decision steps

Follow this path for each spot before using a picture there. The checker runs these same steps.

| Step | Question | If no | If yes |
|---|---|---|---|
| 1 | Did I take it, or do I have permission to use it? | STOP: don't use it | Go to step 2 |
| 2 | Does this site have a spot for this picture? | Skip this spot | Go to step 3 |
| 3 | Is it the right shape? Square for profile pictures, wide for banners | Crop it to the right shape, then go to step 4 | Go to step 4 |
| 4 | Is it big enough, even after cropping? | STOP: too small. Don't stretch it | Go to step 5 |
| 5 | Is it a JPG or PNG, and under 8 MB for LinkedIn? | Save it as a JPG or PNG, or make it smaller, then check again | Go to step 6 |
| 6 | Are faces, words and logos in the middle, away from the edges? | Move or crop it again, then check again | Go to step 7 |
| 7 | Does it fit my brand and show nothing private? | HOLD: fix it before posting | YES: use it in this spot |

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
