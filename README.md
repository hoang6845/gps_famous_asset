# GPS Famous Assets

Remote image library for the GPS Camera Famous Places feature.

- `famous/`: all 1,441 original WebP image files, quality 75, 94,240,152 bytes total.
- `manifest.json`: filenames, byte sizes and SHA-256 hashes.
- `data_famous.json`: reference copy of the app's place metadata.
- `famous_assets_config.json`: JSON value for Firebase Remote Config.
- `reference_audit.json`: current missing/unused references and places without photos.
- `reference_fixes.json`: exact corrections made to the original catalog.

## Android configuration

Create a Firebase Remote Config parameter named `famous_assets_config` (JSON):

```json
{
  "base_url": "https://raw.githubusercontent.com/hoang6845/gps_famous_asset/main/famous/",
  "version": "1",
  "overrides": {}
}
```

The app contains this small JSON as a default, so images work without publishing
the parameter first. Splash already fetches and activates Firebase Remote Config.
The app keeps the lightweight place catalog locally; image bytes are downloaded
with Glide and cached on disk. No `famous/` image files are bundled in Android.

To update an image in place, replace its file here and increase `version` in
Remote Config to invalidate Glide caches. For a versioned release, set `base_url`
to the corresponding commit or tag instead of `main`.

An optional `overrides` object maps a catalog image key to a full HTTPS image URL:

```json
{
  "base_url": "https://raw.githubusercontent.com/hoang6845/gps_famous_asset/main/famous/",
  "version": "2",
  "overrides": {
    "surf_sport_1": "https://raw.githubusercontent.com/hoang6845/gps_famous_asset/main/famous/surt_sports_1.webp"
  }
}
```

Malformed configuration falls back to the bundled default. Blank keys and failed
downloads use the app's small placeholder. Fresh installs need internet to view
remote images; previously downloaded images can be served from Glide cache.

## Catalog reference corrections

The original catalog had 326 unmatched image keys. The catalog now has zero
non-empty references to missing files:

- Corrected 83 known filename mismatches (`surf_sport_*` to `surt_sports_*`).
- Removed 205 unavailable photos from place galleries.
- Replaced 20 missing covers with an existing gallery image of the same place.
- Kept 18 places with no available photos, using a blank cover key so Android
  renders its placeholder and skips remote requests for those covers.
- Used the existing cover as the gallery photo for 17 places with no other photos.

All 271 places, IDs, descriptions, categories and coordinates are preserved.
All 1,441 image files are preserved. `reference_fixes.json` records each change.
The base URL and Remote Config value do not need to change for this correction.

## Verification

All 1,441 copied files were checked against their SHA-256 hashes before removing
the Android asset directory. Android builds and device tests were not run.
