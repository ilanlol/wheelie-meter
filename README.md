# Wheelie Meter

Free phone-only wheelie/stoppie tracker. Original code and branding, inspired by the idea of a handlebar gauge app. PWA, no build step, no accounts, data stays on the phone.

## What it does
- Live pitch angle from the phone's motion sensor, needle + big number
- Auto-detects wheelies and stoppies (needs GPS speed over ~3 mph), logs peak angle, time, distance
- 0-30 mph launch timing from a standstill (GPS, so about +/-1s accuracy)
- Today's miles (resets at 1 AM), lifetime miles, live speed
- XP, levels, 10 trophies, 4 dial styles unlocked by level
- Ride log, JSON export, offline after first load

## Not done yet
- Circles, 0-60, accounts, leaderboards, route maps, sharing cards, Bluetooth gauge sync (that part only matters with their hardware)
- Background tracking. iOS suspends web pages when the screen locks, so the screen stays on while riding (wake lock is requested).

## Run it
Needs HTTPS for sensors. Push this folder to GitHub, then Render Static Site (publish dir `.`), or GitHub Pages.
Open the URL in Safari on the iPhone, Share > Add to Home Screen.

## Use it
1. Mount the phone, tap Calibrate. It captures on its own once the phone sits still for ~1.2s, so don't touch the phone after tapping.
   Step 1: bike level, hands off. Step 2: tilt the bike back (25 degrees minimum, more is better) and hold. The hint shows the live tilt.
2. Re-zero re-captures level in one tap and keeps the tilt axis. Use it whenever the zero looks off or the phone shifts in the mount.
3. Tap Start. Ride.

## Known weak spots
- Angle comes from the gravity vector, so hard acceleration and braking skew it. A real fix is sensor fusion with the gyro (complementary filter). Next thing to improve.
- Re-zero if you move the phone. Full calibration is only needed when the mount direction changes.
- Thresholds (15 degree wheelie start, 0.8s minimum) are guesses, tune on the bike.

## Going native later
Needs a Mac and Xcode (or a cloud Mac) plus the $99/yr Apple dev account for TestFlight. Port the logic in index.html to SwiftUI + CoreMotion + CoreLocation. CoreMotion gives fused attitude directly, so angle accuracy gets much better.
