# Odisha Energy Innovation Hackathon 2027 — landing page clone

Static clone of the landing page shown at
https://app.ideascore.online/register/odisha-energy-innovation-hackathon-2027

## Contents

- `index.html` — the landing page (hero, key dates, problems, judging, prizes,
  eligibility, summit, downloads, FAQ, contact and footer). "Team sign-in"
  links open `dashboard.html`.
- `dashboard.html` — a sign-in screen (email + password) followed by a dummy
  admin dashboard (sidebar, stat cards, team members with names/emails, bar
  chart, per-problem bars, recent applications table). Signing in accepts any
  input; the signed-in flag is stored in `localStorage`.
- `assets/` — images (webp) used by the landing page.
- `px/35905cad17efcc21/` — progress/animation gifs used by the landing page.

## Notes

- The landing page is fully static (inline CSS, no scripts).
- Links that point to the live service were kept absolute, so they keep working
  online: download links (`https://app.ideascore.online/api/public/downloads/...`)
  and non-sign-in links (`.../register/odisha-energy-innovation-hackathon-2027/out/2` … `out/6`).
- "Team sign-in" / portal sign-in links now open the local `dashboard.html`.
- Open `index.html` in a browser, or serve the folder, e.g.:

  ```bash
  cd /home/samvrit/Desktop/Hackathon/landing
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```
