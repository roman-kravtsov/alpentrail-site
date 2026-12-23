# Alpentrail website

Support, privacy policy, legal notice and map data pages for the game Alpentrail, in English and German. GitHub Pages builds them from this repository.

- **Your details:** fill in `contact` in `_config.yml`. Empty values appear on the pages as yellow gaps.
- **Texts:** English pages are at the top level, German ones in `de/`. Change both together, and update the date at the top of the privacy policy.
- **Look:** `assets/site.css`. The header is a picture of the game's map; the font is Overpass (SIL Open Font License, `assets/fonts/OFL.txt`).
- **Map data:** `data/osm/` holds the game's OpenStreetMap extracts, one file per region, under the Open Database License. `_data/regions.json` is the table on the page. Update both when the game uses new places.
