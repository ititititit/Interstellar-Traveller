# Data notice

The star catalogue embedded in `index.html` (the `RAW` array) is derived from the
**HYG Database** (https://github.com/astronexus/HYG-Database) by David Nash, which
compiles data from the Hipparcos catalogue, the Yale Bright Star Catalogue (5th
revised edition) and the Gliese Catalogue of Nearby Stars.

The HYG Database is licensed under the
**Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**:
https://creativecommons.org/licenses/by-sa/4.0/

**Changes made:** only the Bright Star Catalogue entries (those with an HR number)
were kept. Temperatures were recomputed from colour index, radii and luminosities
were recomputed from absolute magnitude and temperature, and distances for stars
without a parallax were estimated from spectral type and apparent magnitude. The
result was compacted into a JavaScript array.

**What this means for you:** the embedded catalogue data remains under CC BY-SA 4.0,
so if you reuse or redistribute that data, attribute the sources above, indicate
changes, and share it under the same licence. The game's own code is MIT licensed
(see LICENSE) and is separate from the data.

Solar System orbital elements and physical constants are based on publicly
available NASA/JPL values.
