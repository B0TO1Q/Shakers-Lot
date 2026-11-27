# Shaker's Lot Map

A live, touch-first map of the Shaker's Family Ford / Lincoln lot at 831 Straits Turnpike, Watertown, CT.

The whole app is a single page: `index.html`.

## What it does
- Plan of the lot traced from aerial photos: every zone, the building interior (shop, showroom, service drive), signs and landmarks
- Tap a zone to work in it full screen; drag cars between spots or into the Holding tray
- Each car shows its real Ford / Lincoln paint color with a status stripe (Available, Sold, Service, Hold, Demo)
- Key tracking with a hand-off log and spreadsheet export
- Mileage and a 0–500 mi "miles till E" meter, with a low-fuel flag
- Buyers Guide photos and printing for used units
- vAuto check: import the daily vAuto inventory export (CSV or Excel) and see what's flagged — cars not found on the lot, cars missing from vAuto, too few photos, no price, aging, sold but still listed, no Buyers Guide photo. The import stays on the device; no API
- The Ark: storm lockdown. Lines up the most valuable cars to move inside (shop, detail, showroom, service drive), remembers where each came from, and walks you through putting them back after
- A 3D view (with seasonal colors) and layouts for phone, tablet and desktop

## Linked to Scan to Drive
On GitHub Pages this map shares Scan to Drive's Firebase (it reads `../Scan-To-Drive/config.js`), so:
- **Cars light up when shoppers scan them.** Yellow ring = someone is looking at that car right now (lit for 20 minutes after their last tap). Blue ring = a test drive is requested. A "Live from Scan to Drive" list sits under the search box; tap a row to jump to the car. New test drive requests pop up with a beep.
- **Scan to Drive shows where each car is parked** on the Floor Console and the test drive ticket, with a "Show on lot map" link (`?stock=` opens the map on that car).
- **Parked cars are saved in Firebase** under `lots/ford/spots`, shared live between every phone that opens the map. Staff only, using the same rules and sign-in as the console.
- **Demo mode:** when Scan to Drive's demo mode is on, its sample cars (D101–D104) get parked here automatically and removed when it's turned off. Offline demo: open the map with `?demo=1` in the same browser as the console's offline demo.

**Adding another lot later:** copy this page, draw that lot, and give it its own `LOT_ID` (near the top of the script). Its cars save under `lots/<LOT_ID>/spots`. Set `lotId` in Scan to Drive's `config.js` (one per store) to match.

Opened inside Claude, the page can't reach Firebase (Claude pages can't call outside servers), so it keeps its own separate list and doesn't light up. Use the GitHub Pages address.

## Running it
Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).

Live sync between devices, sticker scanning, sign-in names and file saving use features of the Claude artifact viewer. Opened on its own, the page still works but saves to the device it's on.
