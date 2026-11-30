# Sulūk (سلوك) — Daily Practice

A small home-screen app for a daily spiritual practice: the five prayers and
tahajjud, adhkar counters, a reading tracker for a short book queue, and a
nightly muhasabah — grounded in Ghazali, Imam al-Haddad's wirds, Imam Mawlud's
*Purification of the Heart*, and the Ba'Alawi approach of Habib Umar bin Hafiz.

No login, no server, no accounts. All your entries are stored only in your
phone's browser (`localStorage`). Nothing is sent anywhere.

## Tabs

- **Today** — a 12-item daily checklist (prayers, adhkar, Qur'an, reading,
  muraqabah, muhasabah) with a progress ring and a streak counter. A day
  counts toward the streak once 6 of 12 items are checked.
- **Dhikr** — tap counters for istighfar, salawat and the tahlil (target 100
  each, reset daily), plus a quick reference for the morning/evening adhkar
  and the muraqabah phrase.
- **Read** — a starter queue (Lings' *Muhammad*, Ghazali's *Bidayat
  al-Hidaya*, *Purification of the Heart*, *The Alchemy of Happiness*,
  Kreeft's *Socratic Logic*), a daily page-log with a one-line note, and an
  estimated finish date based on your own pace. Add your own books any time.
- **Heart** — a weekly rotating "heart disease" focus (from *Purification of
  the Heart*), a daily ikhlas reminder, the four conditions of tawbah, and a
  nightly muhasabah journal.

## Tech

Plain HTML/CSS/JS, no build step, no dependencies. Installable as a Progressive
Web App (manifest + service worker) so it opens full-screen from the home
screen and works offline.

## Running locally

Serve the folder with any static server, e.g.:

```bash
npx serve .
```

## Deploying

This is published at `isaatwork.github.io/sulook` via GitHub Pages from the
`main` branch.
