# Abdullah Fayaz · A Private Presentation 🎂

An interactive, cinematic birthday website for Abdullah Fayaz.
Black and antique-gold theme, mobile-first.

**Designed & developed by Zaid Alam**

---

## What's inside

This is a single self-contained file: `index.html`.
The photos, styles, scripts and sounds are all embedded, so no build step or server is needed.

| Step | Screen |
|------|--------|
| Lock screen | Countdown to the birthday (unlocks at midnight, 20 December 2026, Pakistan time) |
| Intro | "A private presentation" |
| Chapter I | Identity Check (fingerprint scan) |
| Chapter II | The Memory Vault (photo memories) |
| Chapter III | Make a Wish (candle) |
| Chapter IV | Operation: Treat Recovery (excuse detector, bill test, mission) |
| Chapter V | The Treat Court (Abdullah picks his own treat, then ACCEPT THE VERDICT) |
| Finale | Break the seal, birthday reveal, personal letter with the P.S. |

---

## Run it locally

Double-click `index.html`. It opens in any modern browser.
Best on a phone, with the sound on.

## Put it online (free)

**Netlify**
1. Create a free account at netlify.com.
2. Open the "Drop" page (app.netlify.com/drop) and drag this whole folder (or just `index.html`) onto it.
3. You get a link. In Site settings, change the site name to something like `abdullah-birthday`.

**GitHub Pages**
1. Create a new public repository and upload `index.html`.
2. Settings > Pages > deploy from the main branch.
3. Your link will look like `https://yourusername.github.io/repo-name/`.

(Website dashboards change now and then, so if a menu looks different, follow the platform's own "deploy a static site" guide.)

## Share on WhatsApp status

- **Link:** Status > pencil icon > paste the link > post. The preview card shows the title and description.
- **Video:** screen-record the countdown, fingerprint scan, lie detector and court, post it, and put the link in the caption.

Before posting publicly, remember that after the unlock time anyone with the link can open the whole site, including the personal letter and the photos. Check with Abdullah first, or share only a screen recording.

---

## The lock and the preview

- The site is locked until `Date.UTC(2026,11,19,19,0,0)`, which is 00:00 PKT on 20 December 2026.
- Before that time visitors see only the countdown.
- The creator can use the secret code that was set in the original project to open it early (preview mode). The code is stored only as a hash inside the file, so it is not written here.
- This lock runs in the browser using the device's clock, so it is meant for the surprise, not for real security.

To change the unlock time, search `index.html` for `const UNLOCK=` and edit the numbers (year, month starting from 0, day, hour, minute, second, in UTC).

---

## Easy edits (search for these in `index.html`)

| What | Search for |
|------|-----------|
| Abdullah's excuses and the replies | `const EX=` |
| Court statements, "Matlab" lines and rejections | `const R=` |
| Treat options (Pizza, BBQ, Full Dinner) | `const V=` |
| Final court verdict text | `HEREBY ORDERED` |
| Letter and the P.S. | `P.S. Happy Birthday` |
| Developer credit | `Zaid Alam` |
| WhatsApp invitation message | `court ka faisla qubool hai` |

Keep the quote marks and commas as they are when you edit.

---

## Notes

- Sound starts after the first tap (browsers block autoplay). Use the speaker button to mute.
- The spoken "Order! Order!" and verdict lines use the phone's built-in voice, so they sound different on different devices.
- Fonts load from Google Fonts. Without internet the site still works with fallback fonts.

Made with ♥ for Abdullah, by Zaid Alam.
