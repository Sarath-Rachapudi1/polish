# Polish website

The launch site for **Polish**, a free, open-source Mac app: tap Right ⌥ and the text you're typing comes back fixed and polished, in any app.

Made by Sarath.

## What's here

```
index.html                 the whole site (one page, no build step)
assets/                    app icon and real screenshots of the app
downloads/Polish-5.3.dmg   the Mac installer (Apple Silicon)
.nojekyll                  tells GitHub Pages to serve files as they are
```

## Publish it on GitHub Pages

1. Create a new repository on GitHub (for example `polish-website`) and push this folder:
   ```bash
   git remote add origin https://github.com/<you>/polish-website.git
   git push -u origin main
   ```
2. In the repository, open **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
3. After a minute the site is live at `https://<you>.github.io/polish-website/`.

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Releasing a new version

1. Build the new DMG with `./make_dmg.sh` in the app's repository.
2. Replace `downloads/Polish-<version>.dmg`, and update the file name, version, size and SHA-256 in the **Download** section of `index.html`:
   ```bash
   shasum -a 256 downloads/Polish-<version>.dmg
   ```
3. Commit and push.

Tip: once the app's source repository exists, attach each DMG to a **GitHub Release** there and point the Download button at the release file. That keeps large installers out of the website's git history.

## Still to fill in

- The GitHub link for the app's source code (the site says "GitHub link coming soon").
- The open-source licence.
- The intro video link points to the Claude artifact; share it publicly, or export it as MP4 and add it to `assets/`.

## Download checksum

```
SHA-256 (Polish-5.3.dmg) = 95555e04d0ce19b55ae51f26b322b3c2ec39a5277438f4b69b837a423079b48e
```
