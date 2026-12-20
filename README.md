# Surf cam add-on for Roundabout

Live beach webcam (HLS video or a still image) plus an optional swell strip (wave height, swell, direction, sea temperature from Open-Meteo Marine, CC BY 4.0, free non-commercial) for [Roundabout](https://github.com/TymonDomanko/venue-scroller) screens.

## Load it

Screen maker → **Add-ons** → paste → **Add** → **Save**:

```
https://tymondomanko.github.io/venue-scroller-surfcam/addons/surfcam.js
```

(Needs this repo to be public with GitHub Pages on, branch root.) Keep `js/hls.light.min.js` next to it: the add-on loads it from `../js/` only when a screen plays HLS video (Safari plays HLS natively).

## Use it

Add the **Surf cam** widget or page template, then pick a **Camera** from the dropdown (North Bondi SLSC "Surf Watch South" / "North", or a custom `.m3u8` address). If the video can't play for about 10 seconds (slow or blocked connection), the widget shows the camera's snapshot instead (refreshed every 20 s, address derived automatically for IPCamLive, or set "Backup snapshot address") and returns to video when it recovers. Stream addresses on IPCamLive can change if the camera restarts; use the custom option to paste a new one. Still-image mode takes any image address and refreshes it.

The North Bondi SLSC cams are the club's; Tymon has their permission to show them.

## Files

- `addons/surfcam.js` the add-on
- `js/hls.light.min.js`, `js/hls.LICENSE.txt` hls.js 1.7.5 (Apache-2.0)

Developed alongside Roundabout; the same file is in PR 21 of the main repo.
