# PhimThai Website

Website for PhimThai - Thai Phonetic Keyboard

## Live Site

Available at: `https://fsonntag.github.io/phimthai-site/`

## Pages

- **index.html** - Main page with macOS, iOS, and Android downloads and app information
- **privacy.html** - Privacy policy covering macOS, iOS, and Android
- **support.html** - Support, FAQ, and troubleshooting for all platforms

## Setup GitHub Pages

1. Go to repository Settings
2. Navigate to Pages (under Code and automation)
3. Under "Source", select "Deploy from a branch"
4. Under "Branch", select "main" and "/ (root)"
5. Click Save

Your site will be published at `https://fsonntag.github.io/phimthai-site/` within a few minutes.

## macOS Downloads

Use this repository's public GitHub Releases to host finished macOS packages.

Build, signing, notarization, and release publishing are documented in the [macOS README in thai-phon](https://github.com/fsonntag/thai-phon/blob/main/ThaiPhoneticIM/README.md#publishing-a-macos-beta).

Update the website after the release files are available.

1. Confirm the public release contains the installer, uninstaller, and `SHA256SUMS.txt`.
2. Update the installer and release notes links in `index.html`, and the uninstaller link in `support.html`. Use versioned asset URLs. GitHub's `/releases/latest/download/` route excludes prereleases.
3. Test the pages locally, deploy through GitHub Pages, then check the downloads from the published site.

Keep `.pkg` files as release attachments. Keep package binaries out of the Git repository.

## Local Testing

Run the local server from the repository root.

```bash
python3 -m http.server 3000
```

Open http://localhost:3000 and check the home, support, and privacy pages, including navigation and download links.

## Platform Links

Current platform links:
- macOS: GitHub Releases on `fsonntag/phimthai-site`
- iOS: https://apps.apple.com/us/app/phimthai-thai-keyboard/id6759832085
- Android: https://play.google.com/store/apps/details?id=com.bluepressure.phimthai
