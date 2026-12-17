# Alexandra & Benjamin – Premium 3D Wedding Invitation

Next.js (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Three.js / React Three Fiber / drei · Framer Motion · Lucide Icons

## Quick start

```bash
npm install
npm run dev        # http://localhost:3000
```

## Production

```bash
npm run build
npm run start      # http://localhost:3000
npm run typecheck  # optional TypeScript check
```

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. Go to https://vercel.com/new and import the repository.
3. Framework preset: **Next.js** (auto-detected). No environment variables are needed.
4. Click **Deploy**. Afterwards, set `siteUrl` in `src/data/wedding.ts` to your real domain.

Or with the CLI: `npm i -g vercel && vercel --prod`

## Edit all wedding details in ONE place

Open **`src/data/wedding.ts`** and change names, dates, venues, maps links, biographies,
love story, schedule, dress code, gift details, contact info, RSVP deadline and meal options.
Gallery photos are listed in **`src/data/gallery.ts`**.

The countdown target is `wedding.date.iso` (currently `2027-12-25T10:00:00+05:30`, Sri Lanka time).

## Replace the placeholder images and music

- Images live in `public/images/` (illustrated SVG placeholders). Replace with your own photos
  (`.jpg`, `.webp`, `.png`) and update the paths in `src/data/wedding.ts` / `src/data/gallery.ts`.
  Use the real width/height of each gallery photo in `gallery.ts`.
- Music: replace `public/audio/romantic.wav` with your own song (e.g. `song.mp3`) and update `wedding.music.src`.
  Music only starts after the guest clicks **Open Invitation**, and a music button stays visible.

## Connect a real RSVP backend

RSVP uses a service layer in `src/services/rsvp.ts`. Right now it saves responses to the
browser's localStorage (mock). Replace the body of `submitRSVP` with a `fetch("/api/rsvp", …)`
call, or send to Google Sheets / Supabase / Firebase / email.

## Project structure

```
src/
  app/            layout.tsx · page.tsx · globals.css
  components/
    layout/       Navbar · Footer · LoadingScreen · MusicControl · BackToTop · CustomCursor
    sections/     EnvelopeIntro · Hero · LoveStory · Countdown · Couple · Event ·
                  Gallery · DressCode · Gift · RSVP · Location · ThankYou
    three/        WeddingScene · LazyScene · FloatingPetals · FlowerParticles ·
                  AnimatedRings · Butterflies · Roses · FloatingHearts
    ui/           Button · SectionTitle · EventCard · GalleryLightbox · Reveal · Ornament · FallingPetals
  data/           wedding.ts · gallery.ts
  hooks/          useCountdown.ts · useScrollAnimation.ts
  lib/            utils.ts
  services/       rsvp.ts
  types/          wedding.ts
public/           images · audio · models · fonts
```

## Performance and accessibility notes

- 3D canvases are lazy-loaded, paused when off-screen, and use instancing (petals, hearts).
- Fewer objects and a lower pixel ratio on mobile; 3D is skipped with `prefers-reduced-motion` or no WebGL.
- Fonts are self-hosted via `@fontsource` (no external requests).
- Semantic HTML, labelled form fields, keyboard-friendly lightbox (Esc / arrow keys), reduced-motion CSS, custom cursor on desktop only.
