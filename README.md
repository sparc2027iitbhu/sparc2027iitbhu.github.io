# FutureSec 2027 — IIT (BHU) Varanasi

Website for **FutureSec 2027 – Future-Ready Cybersecurity: AI, Quantum Security and Next-Generation Networks**, a six-day hybrid workshop organized by the Department of Computer Science and Engineering, IIT (BHU) Varanasi, 28 Jan – 3 Feb 2027 (6 days). Registration deadline: 25 January 2027.

Mode: Hybrid – Online / Offline (in person) at Dept. of CSE, IIT (BHU) Varanasi.

Offline participants must arrange their own accommodation.

Workshop Coordinator & Organizer: Prof. Awaneesh Kumar Yadav, IIT (BHU) Varanasi
Co-organizer: Prof. Aikta Arya, IIT Dharwad

Live site: [SITE URL]
Contact: sparc2027iitbhu@gmail.com

## Structure
Plain static site (no build step), served by GitHub Pages from the repository root.

- `index.html` — the main page (all sections)
- `schedule.html` — Program Schedule page ("coming soon" notice; hidden day-by-day tables, see the comment in the file)
- `style.css` — theme; all colors are CSS variables in `:root`
- `assets/images/iitbhu/` — banner photo (`banner.webp`, `banner-sm.webp`; source `image_workshop_1.png`)
  and the top logo strip (`spar-strip.webp`/`.png`, phone split `iitbhu-logo-strip.webp` + `sparc-logo.webp`; source `spar.png`)
- `assets/images/patrons/` — `p1.jpg` … `p3.jpg` (patron messages)
- `assets/images/resource-persons/` — `p1` … `p12` (mixed .jpg/.jpeg/.png)
- `assets/images/students/` — `p1.jpg`, `p2.jpeg` (student coordinators)
- `assets/images/payment/` — `upi-qr.png` (UPI QR in the Payment Details card)
- `docs/` — PDFs linked from the page (payment guidelines, schedule)

## Photos
Each people folder has a `README.txt` that says which person each `pN.jpg` is.
To add a real photo, overwrite the dummy file with the same name. Any size works:
the page crops it to a square (`object-fit: cover`).

## Editing
- Placeholders are written as `[LIKE THIS]`; search for `[` and `TODO` in `index.html`.
- Patron messages are wrapped in `<!-- DRAFT MESSAGE: needs approval from the person -->`.

## Run locally
```
python -m http.server 8000
```
then open http://localhost:8000.
