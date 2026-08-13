This folder now contains real JES / Early Years ILS assets, pulled from your
own Facebook and Instagram pages and saved locally (social CDN links expire
after a few days, so hotlinking them directly would eventually break):

- campus-hero.jpg        Head office building banner (from Facebook) — used
                          as the full-bleed hero background on the home page
                          and as the background for every interior page's
                          top banner (About / Gallery / Admissions / Contact).
- summer-camp-day1.jpg   Summer Camp Day 1 recap graphic (from Instagram)
- summer-camp-day2.jpg   Summer Camp Day 2 recap graphic (from Instagram)
- summer-camp-day3.jpg   Summer Camp Day 3 recap graphic (from Instagram)
- admission-day.jpg      "Admission day looked a lot like playtime" — a real
                          first-visit photo (from Instagram)

These are used across the homepage (hero, gallery preview, feature icons,
promo banners, empower section), the About page, and the Gallery page.

A few sections still use generic Pexels stock photos (free, no attribution
required) where no real photo was available yet: circle time/storytelling,
alphabet play, and sensory/creative play. Swap those in the same way once
you have real photos of those activities — just replace the
https://images.pexels.com/... src with a local images/your-file.jpg path.

The logo is a self-contained inline SVG built into each page's HTML (not a
file in this folder) — see the earlier note in the site's <head> if you'd
rather swap in a real logo file later.

If any image here looks stretched or oddly cropped after you replace it,
check the surrounding CSS class (photo-card__frame, feature-card__photo,
.promo img, .hero, .page-banner) — several images use aspect-ratio:1/1
overrides to match the square Instagram graphics without cropping their text.
