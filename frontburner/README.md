# Front Burner: website

Three static pages and one stylesheet. No build step, no outside requests, system fonts only.

```
index.html            Marketing page
privacy.html          Privacy policy, a required App Store Connect field
support.html          Support, a required App Store Connect field
frontburner.css       Shared stylesheet
img/                  Screenshots and device pictures
og.jpg                1200 x 630 share picture
favicon.png           32 px
apple-touch-icon.png  180 px
```

Internal links are extensionless (`href="privacy"`, `href="./"`), as in `stopspotter/`.

## Before release

The app is not on the App Store yet, so `index.html` says "Coming soon to the App Store" in two places. Above each is a comment with the link that replaces it: `https://apps.apple.com/app/id6854840503`.

## Where things come from

- **The design** was approved as the "in focus" mock-up in the FrontBurner repo, `docs/site-mockups/c-in-focus/`.
- **The pictures** are made from that repo's screenshots: `Tools/store-frames` for the devices, and crops kept with the mock-up. They show made-up tasks. Replace them under the same names.
- **The facts** in privacy and support come from that repo's `docs/FOUNDATION.md`. Check there before changing them.
