# chip-image-crop

A tiny browser tool for cropping the print-area circle out of customer-supplied images for UV-printed poker chips. Built for the [LTandXTF](https://www.etsy.com/shop/LTandXTF) Etsy shop workflow.

🌐 **Live site:** https://tkltian.github.io/chip-image-crop/

## What it does

1. **Set the crop circle once.** Upload one reference image (e.g. the chip design template). Drag the circle to position it and drag the rim to resize. Click **Save Preset**.
2. **Batch crop customer images.** Upload many customer images at once. Each gets cropped to the same circle and exported as a transparent-background PNG.
3. **Download a ZIP** of all the cropped circles, named `<original>_circle.png`.

The preset is saved in your browser's `localStorage`, so the next time you open the page it remembers your circle.

## Why this exists

Today, the shop partner opens CorelDRAW for every customer image, manually masks a circle, exports as a transparent JPG, and repeats. This takes 1-2 minutes per image. With 5-10 custom orders a day that's 30+ minutes of mechanical clicking. This tool turns the whole batch into one drag-and-drop session.

## Privacy

100% client-side. Customer images are processed in your browser and never leave your device — there is no server. Safe to use for customer artwork that may be sensitive.

## How it works (technical)

- Crop circle is stored in **reference-image pixel coordinates**: `{x, y, r, refW, refH}`.
- Each batch image is letterbox-fit onto a `refW × refH` staging canvas (so input shape doesn't matter).
- The circle is clipped from the staging canvas onto a square output canvas of configurable size (default 1000 × 1000), with transparent corners.
- Output format is PNG. JSZip packages everything for one-click download.

## Local development

It's a single `index.html` file with inline JS. Just open it in a browser:

```sh
open index.html
```

Or serve it locally if you prefer:

```sh
python3 -m http.server 8000
# then http://localhost:8000
```

## License

Copyright © 2026 LT Innovations LLC. All rights reserved.
