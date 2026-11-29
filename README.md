# Rikaz Training website (ركاز للتدريب)

Arabic, right-to-left marketing website for Rikaz Training. Live preview: https://rikaz-training.pages.dev

## Tech stack

- Static HTML pages, no framework and no build step.
- CSS: the base template stylesheet (`assets/css/cognivo.shared…css`) plus all Rikaz styles in `assets/css/rikaz.css`.
- JavaScript: jQuery and the Webflow runtime from the original template, GSAP (ScrollTrigger, SplitText, Observer) for the entrance and scroll animations, Lenis for smooth scrolling, Lottie for the animated illustrations, and small inline scripts (search and filters, dropdowns, discount timer, schedule picker, WhatsApp links).
- No backend: registration and enquiry buttons open WhatsApp with a prepared message.

## Pages

| Page | File |
|---|---|
| Home | `index.html` |
| Courses (search, filters, upcoming timeline) | `courses.html` |
| Course pages (9) | `course-ccna.html`, `course-security.html`, `course-pmp.html`, `course-powerbi.html`, `course-lss.html`, `course-shrm.html`, `course-cipd.html`, `course-cia.html`, `course-cbap.html` |
| Training tracks | `tracks.html` |
| Track pages (11) | `track-network.html`, `track-security.html`, `track-pm.html`, `track-hr.html`, `track-accounting.html`, `track-audit.html`, `track-data.html`, `track-supply.html`, `track-quality.html`, `track-ba.html`, `track-trainer.html` |
| Training schedule | `schedule.html` |
| Business | `business.html` |
| About | `about.html` |
| Contact | `contact.html` |
| FAQ | `faq.html` |
| Join as trainer / marketer | `join-trainer.html`, `join-partner.html` |
| Policies | `privacy-policy.html`, `terms-of-conditions.html`, `refund-policy.html` |

## Animations

Elements animate on scroll through `data` attributes read by the template script:
`data="section-title"` (headline words rise in), `data="single-item"` (one block fades up; `-left`, `-right`, `-instant` variants), `data="items"` (cards enter one by one).

## Assets

- `assets/images`: photos, course covers (`rikaz-course-*-art.webp`), track photos (`rikaz-track-*-photo.webp`), payment logos, favicons.
- `assets/media`: Lottie animation files.
- `assets/fonts`: The Year of The Camel (titles) and Graphik Arabic (body text).
- `assets/data/rikaz-courses.json`: the client's course list with prices and accreditors.

## Run locally

Serve the folder with any static server, for example:

```
python -m http.server 8000
```

then open http://localhost:8000.

## Deploy

Upload the folder as-is to any static host (it is currently on Cloudflare Pages). When changing `rikaz.css`, bump the `?v=` number in the pages' stylesheet link so browsers load the new version.
