# knittlings.com

The website for Knittlings, the iPhone and iPad app. It is three static pages, with no build step, no framework and no tracking.

| Page | File | What it is for |
|---|---|---|
| https://knittlings.com/ | `index.html` | The front page, in the app's sticker style |
| https://knittlings.com/privacy.html | `privacy.html` | **Privacy Policy URL in App Store Connect** (required) |
| https://knittlings.com/support.html | `support.html` | **Support URL in App Store Connect** (required) |

Contact address on the pages: hello@higx.net.

## How it is hosted

- **Pages:** GitHub Pages, served from this repo (`Malu05/knittlings-site`), branch `main`, folder `/`.
  Repo settings → Pages shows its state. HTTPS is enforced, and GitHub renews the certificate by itself.
  If the certificate ever gets stuck (it did at the start: nothing for an hour), remove the custom domain in Pages settings,
  save, then add `knittlings.com` again. That made GitHub issue it at once.
- **Domain:** bought at one.com. The one.com plan has domain, e-mail and their website builder, but **no file hosting and no SFTP**,
  so one.com only holds the DNS records.
- **`CNAME`** (contains `knittlings.com`) tells GitHub which domain this is. Don't delete it.
- **`.nojekyll`** makes GitHub serve the files exactly as they are.

### DNS at one.com

Control panel → Domæne → DNS-indstillinger → tab **DNS records**:

| Type | Host (Værtsnavn) | Points to |
|---|---|---|
| A | *(empty = the domain itself)* | 185.199.108.153 |
| A | *(empty)* | 185.199.109.153 |
| A | *(empty)* | 185.199.110.153 |
| A | *(empty)* | 185.199.111.153 |
| CNAME | www | malu05.github.io |

Under "Standard DNS-indstillinger" the two standard **A** toggles (`knittlings.com`, `www.knittlings.com`) are **off**, and **MX is on**.

Traps in one.com's panel:
- "Posttype" opens on **Web-forward**, and the **Viderestil** tab is web forwarding too. Both ask for a paid upgrade, and neither is needed. Pick A or CNAME.
- If one.com's standard A records are switched on again, they win and the domain goes back to one.com's parking page.

Check from a terminal: `dig +short knittlings.com` should list the four 185.199.x.153 addresses, and
`dig +short www.knittlings.com` should list `malu05.github.io.`.

## How to change the site

1. Edit the files in this folder (`~/Documents/GitHub/knittlings-site`).
2. Look at it locally: `python3 -m http.server 8765` in this folder, then open http://127.0.0.1:8765/.
   Check at phone width too, about 400 px wide.
3. `git commit` and `git push`. GitHub publishes it within a minute or two.
   If the push asks for a username, push with the GitHub CLI's login (`gh auth login` once):
   `git -c credential.helper= -c credential.helper='!gh auth git-credential' push`

This repo is **public**, because GitHub Pages needs a public repo on a free account. Never commit anything private.
Commits here use the GitHub no-reply address (set in this repo's own git config), so no personal email is published.

### What the files are

- `index.html`: the whole front page, with its CSS, drawings (inline SVG) and a small script in the one file. The CSS comment at
  the top lists the style rules: one ink, one 3 px line, flat app colours, a hard ink shadow straight down, and yellow only for the picked thing.
- `page.css`: shared by `privacy.html` and `support.html`.
- `img/`: knitted buddies (`b*.webp`), the yarn-colour cat (`yarn*.webp`), photos (`print*.webp`, `p*.webp`), the
  wordmark (`word.png`), the icon (`icon.webp`) and the cork (`cork.svg`).
- `fonts/`: Caprasimo (the wordmark's face) and Nunito. Both are served from this site, so nothing is loaded from Google.
  The privacy page promises that. Both fonts are under the SIL Open Font License, and the licence texts sit next to them.

## Keep the privacy page true

`privacy.html` says the app collects nothing. That claim matches the app's privacy manifest (`App/PrivacyInfo.xcprivacy`) and
its App Store privacy label. **If the app ever changes what it touches, update all three together, and update the date
at the top of the page.** That covers:
- network use, iCloud sync, analytics, crash reporting, ads
- the device camera (today the camera is in-app only), the microphone, or reading photos (today it only adds them)
- a new purchase or a subscription, or accounts

The support page describes the shop (lock or "+" on the shelf → grown-ups' question → shop, "Restore purchase" at the
bottom), Family Sharing, iOS 17 or later, and 14 languages. Update it if any of these change in the app.

## On release day

- [ ] Replace the two "Coming soon to the App Store" buttons in `index.html` with Apple's official "Download on the App Store"
      badge, linked to the app's App Store page. Use the badge from Apple's marketing tools, unedited.
- [ ] Check that "For iPhone and iPad. Free to play." and "© 2026 Higx" still hold.
- [ ] Paste the Privacy Policy and Support URLs above into App Store Connect, if they aren't there yet.
- [ ] Open all three pages on a phone and check that the links work.
