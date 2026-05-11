# Mallige Flower Rates

An Android app that displays daily Mallige (jasmine) flower rates in Karnataka, India. Fetches live prices from an API, shows 10-day history, and provides price predictions using weighted EMA.

## Features

- **Today's Rate** — Shows the current day's Mallige and Jaaji flower prices (updates at 12:30 PM IST)
- **Yesterday Comparison** — Displays price change (up/down) compared to the previous day
- **Price Prediction** — Weighted EMA forecast for today (before market update) and tomorrow
- **10-Day History** — Weekly table with consecutive calendar days; missing API dates show "—"
- **Auto-Sync** — Refreshes daily at 12:30 PM IST; also refreshes on app resume

## Tech Stack

| Layer | Library |
|-------|---------|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Architecture | Single-Activity, ViewModel + StateFlow |
| Networking | OkHttp 4.12.0 |
| JSON | Gson 2.11.0 |
| Encryption | AES (CryptoJS-compatible) |
| Async | Kotlin Coroutines |

## Building

```bash
# Build release APK
./gradlew assembleRelease

# Sign with debug key (or your own keystore)
apksigner sign --ks ~/.android/debug.keystore \
  --ks-pass pass:android \
  --out app/build/outputs/apk/release/app-release.apk \
  app/build/outputs/apk/release/app-release-unsigned.apk
```

## Requirements

- Android 8.0+ (API 26)
- Internet permission (auto-granted)
- Build: JDK 17+, Android SDK 35

## API

The app communicates with an encrypted API endpoint (`/mallige-api/flowerprices`). Requests are AES-encrypted payloads; responses contain daily rate entries with date, Mallige price, and Jaaji price.

## License

All rights reserved.
