# Daraz-Image-Extractor-and-Downloader-Pro
Daraz Image Extractor and Downloader lets you instantly extract and download all product images from any Daraz.pk product page in original, uncompressed quality. Images are automatically saved into a neatly organized folder named after the product title, numbered in sequence for easy browsing and reuse. Fast, free, and privacy-friendly to use.

# Daraz Image Extractor and Downloader

A lightweight Chrome extension that extracts and downloads all product images from [Daraz.pk](https://www.daraz.pk) product pages — in original quality, organized automatically into a folder named after the product.

## Features

- **Auto-Detection** — Detects whether the current tab is a Daraz product page and warns you if it isn't.
- **One-Click Extraction** — Pulls all images from the product's image gallery/slider and shows a live preview in the popup.
- **High-Quality Downloads** — Automatically strips Daraz's CDN resize/compression suffixes (e.g. `_720x720q80.webp`) so you get the original, full-resolution image instead of a compressed thumbnail.
- **Organized Output** — Downloads all images into a single folder named after the product title.
- **Sequential Naming** — Images are saved as `1.jpg`, `2.jpg`, `3.jpg`, etc., preserving their order.
- **No Overwrites** — Re-downloading the same product automatically avoids overwriting existing files.
- **Minimal Permissions** — Only uses `activeTab` and `downloads`. No tracking, no analytics, no external data collection.

## Installation (Developer Mode)

1. Download or clone this repository.
2. Open Chrome and go to `chrome://extensions`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the project folder.
5. Pin the extension to your toolbar for quick access.

## Usage

1. Navigate to any Daraz.pk product page (`daraz.pk/products/...`).
2. Click the extension icon to open the popup.
3. Click **Extract Images** — a preview of all detected images will appear.
4. Click **Download Images** — all images will be saved into a folder named after the product title.

## Project Structure

```
├── manifest.json      # Extension configuration (Manifest V3)
├── background.js      # Handles image downloads and filename/folder logic
├── content.js          # Runs on Daraz product pages; extracts images & title
├── popup.html          # Popup UI
├── popup.css            # Popup styling
├── popup.js             # Popup logic and messaging
└── images/              # Extension icons
```

## Permissions

| Permission  | Why it's needed                                  |
|-------------|---------------------------------------------------|
| `activeTab` | To read the current Daraz product page            |
| `downloads` | To save extracted images to the user's computer   |

## Tech Stack

- Chrome Extension Manifest V3
- Vanilla JavaScript (no frameworks/dependencies)

## Disclaimer

This extension is an independent tool and is not affiliated with, endorsed by, or connected to Daraz.pk in any way. It is intended for personal use to download publicly visible product images.
