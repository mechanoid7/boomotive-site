# Boomotive: Slide & Defend — Official Website & Legal Pages

Landing page, Privacy Policy, Terms of Service and AdMob `app-ads.txt` for the Android game **Boomotive: Slide & Defend** (`com.nvos.boomotive`). Plain static HTML, no build step, English only.

> **Status:** skeleton. The game is not released, and the legal texts are drafts that must be checked before release (see [Open TODOs](#open-todos)).

- **Website:** https://nvos.com.ua/boomotive-site/
- **Privacy Policy:** https://nvos.com.ua/boomotive-site/privacy-policy.html
- **Terms of Service:** https://nvos.com.ua/boomotive-site/terms.html
- **Google Play:** not published yet

The addresses work after the first deployment. The user site `mechanoid7.github.io` has the custom domain `nvos.com.ua`, so GitHub Pages serves this repository in the `/boomotive-site/` subfolder of that domain.

---

## Google Play Console & AdMob Configuration

- **Website URL** *(Store presence ➔ Store settings ➔ Store listing contact details ➔ Website)*:
  ```text
  https://nvos.com.ua/boomotive-site/
  ```
- **Privacy Policy URL** *(Policy and programs ➔ App content ➔ Privacy policy)*:
  ```text
  https://nvos.com.ua/boomotive-site/privacy-policy.html
  ```
- **AdMob app-ads.txt:** crawlers read it only at the domain root, so the file that counts is the one of the root site, https://nvos.com.ua/app-ads.txt. It already has the same publisher line.

`robots.txt` and `app-ads.txt` in this repository have no effect while the site is in a subfolder: the ones of the root site apply. They start to count after a switch to a custom domain. Submit `sitemap.xml` in Google Search Console by its full address.

The Data safety form in Play Console must say the same as the Privacy Policy.

---

## Deployment

GitHub Pages publishes the root of the `main` branch of `mechanoid7/boomotive-site` *(Settings ➔ Pages ➔ Deploy from a branch ➔ `main` / `(root)`)*. To publish updates:

```bash
git add .
git commit -m "update site content"
git push origin main
```

When a page changes, update its `lastmod` in `sitemap.xml`.

## Switching to a Custom Domain

For example, to `boomotive.nvos.com.ua`:

1. Add a DNS record: `CNAME` `boomotive` ➔ `mechanoid7.github.io`.
2. Set the domain in Settings ➔ Pages ➔ Custom domain. GitHub adds the `CNAME` file; do not add it before the DNS record exists.
3. Replace `https://nvos.com.ua/boomotive-site/` with the new address in the HTML pages, `robots.txt`, `sitemap.xml` and this file. Links between pages and assets are relative and need no changes.
4. Enable **Enforce HTTPS**, then update the URLs in Play Console and in the game.

---

## Open TODOs

### Website

| ID | What | Where |
|---|---|---|
| S1 | Replace "Coming soon on Google Play" with the store link | `index.html` |
| S2 | Replace the four placeholders with real screenshots (portrait 9:16, `assets/screenshots/`) | `index.html` |

### Legal (blocks release)

Every item is highlighted on the page. The whole text also needs a check by a person with legal knowledge. After that, remove the draft notice from both pages.

| ID | What | Where |
|---|---|---|
| L1 | Effective date | both pages |
| L2 | Postal address and registration details of the operator | both pages |
| L3 | Target age group: minimum age, the "Children" section, AdMob settings for children | both pages |
| L4 | Final ad partners (AdMob only, or mediation too) and ad formats | privacy |
| L5 | How purchases are verified and what is stored | privacy |
| L6 | Name and place of the privacy option in the game settings (changing ad consent) | privacy |
| L7 | Retention period of support emails | privacy |
| L8 | Odds of each crate type, here and in the game before the purchase ([Google Play Payments policy](https://support.google.com/googleplay/android-developer/answer/9858738)) | terms |
| L9 | Countries that restrict paid random items | terms |
| L10 | Governing law and competent courts | terms |
| L11 | Final product list, contents and restore rules | terms |

Update the legal pages when the game starts to collect, show or sell something new: analytics, crash reports, cloud save, accounts, other ad networks, new permissions, products or crate rules.

---

## Images

Copied from the game repository: `icon-512.png`, `icon-192.png` and `logo.png` unchanged; `key-art.webp` is `assets/branding/loading.png` resized to 1080×1920; the favicons and `apple-touch-icon.png` are resized from `icon-512.png`.
