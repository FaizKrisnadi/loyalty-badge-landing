# Loyalty Badge

A single-page badge issued to one recipient: the artwork, the date, the verification ID, and the criteria behind it. The page is plain HTML with no build step and no dependencies, and the email template that delivers it uses the same artwork.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The badge page. Styles, markup, and the `DATA` object that fills in the recipient, date, and verification ID |
| `email-loyalty-badge.html` | The email that announces the badge. Images and links use `https://badge.faizkrisnadi.com` |
| `assets/loyalty-badge.png`, `assets/loyalty-badge.webp` | Badge artwork. Browsers that accept WebP get the smaller file |
| `assets/partner-icon.png`, `assets/partner-icon.webp` | Recipient avatar. If it fails to load, the page shows the recipient's initials |

## What the page does

The page reads one `DATA` object at the top of the inline script and writes it into the markup, so the recipient name, issue date, verification ID, and description are edited in one place.

- **Verify** opens a dialog restating who the badge was issued to, when, and under which ID.
- **Copy** puts the verification ID on the clipboard, with a manual-copy fallback when the clipboard is unavailable.
- **Celebrate** plays a short confetti animation. Readers who prefer reduced motion get a dialog instead.

The page carries `noindex,nofollow`: it is meant to be shared by link, not found through search.

## Editing the badge

Change the values in `DATA` inside `index.html`, then update the matching text in `email-loyalty-badge.html`. Leave `recipientUrl` empty unless the recipient has a page worth linking to; when it is set, the recipient's name becomes a link. To change the artwork, replace both the PNG and the WebP so the `picture` element keeps working.

## Local preview

```sh
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## Checks

The workflow in `.github/workflows/verify.yml` runs on every push and pull request. It checks that:

- every local asset referenced by `index.html` exists and is not empty;
- each embedded script parses under `node --check`;
- every image source and link in `email-loyalty-badge.html` uses the canonical domain and points at a file in the repository.

## Deployment

The page and its assets are served as a static site at `https://badge.faizkrisnadi.com`. Any static host works: there are no redirects, environment variables, or server rules to configure.
