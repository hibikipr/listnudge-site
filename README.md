# ListNudge — Website

Marketing site for the ListNudge app, served by GitHub Pages at
[listnudge.townsville.cc](https://listnudge.townsville.cc) (custom domain on
the `townsville.cc` Cloudflare zone, HTTPS enforced).

- `index.html` — landing page (also the App Store **Support URL**)
- `privacy.html` — privacy policy (also the App Store **Privacy Policy URL**)
- `assets/` — app icon, five screenshots (`lists-home`, `list-detail`, `nearby`, `meals-plan`, `meals-recipes`), and the
  promo video with its poster frame
- The hero's two-phone sync demo is plain HTML/CSS/JS inside `index.html`; it doesn't use
  screenshots
- `CNAME` — pins the custom domain; don't delete unless you mean to detach it (see below)

Plain static HTML/CSS, no build step. Deploys automatically on push to `main`
via GitHub Pages.

## Updating

Edit `index.html` / `privacy.html` directly and push to `main` — Pages
rebuilds in under a minute. To refresh a screenshot, re-export it from the
app repo's `fastlane/screenshots/en-US/` into `assets/` here.

## If the HTTPS certificate ever gets stuck

GitHub Pages certificate provisioning can occasionally stall on the generic
`*.github.io` wildcard cert instead of issuing one for the custom domain. Fix:
remove the `CNAME` file (temporarily detaching the custom domain), let Pages
rebuild, then add it back — this re-triggers certificate issuance. Both steps
need to go through a PR since `main` requires one.

## Related repos

- [ListNudge](https://github.com/hibikipr/ListNudge) — the app itself (private)
