# Privacy policy

The public policy is [docs/privacy.md](docs/privacy.md): developer Wesley DV, effective
16 December 2026, contact in its section 7. GitHub Pages publishes it from the `docs` folder.
Edit it there; this file only keeps the publishing notes.

**URL: https://dvwesley.github.io/beegardens/privacy/**

## Turning on GitHub Pages (once)

1. Push `main` to GitHub (`git push origin main`).
2. Make the repository public (Settings > General > Danger Zone > Change visibility). Pages on a
   private repository needs a paid plan; this repository holds no secrets: the keystore
   passwords are only in environment variables, and the keystore stays in `C:\Keys`.
3. Settings > Pages > Build and deployment: Source "Deploy from a branch", Branch `main`,
   folder `/docs`, Save.
4. Wait 1-2 minutes (the Actions tab shows "pages build and deployment"), then open the URL above.
   `docs/_config.yml` sets the theme; `docs/privacy.md` has `permalink: /privacy/`.
5. Enter the URL in Play Console (Policy > App content > Privacy policy) and in the store listing.

Each later push to `docs/` republishes it. Change the effective date when the text changes.

## Publishing notes

- _Host it at a public URL and enter that URL in Google Play Console (App content > Privacy
  policy) and App Store Connect._
- _Play's Data safety form, and Apple's privacy labels, must match the Google Mobile Ads SDK's
  data use: device or other IDs, approximate location (from IP), app interactions and diagnostics,
  shared with Google for advertising. Purchase history is handled by the store._
- _On iOS, the App Tracking Transparency prompt needs `NSUserTrackingUsageDescription`, which goes
  in the Google Mobile Ads settings (User Tracking Usage Description)._
