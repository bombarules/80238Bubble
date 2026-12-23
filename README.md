# 80238Bubble (Park Facilities app)

One web page (`index.html`) that also builds into an Android app.

## What is inside
- **Map**: street, 3D buildings and satellite (Mapbox, from the ParkUniverse setup, needs internet) plus the Park Facilities district map drawn in vectors, which works offline. The Mapbox code is stored in `vendor/`, so the page does not depend on a download.
- **79 places**: the 72 parks plus the 7 pools from ParkUniverse. Pools get their own filter chip and layer toggle, and every tab a park has.
- **Parks**: search, type and amenity filters, saved parks, near me.
- **Each park**: details, neighbor happiness rating, report a problem with a photo, snow page.
- **Staff view** (PIN): assets, work log, money, people counts, snow photos and boundaries, snow route, pin editing, added points (pools, mailbox clusters), admin edits, exports, backup.
- **Insights**: spending, budget used, happiness, visitors, cost per visit, per household, per-park table, printable report.

## Linked with Park Universe (build 11)
- **Report a problem** also goes to the Park Universe review list (Reports from residents), even when no one is signed in. The photo and name stay with the crew. Reports wait on the phone and send when it is back online.
- **One list of places**: a place removed in either app is hidden in both. Restoring it (Menu, Deleted places) brings it back in both.
- **Snow**: during a Park Universe storm the Snow tab shows the storm and how many items are checked off at that park. "Mark cleared now" shows on the Park Universe storm screen.
- **Check-ins**: staff see the last Park Universe check-in for a park and can check in or out from here.
- **Open in Park Universe** on each park (staff), and Park Universe has "Open in 80238Bubble" on its park card.
- Money, happiness and visitors show in Park Universe's Monthly Impact, in Bomba (the `bubble` tool) and in the BombaVault 80238Bubble note.

## Put it on GitHub Pages
Unzip, then upload everything to the root of your repo (including the hidden `.github` folder). Settings, Pages, deploy from `main` and `/ (root)`.

## Android app
The workflow in `.github/workflows/build-apk.yml` builds the APK on every push to `index.html` or `pins.json`. Download it from the repo's Releases page (tag `latest-apk`).

## Staff PIN
Until a PIN is set, every device sees the staff tools. Open Menu, set a PIN, and residents will see only the public view. The PIN is a convenience lock on the screen, not real security.

## Sharing data between phones (Team sync)
The app uses the same Team sync accounts as ParkUniverse. Open **Menu, Team sync** and sign in with your ParkUniverse email and password. Everything entered (pins, assets, work log, money, people counts, ratings, reports, snow notes, photos, the route) is saved in the `mca_kv` table of the ParkUniverse Supabase project and shows up on every signed-in phone.
- Admins and editors can add and change data. Viewers can look only. New accounts wait for an admin to approve them in ParkUniverse.
- Residents using the public view are not signed in, so what they enter stays on their own phone.
- Work done with no signal waits on the phone and uploads when it is back online.

## Sample data
Menu, Sample data, Load sample data fills Insights with made-up numbers. Remove it with the button beside it.

## Deleting places
Staff can delete a place from its Info tab or from Menu, Admin. Deleted places disappear from the map, lists, route and Insights. Menu, Deleted places brings them back.

## App icon and name
The Android app is called 80238Bubble. Its icon is built from `android-res/` (made from `icon-512.png`). Every build is signed with the key in `signing/`, so a new APK installs over the old one.
