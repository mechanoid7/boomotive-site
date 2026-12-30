# Boomotive: Slide & Defend — Official Website & Legal Pages

Landing page, Privacy Policy, Terms of Service and AdMob `app-ads.txt` for the Android game **Boomotive: Slide & Defend** (`com.nvos.boomotive`). Plain static HTML, no build step, English only.

> **Status:** published. The legal texts are in force since 2026-12-30; a check by a person with legal knowledge is still recommended. The game is not released yet (see [Open TODOs](#open-todos)).

- **Website:** https://boomotive.nvos.com.ua/
- **Privacy Policy:** https://boomotive.nvos.com.ua/privacy-policy.html
- **Terms of Service:** https://boomotive.nvos.com.ua/terms.html
- **Google Play:** not published yet

The DNS record is `CNAME` `boomotive` ➔ `mechanoid7.github.io`, and the `CNAME` file in this repository gives GitHub Pages the domain.

---

## Google Play Console & AdMob Configuration

- **Website URL** *(Store presence ➔ Store settings ➔ Store listing contact details ➔ Website)*:
  ```text
  https://boomotive.nvos.com.ua/
  ```
- **Privacy Policy URL** *(Policy and programs ➔ App content ➔ Privacy policy)*:
  ```text
  https://boomotive.nvos.com.ua/privacy-policy.html
  ```
- **AdMob app-ads.txt:** https://boomotive.nvos.com.ua/app-ads.txt (AdMob finds it through the website in the store listing)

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

When a legal page changes, update its "Effective date and last update" too, and the copy in the game repository (`docs/LEGAL.md`).

---

## Open TODOs

### Website

| ID | What | Where |
|---|---|---|
| S1 | Replace "Coming soon on Google Play" with the store link | `index.html` |
| S2 | Replace the four placeholders with real screenshots (portrait 9:16, `assets/screenshots/`) | `index.html` |

### Legal

No open items. Decided on 2026-12-30, the operator details by analogy with the Fuel Counter site:

| What | Text on the pages |
|---|---|
| Operator | FOP Nikita Vostrykov (NVOS), a sole proprietor registered in Ukraine, and the email |
| Statistics retention | up to 14 months after the last use (Google Analytics: user data 14 months, events 2 months) |
| Crash report retention | 90 days (fixed by Firebase Crashlytics) |
| Support emails | as long as needed to handle the request |
| Paid random items | not offered in countries that prohibit them, such as Belgium, or do not allow them for minors, such as Brazil: leave these out in Play Console |
| Governing law | Ukraine; consumers keep the mandatory laws and courts of their country |

The crate contents and the product list were checked against version 0.16.3 of the Game on 2026-12-27. Check them again when a product or a crate rule changes ([Google Play Payments policy](https://support.google.com/googleplay/android-developer/answer/9858738)).

Update the legal pages when the game starts to collect, show or sell something new: other analytics events, other data in the crash reports, cloud save, accounts, other ad networks, new permissions, products or crate rules.

---

## Images

Copied from the game repository: `icon-512.png`, `icon-192.png` and `logo.png` unchanged; `key-art.webp` is `assets/branding/loading.png` resized to 1080×1920; the favicons and `apple-touch-icon.png` are resized from `icon-512.png`.
