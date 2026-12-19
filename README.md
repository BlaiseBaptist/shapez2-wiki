# shapez 2 Wiki (self-hosted)

A placeholder for an ad-free shapez 2 reference generated from the game's own
data, in the style of our [Mindustry wiki](https://github.com/BlaiseBaptist/mindustry-wiki).

**Status: template.** The site has the shared layout, search, the Wikis page,
a 404 and hosting, but no game pages yet. shapez 2 has no free demo or server on Steam, so its data needs a copy of the game. (Steam app 2162800.)
We'll pull it on war, our Linux box, the way the
[Space Engineers wiki](https://github.com/BlaiseBaptist/space-engineers-wiki) pulls its
dedicated server data, once there's a source.

- `gen/gen.mjs` writes the home page, `/wikis/` (from the shared `gen/wikis.mjs`),
  the 404 and `search.json` into `build/site`.
- `build.sh` generates into `build/next` and swaps it in. Only one build runs at a time.

## Develop

```sh
./build.sh           # generate build/site
npm test             # generated site and dev server
./serve.py 8000      # serve build/site on http://127.0.0.1:8000 (dev theme)
```

## Hosting

- `serve.py` serves `build/site` on 127.0.0.1:8753 (static files GET/HEAD only,
  no directory listings, no dotfiles, security headers). Any other port, a
  non-loopback host or `--dev` adds a purple dev theme; `--prod` turns it off.
- Live site: <https://shapez2.tail2b35ba.ts.net>. The wiki is its own userspace
  Tailscale node (`hosting/com.blaise.tailscaled-shapez2.plist`, state in
  `~/.local/state/ts-shapez2`) whose Funnel points straight at `serve.py` on 8753
  (`hosting/com.blaise.shapez2-wiki.serve.plist`). Log the node in with
  `~/factorio-wiki/hosting/join-tailnet.sh shapez2 8753`.
- `hosting/com.blaise.shapez2-wiki.build.plist` rebuilds the site nightly at 06:47.
- Deploy: `./deploy.sh` fast-forwards to `origin/main`, runs `build.sh`, restarts
  the `com.blaise.shapez2-wiki.serve` launchd job and checks that it answers.

shapez 2 is © tobspr Games; this site is not affiliated with them.

## Shared files

These files are byte-identical in every wiki repo: `gen/base.css`, the design system (header, nav, the Wikis link, search, tables, chips, cards, buttons, forms, footer, 404); `gen/wikis.mjs`, the list of wikis behind `/wikis/`; and the tests guarding them (`tests/base-css.test.mjs`, `tests/wikis.test.mjs`). base.css uses only CSS variables for color; `gen/style.css` defines this site's palette in `:root`. The canonical copies live in mindustry-wiki: edit them there and run its `scripts/sync-shared.sh`, which copies them into every sister checkout.
