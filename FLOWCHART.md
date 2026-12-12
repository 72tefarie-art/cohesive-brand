# Cohesive Brand: Can I use this picture?

Follow this path for each spot you want to put a picture in. `index.html` runs the same steps for you.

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

## The steps in plain words

1. **Do I have the right to use it?** If I took it or have permission, keep going.
2. **Does the site have that spot?** Slack, for example, has no banner.
3. **Is the shape right?** Profile pictures are squares. Banners and link previews are wide.
4. **Is it big enough?** Check the size after cropping. If it's still too small, stop.
5. **Is the file type okay?** Use JPG or PNG. LinkedIn files must be under 8 MB.
6. **Is everything visible?** Sites trim the edges, so keep the important parts in the middle.
7. **Is it on brand and private?** If it shows anything private, hold it and fix it.

If every step says yes, the answer is **YES**.
