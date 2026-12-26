[README.md](https://github.com/user-attachments/files/36872554/README.md)
# The Botanist · Fresco Suite, Prague

A minimalist one-page website for a Prague apartment. A video fills the background and plays forward and backward as you scroll, with short captions fading in over it. Below the video are photos, a history section with a map, the apartment details and a full amenities list.

**Live site:** https://testwebsite-rho-opal.vercel.app

> Demo project. The video, photos and text come from a real property listing and belong to their respective owners.

## Features

- **Scroll-controlled video.** The background video moves with your scroll position (down plays it, up rewinds it), with smoothing so it doesn't jump.
- **Fading captions.** Four short captions appear one after another while you scroll through the video: the suite, the bedroom, the details and the space.
- **Progress line.** A thin line on the right edge shows how far through the video you are.
- **Photo gallery.** Two living room photos, stacked on small screens.
- **History and location.** A timeline (13th-century Gothic foundations, Renaissance renovation, today's restoration) next to a map picture. When you scroll to it, the map slowly zooms in on the pin and a ring pulses. Clicking it opens the address in Google Maps.
- **Apartment details.** The apartment, what guests will love, and arrival and check-in information.
- **Amenities.** Nine grouped lists covering the bathroom, bedroom, kitchen, heating and cooling, internet, security and more.
- **Light and dark mode.** The lower part of the page follows the visitor's system setting.
- **Reduced motion.** The map animation is switched off for visitors who ask for less motion.
- **Responsive.** Works on desktop and phone, including notched screens.

## Tech

Plain HTML, CSS and JavaScript in a single file, with no build step and no dependencies.

- The scroll effect uses the video's `currentTime`, updated in a `requestAnimationFrame` loop.
- The video and the two photos are embedded in `index.html` as base64 data, so the file is self-contained (about 2 MB).
- The map animation is triggered by an `IntersectionObserver`.

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in a browser.

## Deploy

The site is hosted on Vercel from this repository.

1. Import the repository in Vercel.
2. Set the Framework Preset to **Other** and leave the build command and output directory empty.
3. Deploy. Every commit to `main` redeploys the site.

GitHub Pages also works: Settings → Pages → Deploy from a branch → `main` / root.

## Customize

Everything is in `index.html`.

| To change | Look for |
| --- | --- |
| Captions over the video | the `<div class="ch">` blocks near the top of `<body>` |
| Apartment details and amenities | the `<div class="cols">` blocks near the end |
| Timeline text | the `<ul>` inside `<div class="map">` |
| Map link and address | the `<a class="mapfig">` link and the caption below it |
| Colors | the CSS variables at the top of the `<style>` block |

To use a different video, convert it to an MP4 with a keyframe on every frame (this makes scrolling smooth), encode it to base64, and replace the long string in `var b64="..."`.

## Credits

- Video and photos: The Botanist by Adrez.
- Map: © Google.
