# Play Store Asset Generator

Reproducible marketing asset generator for **Kids Math Pup Tutor**.

## Prerequisites
- Python 3.9+
- Pillow (`pip3 install pillow`)
- Google Chrome / Chromium

## Generate Assets

```bash
python3 scripts/play-store/generate_listing_assets.py \
  --config scripts/play-store/config.v1.29.0.json \
  --safezone-preview /tmp/play-store-safezone-qa.png
```

Outputs are written to `project-resources/google-play/generated/v1.29.0/` and `project-resources/gh-banner/`.
Note: `preview-grid.png` and `/tmp/play-store-safezone-qa.png` are for visual QA only and should not be uploaded to Google Play Console.
