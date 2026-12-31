# Pocket sky map

A small AR star map for the browser. Point your phone at the sky to see which stars, planets and constellations are there, or drag to look around.

**Open it:** https://jcartledge.github.io/pocket-sky-map/

## Using it

- **Point at sky** follows your phone using its motion sensors and compass. If the map looks shifted, drag it sideways until a bright star lines up.
- **Find** guides you to a planet, star or constellation with an arrow.
- **Red light** turns the screen red to protect your night vision.
- **Settings** changes your location, moves the time up to 12 hours either way, and can show the camera behind the map.

Your location is used only in your browser, where it is saved for next time. It is never sent anywhere.

## Developing

Everything is in `index.html`: no build step, and no dependencies apart from a Google Fonts stylesheet. To run it locally:

    python3 -m http.server

Then open http://localhost:8000. Phones need HTTPS for location, motion and the camera, so test those on the hosted page.

Every push to `main` deploys the site with `.github/workflows/deploy.yml`. In the repo's Pages settings, the source must be set to **GitHub Actions**.

## How it works

- Stars to magnitude 5.5, moved from J2000 to the current equinox.
- Sun, Moon and planet positions from Paul Schlyter's low-precision orbital elements. They were within about 0.13° of the astronomy-engine library on three test dates.
- Magnetic north is corrected to true north with a coarse grid sampled from the World Magnetic Model for the start of 2027.

## Credits

Star and constellation data come from [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn. See `THIRD-PARTY-LICENSES.txt`.
