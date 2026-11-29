# GIF Forge

A video-to-GIF maker that runs entirely in your browser. Nothing gets uploaded, and the GIF encoder is written from scratch with no libraries.

## What it does
- **Input:** any video your browser can decode. That's MP4 (H.264), MOV, WebM, MKV (Chrome/Edge/Firefox), OGV, and HEVC (Safari/iPhone). You can choose a file, drag it in, or paste it.
- **Trim:** set start and end by number, or scrub and press **Set start / Set end** (`[` / `]`). Arrow keys step one frame and Space plays the range.
- **Crop:** drag the box or its handles, or drag outside it to draw a new box. Aspect presets are Free, 1:1, 4:3, 3:4, 16:9 and 9:16, and you can type exact X/Y/W/H.
- **Size:** width presets or any width up to 2000 px. Height follows the aspect ratio.
- **Timing:** frame rate 1–50 fps, speed 0.25–4×, forward / reverse / boomerang, and loop forever / once / N times.
- **Color & compression:** 2–256 colors, Floyd–Steinberg / Bayer / no dithering with adjustable strength, and frame-diff optimization with a lossy slider.
- **Fit to size:** pick Discord (8 MB), 10 MB, 20 MB or a custom size. It encodes, measures the result, and lowers lossy level, colors, width, then frame rate until the GIF fits. Passes that are clearly over the limit stop early to save time.
- Every result is kept side by side so you can compare settings. Use Download, or Share on phones.

## How the encoder works (all in `index.html`)
1. **Change detection:** each pixel is compared with the value it had the last time it was drawn. Unchanged pixels become transparent, and the frame is cropped to the area that changed. Identical frames are merged into one longer frame.
2. **Palette:** for each frame, a 5-bit-per-channel histogram is built from the changed pixels. Median cut splits it, and two k-means passes refine the result.
3. **Mapping:** pixels are matched to the nearest palette color, with a cache and optional dithering.
4. **LZW + GIF89a writer:** variable code size, 4096-entry table and NETSCAPE2.0 looping.

Encoding runs in a Web Worker. If the page blocks workers, it falls back to the main thread.

## Run locally
Double-click `index.html`. It works from `file://` and offline.

## Put it on GitHub Pages (for your phone)
1. Create a new repo, e.g. `gif-forge`, and upload every file in this folder to the repo root.
2. Go to repo **Settings → Pages → Build and deployment**, set Source to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then Save.
3. After about a minute it's live at `https://<your-username>.github.io/gif-forge/`.
4. On your phone, open that URL and use **Add to Home Screen**. It then opens like an app and works offline, because `sw.js` caches it.

Or from the terminal:
```bash
cd gifforge
git init && git add . && git commit -m "GIF Forge"
gh repo create gif-forge --public --source=. --push
gh api -X POST repos/{owner}/gif-forge/pages -f "source[branch]=main" -f "source[path]=/"
```

## Notes
- Speed is mostly limited by how fast the browser can seek the video. Phone recordings, which have a keyframe about every second, are quick. Videos with a long keyframe interval are slower.
- AVI, WMV and FLV can't be decoded by browsers. Re-export those as MP4 first.
