# Depth-Catalog

Remote OTA wallpaper catalog for **DepthX**.

## Adding a New Wallpaper
1. Create a folder: `wallpapers/<id>/v1/`
2. Add:
   - `thumb.jpg` (or `.webp`, ~360x800 for fast Home grid scrolling)
   - `bg.jpg` (or `.webp`, full-resolution background)
   - `fg.png` (or `.webp` with transparency, foreground subject cutout)
3. Add the entry to `wallpapers.json` and push to `main`.

## Updating an Existing Wallpaper Image
Never overwrite an existing image in `v1/`. Create `v2/` inside that wallpaper's folder and update `"v1/"` to `"v2/"` in `wallpapers.json` so jsDelivr and Coil immediately fetch the new version.
