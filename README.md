# Pinterest Image Downloader

A simple tool to download Pinterest images at the highest resolution in PNG format.

## Features

- Paste any Pinterest image URL to preview and download
- Automatically fetches the highest resolution (originals)
- Rotate images before downloading
- Custom filename support
- Converts to PNG format via server-side proxy

## Usage

Open `index.html` in any browser, paste a Pinterest image URL (e.g. `https://i.pinimg.com/474x/...`), and click **Load** then **Download**.

## How it works

- Uses [wsrv.nl](https://wsrv.nl) (images.weserv.nl) as a CORS proxy to fetch images
- Rewrites Pinterest CDN URLs to the `/originals/` variant
- Downloaded files are PNG format with rotation baked in
