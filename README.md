# jotwood-site

Jotwood's support site and privacy policy, served by GitHub Pages at https://dsamin.github.io/jotwood-site/. The app's Settings links to `privacy.html`, and App Store Connect lists it as the Privacy Policy URL; `index.html` is the Support URL.

`Caveat.ttf` is bundled under the SIL Open Font License (`Caveat-OFL.txt`). `icon.png` is rendered from the app's icon layers.

## Cloudflare Pages mirror

The same files are also served at https://jotwood.pages.dev/ (Cloudflare Pages project `jotwood`, clean URLs such as `/privacy`). GitHub Pages stays the address the app and App Store Connect use. To redeploy after a change, copy `index.html`, `privacy.html`, `style.css`, `icon.png`, `Caveat.ttf` and `.nojekyll` into a clean folder and run, from any directory with Wrangler logged in:

```bash
npx wrangler@4 pages deploy <that-folder> --project-name jotwood --branch main
```

The project was created with `wrangler pages project create jotwood --production-branch main --force`; `--force` is only needed for creation.
