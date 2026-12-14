# ahmed-elbehary.pages.dev: Portfolio Site

The source of my portfolio: AI video, web apps and automation for brands, agencies and clinics in the GCC and Egypt.

**Live site:** https://ahmed-elbehary.pages.dev

![Portfolio cover](cover.jpg)

## How it's built

- **One self-contained `index.html`** with plain HTML, CSS and vanilla JavaScript. No framework and no build step.
- **Hosted on Cloudflare Pages**, with cache headers in `_headers` for the video and image assets.
- **Fast on phones**: PageSpeed mobile score of 98 with zero layout shift (CLS 0) in the latest test. The fonts that cause layout shift load with `font-display: optional`, phones get a 720p showreel instead of 1080p, and card videos load only when they're played.
- **Streams the short films in 1080p** in chunks with the MediaSource API, and falls back to an SD file if needed.
- **Accessible motion**: reveal-on-scroll, a count-up for the stats and a moving text band, all switched off under `prefers-reduced-motion`. Every section still works with JavaScript turned off.
- **Filters** for AI Video / Web Apps / Automation, a quick-reel slider and a scroll progress bar.

## What's not in this repo

The `media/` and `stream/` folders (showreel, project videos, posters and images) are left out because of their size. The page references them by path, so open the live site to see everything in place.

## Related

- [Clinic Booking Demo](https://github.com/ahmed-elbehary/clinic-booking-demo): the `/medical` page on this site
- [Make Automation Blueprints](https://github.com/ahmed-elbehary/make-automation-blueprints): the workflows shown in the Automation section

All projects on the site are self-initiated concept work, and the automations run on sample data.

## Built by

**Ahmed Elbehary**: AI Video · Web Apps · Automation
LinkedIn: https://www.linkedin.com/in/ahmed-elbehary/
