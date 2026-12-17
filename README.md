# GoGreenMatrix Travel — P2P Vehicle Booking Platform

**Malaysia's all-in-one vehicle booking app — rent cars, MPVs, SUVs, vans, buses, and motorcycles, self-drive or with a professional driver. Vehicle owners (hosts) list their cars and earn. Live on the App Store, built with Flutter.**

[![App Store](https://img.shields.io/badge/App_Store-Live-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/us/app/gogreenmatrix-travel/id6761647571)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=for-the-badge)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)

> 📱 **Live on the App Store:** [Download GoGreenMatrix Travel](https://apps.apple.com/us/app/gogreenmatrix-travel/id6761647571) — Travel category · iPhone · iOS 15.6+ · Free
> Published by Green Matrix Travel Solution Sdn Bhd (Malaysia).

## Overview

GoGreenMatrix Travel is a dual-role peer-to-peer vehicle rental platform for the Malaysian market. One Flutter codebase serves both sides of the marketplace:

- **Renters (Users)** browse vehicles by category, search by location, date, and price, and book self-drive rentals or cars with a professional driver — with transparent, upfront pricing in RM.
- **Hosts** list their vehicles, manage bookings, track earnings and booking growth on an analytics dashboard, and complete identity verification including APAD compliance data capture.

The app covers the full rental lifecycle: discovery, filtering, booking requests, trip management with map-based pickup, check-in/check-out, payments, ratings, and host earnings visibility.

## Screenshots

<p align="center">
  <img src="docs/screenshots/01-find-your-car.jpg" width="24%" alt="GoGreenMatrix — Find Your Desired Perfect Car" />
  <img src="docs/screenshots/02-dual-role.jpg" width="24%" alt="GoGreenMatrix — Dual-role: User or Host" />
  <img src="docs/screenshots/03-search-filters.jpg" width="24%" alt="GoGreenMatrix — Book Your Ride Easily with filters" />
  <img src="docs/screenshots/04-trip-details.jpg" width="24%" alt="GoGreenMatrix — Flexible Rental Plans, trip details" />
</p>
<p align="center">
  <img src="docs/screenshots/05-host-dashboard.jpg" width="24%" alt="GoGreenMatrix — Host earnings dashboard" />
  <img src="docs/screenshots/06-host-profile.jpg" width="24%" alt="GoGreenMatrix — Host profile and transactions" />
  <img src="docs/screenshots/07-bookings-ratings.jpg" width="24%" alt="GoGreenMatrix — Bookings and ratings" />
  <img src="docs/screenshots/08-onboarding.jpg" width="24%" alt="GoGreenMatrix — Premium fleet onboarding" />
</p>

## Key Features

### For renters

- **Browse by vehicle category** — motorcycles, cars, MPVs, SUVs, vans, and buses for daily travel, holidays, business trips, and group transport
- **Smart search & filters** — location (country/state/city), pick-up & return date/time, and RM price range, with nearby cars sorted by distance
- **Self-drive or with driver** — choose to drive yourself or hire a professional driver, with driver details shown on the trip
- **Flexible rental plans** — hourly, daily, or long-term rentals with clear, upfront pricing and no hidden fees
- **Real-time availability** — live vehicle availability with instant booking confirmation
- **Full booking lifecycle** — pending → confirmed → ongoing → completed/canceled, with trip details, map-based pickup location, and post-trip ratings
- **Favorites, chat & notifications** — save cars, message hosts, and stay updated on booking status

### For hosts

- **Earnings dashboard** — total earnings, total trips, active vehicles, pending requests, and a 12-month booking-rate growth chart
- **Vehicle management** — list cars with photos and details, manage availability and pricing
- **Booking management** — accept requests, handle check-in/check-out, and track every trip
- **Verification & compliance** — photo/KYC verification uploads and APAD compliance data capture for the Malaysian market
- **Self-booking & transactions** — hosts can book their own vehicles and review transaction history from their profile

### Platform

- **Dual-role single app** — role selection at sign-up (User/Host) with separate renter and host modules in one codebase
- **Maps & location** — Google Maps with geolocation and geocoding for pickup points and nearby discovery
- **Dynamic pricing** — date-based pricing with calendar and date-range pickers
- **Media workflows** — multi-image uploads for car galleries and verification documents

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Flutter (Dart) |
| State management | GetX (`get`, `get_storage`) |
| Maps & location | Google Maps (`google_maps_flutter`), Geolocator, Geocoding |
| Booking & pricing | Syncfusion DatePicker, Table Calendar, Intl |
| Host analytics | fl_chart, bar_chart |
| Media | Image Picker, File Picker, Multi Image Picker (car photos & KYC uploads) |
| Networking | HTTP (REST API) |
| Auth UX | PIN code fields (OTP), country picker, phone number parsing |
| UI | Google Fonts, Flutter SVG, Carousel Slider, Rating Bar |

## Architecture

```
lib/
  screens/       Renter experience — home, car discovery, booking flow,
                 trip details, check-in/out, chat, reviews, profile
  host_screen/   Host experience — earnings dashboard & charts, car
                 management, host bookings, check-in/out, KYC uploads
  widgets/       Shared UI components
  constants/     Theme, strings, and app-wide constants
  services/      API and platform service layer
```

The codebase is organized feature-by-feature with a clear split between the renter and host journeys, so each role's flows can evolve independently while sharing models, widgets, and services.

## Getting Started

### Prerequisites

- Flutter SDK (stable channel) and Dart
- Xcode (for iOS) / Android Studio (for Android)
- Access to the GoGreenMatrix backend API
- A Google Maps API key for map features

### Setup

```bash
git clone https://github.com/erfanworks/gogreenmatrix-travel.git
cd gogreenmatrix-travel
flutter pub get
flutter run
```

### Notes

- Configure your own API base URL and Google Maps API key before running — never commit real keys or signing credentials.
- Location features require device location permission; test pickup/nearby flows on a physical device.

## License

© 2026 Green Matrix Travel Solution Sdn Bhd. All rights reserved. This codebase is published for portfolio and evaluation purposes only; no permission is granted to copy, modify, or distribute it without prior written permission from the copyright holder. See [LICENSE](LICENSE) for details.

## Developer

Built by [Md. Erfan Hasnat](https://github.com/erfanworks) — Flutter Developer specializing in native-heavy iOS/Android apps and full-cycle product development.

Portfolio: [shawon-flutter.vercel.app](https://shawon-flutter.vercel.app) · LinkedIn: [Md. Erfan Hasnat](https://www.linkedin.com/in/erfan-hasnat-shawon-6471b238a)
