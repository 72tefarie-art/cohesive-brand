# Cohesive Brand: Can I use this picture?

Follow this path for each spot you want to put a picture in. `index.html` runs the same steps for you.

```mermaid
flowchart TD
    Start(["Picture"]) --> Q1{"1. Mine or<br/>permitted?"}
    Q1 -- No --> N1["STOP"]
    Q1 -- Yes --> Q2{"2. Site has<br/>this spot?"}
    Q2 -- No --> N2["Skip this spot"]
    Q2 -- Yes --> Q3{"3. Right<br/>shape?"}
    Q3 -- No --> C1["Crop to shape"]
    Q3 -- Yes --> Q4
    C1 --> Q4{"4. Big enough<br/>after cropping?"}
    Q4 -- No --> N3["Too small<br/>Don't stretch"]
    Q4 -- Yes --> Q5{"5. JPG or PNG?<br/>LinkedIn under 8 MB?"}
    Q5 -- No --> F1["Convert or shrink"]
    F1 --> Q5
    Q5 -- Yes --> Q6{"6. Edges clear?"}
    Q6 -- No --> E1["Move or recrop"]
    E1 --> Q6
    Q6 -- Yes --> Q7{"7. On brand and<br/>private-safe?"}
    Q7 -- No --> H1["HOLD: fix first"]
    Q7 -- Yes --> Done(["YES: use it"])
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
