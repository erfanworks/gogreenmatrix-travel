# GoGreenMatrix Travel - P2P Vehicle Booking Platform

**A vehicle booking app for Malaysia. Renters book cars, MPVs, SUVs, vans, buses, and motorcycles, with or without a driver. Hosts list their vehicles and earn from bookings. It's live on the App Store and built with Flutter.**

[![App Store](https://img.shields.io/badge/App_Store-Live-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/us/app/gogreenmatrix-travel/id6761647571)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=for-the-badge)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)

> 📱 **Live on the App Store:** [Download GoGreenMatrix Travel](https://apps.apple.com/us/app/gogreenmatrix-travel/id6761647571) - Travel category · iPhone · iOS 15.6+ · Free
> Published by Green Matrix Travel Solution Sdn Bhd (Malaysia).

## Overview

I built GoGreenMatrix Travel for the Malaysian market. It's a peer-to-peer vehicle rental app. One Flutter codebase handles both sides:

- **Renters (Users)** browse vehicles by category, search by location, date, and price, and book self-drive rentals or cars with a professional driver. Prices show upfront in RM.
- **Hosts** list their vehicles, manage bookings, track earnings and booking growth on a dashboard, and complete identity checks including APAD compliance data.

The app covers the whole trip: finding a car, booking it, pickup with a map, check-in and check-out, payments, ratings, and host earnings.

## Screenshots

<p align="center">
  <img src="docs/screenshots/01-find-your-car.jpg" width="24%" alt="GoGreenMatrix - Find Your Desired Perfect Car" />
  <img src="docs/screenshots/02-dual-role.jpg" width="24%" alt="GoGreenMatrix - Dual-role: User or Host" />
  <img src="docs/screenshots/03-search-filters.jpg" width="24%" alt="GoGreenMatrix - Book Your Ride Easily with filters" />
  <img src="docs/screenshots/04-trip-details.jpg" width="24%" alt="GoGreenMatrix - Flexible Rental Plans, trip details" />
</p>
<p align="center">
  <img src="docs/screenshots/05-host-dashboard.jpg" width="24%" alt="GoGreenMatrix - Host earnings dashboard" />
  <img src="docs/screenshots/06-host-profile.jpg" width="24%" alt="GoGreenMatrix - Host profile and transactions" />
  <img src="docs/screenshots/07-bookings-ratings.jpg" width="24%" alt="GoGreenMatrix - Bookings and ratings" />
  <img src="docs/screenshots/08-onboarding.jpg" width="24%" alt="GoGreenMatrix - Premium fleet onboarding" />
</p>

## Key Features

### For renters

- **Browse by vehicle category** - motorcycles, cars, MPVs, SUVs, vans, and buses for daily travel, holidays, business trips, and group transport
- **Search and filters** - location (country/state/city), pick-up and return date/time, and RM price range, with nearby cars sorted by distance
- **Self-drive or with driver** - drive yourself or hire a professional driver, with driver details shown on the trip
- **Flexible rental plans** - hourly, daily, or long-term rentals with clear, upfront pricing and no hidden fees
- **Live availability** - see which vehicles are free and get instant booking confirmation
- **Booking steps** - pending → confirmed → ongoing → completed/canceled, with trip details, map-based pickup location, and post-trip ratings
- **Favorites, chat and notifications** - save cars, message hosts, and stay updated on booking status

### For hosts

- **Earnings dashboard** - total earnings, total trips, active vehicles, pending requests, and a 12-month booking-rate growth chart
- **Vehicle management** - list cars with photos and details, manage availability and pricing
- **Booking management** - accept requests, handle check-in/check-out, and track every trip
- **Verification and compliance** - photo/KYC verification uploads and APAD compliance data capture for the Malaysian market
- **Self-booking and transactions** - hosts can book their own vehicles and review transaction history from their profile

### Platform

- **Two roles in one app** - role selection at sign-up (User/Host) with separate renter and host modules in one codebase
- **Maps and location** - Google Maps with geolocation and geocoding for pickup points and nearby discovery
- **Date-based pricing** - prices change by date, with calendar and date-range pickers
- **Photo uploads** - multi-image uploads for car galleries and verification documents

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Flutter (Dart) |
| State management | GetX (`get`, `get_storage`) |
| Maps and location | Google Maps (`google_maps_flutter`), Geolocator, Geocoding |
| Booking and pricing | Syncfusion DatePicker, Table Calendar, Intl |
| Host analytics | fl_chart, bar_chart |
| Media | Image Picker, File Picker, Multi Image Picker (car photos and KYC uploads) |
| Networking | HTTP (REST API) |
| Auth UX | PIN code fields (OTP), country picker, phone number parsing |
| UI | Google Fonts, Flutter SVG, Carousel Slider, Rating Bar |

## Architecture

```
lib/
  screens/       Renter experience - home, car discovery, booking flow,
                 trip details, check-in/out, chat, reviews, profile
  host_screen/   Host experience - earnings dashboard and charts, car
                 management, host bookings, check-in/out, KYC uploads
  widgets/       Shared UI components
  constants/     Theme, strings, and app-wide constants
  services/      API and platform service layer
```

I split the code into renter and host parts. Each side can change on its own, while models, widgets, and services stay shared.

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

- Set your own API base URL and Google Maps API key before running. Never commit real keys or signing credentials.
- Location features need device location permission. Test pickup and nearby flows on a physical device.

## License

© 2026 Green Matrix Travel Solution Sdn Bhd. All rights reserved. This codebase is published for portfolio and evaluation purposes only; no permission is granted to copy, modify, or distribute it without prior written permission from the copyright holder. See [LICENSE](LICENSE) for details.

## Developer

I built this app. I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer. I work on apps that need native features and careful release work.

Portfolio: [shawon-flutter.vercel.app](https://shawon-flutter.vercel.app) · LinkedIn: [Md. Erfan Hasnat](https://www.linkedin.com/in/erfan-hasnat-shawon-6471b238a)
