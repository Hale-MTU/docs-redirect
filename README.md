# docs.hale.ngo redirects

The Hale documentation site moved from `docs.hale.ngo` to [hale.ngo/docs](https://hale.ngo/docs/). This repository is what `docs.hale.ngo` serves now: one small page per old address that sends it to the same page in its new place.

GitHub Pages has no server-side redirects, so each page redirects from the browser: a script that keeps the query and the fragment, a `<meta http-equiv="refresh">` for when scripts are off, and a `<link rel="canonical">` naming the new address, which is what tells a search engine the page moved. `404.html` sends any other path to the same path under `hale.ngo/docs`.

The pages cover every address the site had when it moved in November 2026, and the older ones from before OpenVitals moved under `/openvitals/` (`/features/scales/`, `/app/privacy/` and the rest), which released versions of the apps and their store listings still open. Each sends straight to the page's final address, never through a second redirect.

Nothing here is built. A page added to the documentation site after the move never had an address here and needs no entry.

## GitHub Pages

In Settings, Pages: deploy from the `main` branch, folder `/`, custom domain `docs.hale.ngo` (the `CNAME` file), "Enforce HTTPS" on once the certificate is issued. In DNS, `docs` stays a `CNAME` record on hale.ngo pointing to `hale-mtu.github.io`. `.nojekyll` keeps Pages from running Jekyll over the files.
