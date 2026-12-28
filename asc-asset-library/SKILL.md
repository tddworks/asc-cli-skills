---
name: asc-asset-library
description: |
  Upload App Store screenshots, app previews and creative assets (product page header,
  search results asset) through the app's asset library using the `asc` CLI, Apple's
  replacement for screenshot sets and preview sets.
  Use this skill when:
  (1) Finding the slot for a device or asset and its accepted sizes: "asc asset-placement-groups list"
  (2) Uploading an image or video into the library: "asc asset-images upload", "asc asset-videos upload"
  (3) Placing, listing, reordering or removing assets on a localization: "asc asset-placements create|list|reorder|delete"
  (4) Importing a screenshot export ZIP into the library: "asc screenshots import --to-library"
  (5) asc can't create a screenshot set for a device, e.g. iPhone Duo (IPHONE_DUO)
  (6) User says "product page header", "header video", "search results asset", "creative assets",
      "asset library", "placement group", "iPhone Duo screenshots", or "upload a header/search video"
---

# asc Asset Library

Each app has one asset library. Upload an image or video into it once, then a **placement** puts it into one slot on one localization: a **placement type** (`APP_SCREENSHOT`, `APP_PREVIEW`, `PRODUCT_PAGE_HEADER_ASSET`, `APP_STORE_SEARCH_RESULTS_ASSET`, …) plus a **placement group** (the device family, e.g. `IPHONE_DUO_PROFILE`, or `DEFAULT_PROFILE` for creative assets).

Full flags, JSON and REST routes: [asset-library docs](https://github.com/tddworks/asc-cli/blob/main/docs/features/asset-library/README.md).

## 1. Find the slot and its sizes, never guess them

```bash
asc asset-placement-groups list --placement-type APP_SCREENSHOT --feature APP_STORE_VERSIONS --output table
asc asset-placement-groups list --placement-type PRODUCT_PAGE_HEADER_ASSET --output table
asc asset-placement-groups list --placement-type APP_STORE_SEARCH_RESULTS_ASSET --output table
```

- Each row lists `imageSizes` and `videoSizes` (**Image Sizes** and **Video Sizes** in the table). A slot takes video only if `videoSizes` is present.
- `WxH-WxH` is a range: any size from the first to the second, at that aspect ratio.
- `maxCount` is the limit for that feature (`APP_STORE_VERSIONS`, `CUSTOM_PRODUCT_PAGES`, `PRODUCT_PAGE_OPTIMIZATIONS`).
- asc 0.19.2 and earlier have a single **Sizes** column that shows only the smallest size of a range and mixes images with videos (fixed by [asc-cli#48](https://github.com/tddworks/asc-cli/pull/48), in the first release after 0.19.2). On those versions, don't treat that column as the full list: use the size table under "Header and search results assets" below, and check `asc --version`.

## 2. Upload → place

```bash
asc asset-library get --app-id <APP_ID>                      # → library ID

asc asset-images upload --library-id <LIB> --file shot.png --wait
asc asset-videos upload --library-id <LIB> --file preview.mov --preview-frame-time-code 00:00:03:00 --wait

asc asset-placements create --localization-id <LOC> --image-id <IMG> \
  --placement-type APP_SCREENSHOT --placement-group <GROUP>
asc asset-placements create --localization-id <LOC> --video-id <VID> \
  --placement-type APP_PREVIEW --placement-group <GROUP>
```

- `--category` is fixed at upload: `APP_SCREENSHOTS_AND_PREVIEWS` (default) for `APP_SCREENSHOT`/`APP_PREVIEW`, and `CREATIVE_ASSETS` for header, search results, event and other creative slots.
- Use `--treatment-localization-id` (product page optimization) or `--custom-product-page-localization-id` instead of `--localization-id` for those pages.
- Placements can only be created while the version or treatment is editable.

## 3. Order, check, swap

```bash
asc asset-placements list --localization-id <LOC> --placement-group <GROUP>      # 1-based position
asc asset-placements reorder --localization-id <LOC> --placement-group <GROUP> --placement-ids pl-2,pl-1
asc asset-placements list --image-id <IMG>                                        # where is it used?
asc asset-placements delete --placement-id <PL>                                   # before deleting the asset
```

A placement can't be changed. To swap an asset, delete the placement, create a new one, then reorder.

## Header and search results assets

Both use one slot (`DEFAULT_PROFILE`, max 1) and take **an image or a video**, uploaded with `--category CREATIVE_ASSETS`:

```bash
asc asset-videos upload --library-id <LIB> --file header.mov --category CREATIVE_ASSETS --wait
asc asset-placements create --localization-id <LOC> --video-id <VID> \
  --placement-type PRODUCT_PAGE_HEADER_ASSET --placement-group DEFAULT_PROFILE
```

These are the sizes App Store Connect listed as of Dec 2026. Confirm them with step 1.

| | Image | Video |
|---|---|---|
| Header | 3840x1646 or 5244x2950, PNG | 3840x1646 |
| Search results | 1920x1280-3840x2560 (JPG/PNG) or 5244x2950 (PNG) | 1920x1280-3840x2560 |

Videos must be 5–30 s at 30 or 60 fps, as `.mov`, `.m4v` or `.mp4`, up to 500 MB. Neither slot takes a 5244x2950 video.

## iPhone Duo: upload through the library only

asc can't create a screenshot set for iPhone Duo. Use the group `IPHONE_DUO_PROFILE` (display class `IPHONE_DUO`). As of Dec 2026 it accepts the cover size 1398x2034 and 2007x2853, in either orientation, up to 10 per version. Check with step 1.

Once placed, these screenshots also show up in the older API as a screenshot set of type `APP_IPHONE_DUO`, which Apple sends but doesn't document. asc 0.19.3 and earlier can't read it: `screenshot-sets list`, `versions check-readiness` and `screenshots import` without `--to-library` stop with `Failed to decode response … APP_IPHONE_DUO`. The screenshots are fine. List them with `asc asset-placements list --localization-id <LOC>`, and for readiness see [asc-check-readiness](../asc-check-readiness/SKILL.md).

## Importing an export ZIP

```bash
asc screenshots import --version-id <VER> --from export.zip --to-library --dry-run
asc screenshots import --version-id <VER> --from export.zip --to-library --existing replace
```

The import matches each screenshot to a group by exact size. If a size fits several groups, it stops and lists the candidates; pick one with `--placement-group` (you can repeat the flag).

## Gotchas

- Delete an asset's placements before the asset, or you get `STATE_ERROR.ASSET_HAS_PLACEMENTS`.
- Unknown group IDs and display classes stay plain strings, so new devices appear in `asset-placement-groups list` without an asc update.
- `screenshot-sets`, `screenshots`, `app-preview-sets` and `app-previews` still work, but Apple has deprecated them. Prefer this skill for new work.
