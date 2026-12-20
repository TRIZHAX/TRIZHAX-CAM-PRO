# TRIZHAX CAM PRO


**Capture. Create. Master the shot.**

A DSLR-style camera and photo app that runs in the browser. It opens a live camera preview, takes photos, records video, helps you compose with overlays, and edits photos. Everything stays on your device. Created by TRIZHAX.

The app is a single file (`index.html`) with no build step and no dependencies. It is designed for iPhone 16 Safari first, and it also has a desktop layout.

## Contents

- [Features](#features)
- [Run it](#run-it)
- [Deploy to GitHub Pages](#deploy-to-github-pages)
- [Browser support and limits](#browser-support-and-limits)
- [Privacy](#privacy)
- [Saving to the iPhone Photos library](#saving-to-the-iphone-photos-library)
- [Not built yet](#not-built-yet)
- [Roadmap](#roadmap)
- [Project structure](#project-structure)
- [Credits](#credits)

## Features

**Camera**
- Live preview with front and rear camera switching.
- Resolution choice (720p, 1080p, 4K) and aspect ratios 3:4, 9:16, 1:1, 4:3 and 16:9.
- Self-timer (3 s or 10 s) with an on-screen countdown.
- Photo capture to JPEG, cropped to the selected aspect ratio.
- Video recording with sound, a recording timer, and MP4 or WebM depending on what the browser supports.
- Camera controls appear only when the device reports them: zoom, exposure compensation, focus distance, ISO, shutter time, white balance and torch. Anything not reported is listed as unavailable. There are no fake sliders.
- Pinch-to-zoom on the preview, when the camera reports zoom.
- The camera stops when you leave the Camera tab or the page is hidden.

**Shooting modes**
- Nine modes: Portrait, Landscape, Sunset, Night, Street, Food, Selfie, Cinematic Video and Vlogging.
- A mode sets the aspect ratio, overlays and zoom where the browser allows it. It lists the settings you must set by hand.
- Each mode shows a short composition tip and a suggested edit preset.
- You can save your own camera settings for any mode and reset it to the default later.

**Composition overlays**
- Rule of thirds, golden ratio, golden spiral, golden triangle, diagonals, center cross, safe area, headroom, 2.39:1 and 2.35:1 cinematic frames, social media safe zones, and a level.
- Adjustable color and opacity, with a short how-to for each.
- Overlays are drawn above the preview only. They are never burned into saved photos, and the cinematic frames do not crop the saved image.

**AI exposure and composition check (optional, on device)**
- Reads a small copy of the preview once per second and reports clipped highlights, deep shadows and overall brightness.
- Finds faces with the browser's built-in face detector, when it has one, and gives headroom and placement hints. It labels these as browser results that can be wrong.
- Nothing is uploaded. It never takes a photo by itself.

**Gallery**
- Photos and videos are stored in the browser (IndexedDB).
- Favorites, albums, filtering by All, Favorites, Photos, Videos or album.
- Full-screen viewer with share, download and delete (tap twice to confirm).

**Photo editor**
- Exposure, contrast, saturation, temperature and vignette, applied per pixel.
- Eight presets: TRIZHAX Cinematic, Rich Contrast, Golden Hour, Moody Dark, Natural Portrait, Cool Night, Urban Street and Clean Professional.
- Save, rename, duplicate and delete your own presets.
- Hold to compare with the original. Saving writes a new JPEG and keeps the original untouched.

**Layouts**
- A mobile layout with a bottom tab bar, and a desktop layout with a side menu, a large preview and a controls panel.
- It picks the layout automatically from the screen width and pointer type. You can force Mobile or Desktop in the Info tab.
- On desktop, press Space to take a photo or to start and stop a recording.

## Run it

The camera only works in a secure context: `https://` or `http://localhost`. Opening the file by double-clicking it (`file://`) will not work in most browsers.

```bash
git clone https://github.com/<your-username>/trizhax-cam-pro.git
cd trizhax-cam-pro

# any static server works, for example:
python3 -m http.server 8080
# then open http://localhost:8080
```

To try it on your phone, serve it over HTTPS (see below) or use a tunnel tool. A plain `http://192.168.x.x` address will not get camera access.

## Deploy to GitHub Pages

1. Put the file in the repository root and name it `index.html`.
2. In the repository go to **Settings, Pages**.
3. Under **Build and deployment** choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute your app is live at `https://<your-username>.github.io/trizhax-cam-pro/`. GitHub Pages uses HTTPS, so the camera works.

Any other static host (Netlify, Vercel, Cloudflare Pages) works the same way.

## Browser support and limits

Browsers do not expose everything a native camera app can do.

| Area | What to expect |
| --- | --- |
| iOS Safari | Live camera, photo capture, video recording and the editor work. Zoom, exposure, focus, ISO, shutter and torch are often not exposed, and then the app says so. |
| Android Chrome | Usually exposes more controls (zoom, torch, exposure) and may include the built-in face detector. |
| Desktop browsers | Webcam capture and the desktop layout. Camera controls depend on the webcam. |
| Video format | MP4 where supported, otherwise WebM. The Info tab lists what your browser supports. |

Not possible in any browser: RAW capture, ProRes, Dolby Vision, Apple Photographic Styles, and direct control of the native Camera app's processing. The Info tab repeats this.

## Privacy

- No accounts, no analytics, no tracking, and no server. The app makes no network requests of its own.
- Photos and videos live in your browser's storage on your device. Clearing site data deletes them, so export anything you want to keep. The Info tab asks the browser for persistent storage and shows how much space is used.
- Presets, albums, saved mode settings and the layout choice are kept in `localStorage`.
- The microphone is requested only when you start recording video.
- Camera and motion access (for the level) are requested only when you use them.

## Saving to the iPhone Photos library

A web page cannot write straight into the Photos library. To save a file:

1. Open it in the gallery.
2. Tap **Share**.
3. Choose **Save Image** or **Save Video** in the iOS share sheet and confirm.

The app does not claim a file is in Photos until you have done this yourself. **Download** saves the file to the Files app.

## Not built yet

These were part of the original plan and are not in this version:

- Object detection. It needs a model file downloaded at run time, so it belongs in a bundled app.
- Crop, rotate, flip and straighten, undo and redo, and the adjustments Brilliance, Highlights, Shadows, Black Point, Vibrance, Tint, Sharpness, Definition and Noise Reduction.
- A preset intensity slider.
- Pause and resume while recording, and editing of videos.
- Sorting options in the gallery.
- Offline use and "install as an app" through a service worker.
- Cloud accounts and sync, and a database.
- Automated tests.

## Roadmap

1. Move the project to Next.js with TypeScript, with a service worker and web manifest for offline install.
2. Bundle an on-device model for object detection.
3. Finish the editor: crop, rotate, undo, and the missing adjustments.
4. Add optional accounts with PostgreSQL and Prisma to sync presets and photo metadata. Photos stay on the device unless the user opts in.
5. Add unit, integration and end-to-end tests, and test on a real iPhone 16.
6. Build a native iOS version in Swift with AVFoundation for direct hardware control, RAW capture and Photos library access.

## Project structure

```
.
├── index.html   # the whole app: markup, styles and scripts
└── README.md
```

Where data is stored:

| Data | Location |
| --- | --- |
| Photos and videos | IndexedDB database `trizhaxcam`, store `m` |
| Custom edit presets | `localStorage` key `tzp` |
| Albums | `localStorage` key `tza` |
| Saved mode settings | `localStorage` key `tzm` |
| Layout choice | `localStorage` key `tzl` |

## Credits

TRIZHAX CAM PRO was created by TRIZHAX.

License: not chosen yet. Add a `LICENSE` file before sharing the code publicly.
#   T R I Z H A X - C A M - P R O 
 
 
