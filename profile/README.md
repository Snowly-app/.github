<div align="center">
  <h1>❄️ Snowly</h1>
  <p><strong>Your mountain companion. Track runs, check your gear, and share your ski day.</strong></p>
  <p><em>100% Open Source · Privacy-First · No Accounts · No Ads</em></p>
</div>

---

Snowly is an open-source iOS + watchOS ski tracking app that puts **privacy, design, and the mountain experience** first. No accounts. No social feeds. No ads. Just you and the snow.

## Vision

Most ski tracking apps are bloated with social features, paywalls, and data collection. Snowly takes a different path:

- **Privacy-first** — Your data stays on your device. No accounts, no telemetry, no third-party analytics. iCloud sync is optional and uses your private CloudKit container.
- **Offline by design** — Full tracking works without cell service. Ski maps are cached locally. Everything syncs when you're back online.
- **Beautiful & minimal** — A glanceable interface you can use with gloves on. Long-press to start, slide to stop. Speed curves, route maps, and share cards — not feature bloat.
- **Open source** — Built in the open. Contributions from skiers and snowboarders welcome.

## What We're Building

| Repository | Description |
|---|---|
| [**Snowly-ios**](https://github.com/Snowly-app/Snowly-ios) | iOS + watchOS app — Swift, SwiftUI, SwiftData, no external dependencies |
| [**Snowly-server**](https://github.com/Snowly-app/Snowly-server) | Backend powering real-time Crew location sharing |
| [**Snowly-index**](https://github.com/Snowly-app/Snowly-index) | Landing page — TypeScript, React, Rsbuild |

## Features

- 🎿 **Live Tracking** — GPS speed, altitude, distance, and vertical with real-time Bézier speed curves
- 🔄 **Automatic Run Detection** — Distinguishes ski runs from lift rides using GPS speed, altitude trends, and CoreMotion data
- 👥 **Crew** — Create a group, invite friends via deep link, see everyone's real-time location on the map, and drop pins to coordinate meet-ups
- ⌚ **Apple Watch Companion** — Independent watch tracking with HealthKit integration, haptic feedback, and complications
- 🎒 **Gear Checklist** — Organize gear by body zone with an interactive skier figure visualization
- 📊 **Session History** — Browse past ski days with detailed run-by-run breakdowns
- 📸 **Share Cards** — Generate 1080×1920 cards with your route map and stats
- 🗺️ **Ski Area Maps** — Automatic resort detection with trail/lift data from OpenStreetMap
- 🎵 **Music Control** — In-app Now Playing controls via MusicKit
- 🌤️ **Weather** — On-mountain conditions via WeatherKit
- 📐 **Metric & Imperial** — Full unit system support

## Tech Stack

- **iOS App** — Swift · SwiftUI · SwiftData · CoreLocation · CoreMotion · HealthKit · WeatherKit · MusicKit · CloudKit · MapKit
- **watchOS** — Independent tracking, connectivity via WatchConnectivity, workout sessions
- **Backend** — Real-time crew location sharing
- **Landing page** — TypeScript · React · Tailwind CSS · Rsbuild

## Contributing

Contributions are welcome! Whether it's bug fixes, new features, translations, or design improvements — open an issue or submit a pull request in the relevant repository.

## License

BSD 3-Clause License — see each repository for details.
