# Wander - iOS

A native iOS travel discovery and itinerary planning application built with SwiftUI and Supabase that helps travelers explore destinations, filter curated experiences, and organize day-by-day trip schedules.

![Platform](https://img.shields.io/badge/Platform-iOS%2016.0%2B-blue?logo=apple)
![Swift](https://img.shields.io/badge/Swift-5.9-orange?logo=swift)
![Framework](https://img.shields.io/badge/Framework-SwiftUI-007AFF?logo=swift)
![Backend](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase)
![IDE](https://img.shields.io/badge/Xcode-15.0%2B-147EFB?logo=xcode)

## Features

* **Destination Discovery & Filtering:** Browse curated travel spots via `ExplorePage` and refine recommendations by experience category using reusable `FilterExperience` chips and `SpotCard` previews.
* **Detailed Destination Guides:** Inspect rich destination overviews, highlights, and travel details on `DestinationPage`.
* **Day-by-Day Itinerary Builder:** Organize multi-day travel schedules cleanly using structured `DayHeader` dividers and `ItineraryCard` entries on `ItineraryPage`.
* **Cloud Authentication & Sync:** Supports user registration (`CreateAcctPage`), login (`LogInPage`), and backend session management powered by `SupabaseManager`.
* **User Profile & Travel Settings:** Manage personal traveler profiles (`ProfilePage`, `ProfileDetailRow`) and customize trip and app preferences (`SettingPage`, `TravelSettingsCard`, `AppPreferencesCard`).
* **Tabbed App Navigation:** Provides smooth switching between Explore, Itinerary, Profile, and Settings through `TabViewNavigation`.

## How it Works

Wander follows a modular **component-driven SwiftUI architecture** backed by **Supabase**:

1. **App Launch & Authentication:** `WanderApp` initializes the root interface (`SplashScreenView` / `ContentView`) and connects to the backend via `SupabaseManager`. Unauthenticated users register through `CreateAcctPage` or sign in via `LogInPage`.
2. **Explore & Destination Flow:** Inside `MainPage` and `ExplorePage`, users browse destinations rendered with `SpotCard` and filter results dynamically with `FilterExperience`. Selecting a spot navigates to `DestinationPage`.
3. **Itinerary & Profile Management:** `TabViewNavigation` coordinates navigation across `ItineraryPage` (displaying `DayHeader` and `ItineraryCard` items), `ProfilePage`, and `SettingPage`.

## Tech Stack

* **Language:** Swift 5
* **UI Framework:** SwiftUI
* **Backend & Auth:** Supabase (`supabase-swift` via Swift Package Manager)
* **Package Manager:** Swift Package Manager (`Package.resolved`)
* **IDE & Build System:** Xcode (`Wander.xcodeproj`)

## Project Structure

```text
Wander_iOS/
├── Wander.xcodeproj/                   # Xcode project configuration & SwiftPM dependencies
└── Wander/
    ├── App/
    │   ├── WanderApp.swift             # Primary SwiftUI @main app entry point
    │   ├── MyApp.swift                 # App configuration & environment setup
    │   └── SupabaseManager.swift         # Singleton Supabase client initialization
    ├── Assets.xcassets/                # AppIcon, AccentColor, splash & brand imagery
    ├── Components/
    │   ├── AppPreferencesCard.swift    # Reusable UI card for app-level settings
    │   ├── DayHeader.swift             # Section header component for itinerary days
    │   ├── FilterExperience.swift      # Interactive category filter pill/selector
    │   ├── ItineraryCard.swift         # Scheduled activity/stop card component
    │   ├── ProfileDetailRow.swift      # Formatted user profile attribute row
    │   ├── SpotCard.swift              # Destination preview card for Explore feeds
    │   └── TravelSettingsCard.swift    # Reusable UI card for travel preferences
    ├── Navigation/
    │   └── TabViewNavigation.swift     # Bottom tab bar navigation controller
    ├── Views/
    │   ├── Auth/
    │   │   ├── CreateAcctPage.swift    # New user registration screen
    │   │   └── LogInPage.swift         # Existing user authentication screen
    │   ├── Explore/
    │   │   ├── DestinationPage.swift   # Full destination detail view
    │   │   └── ExplorePage.swift       # Destination discovery & filter feed
    │   ├── Itinerary/
    │   │   └── ItineraryPage.swift     # Day-by-day trip schedule view
    │   ├── Main/
    │   │   └── MainPage.swift          # Authenticated root container view
    │   ├── Profile/
    │   │   └── ProfilePage.swift       # Traveler profile & account overview
    │   ├── Settings/
    │   │   └── SettingPage.swift       # App and travel preferences screen
    │   └── Splash/
    │       └── SplashScreenView.swift  # Branded launch splash screen
    ├── ContentView.swift               # Root navigation & session state router
    └── README.md
```

## Getting Started

### Prerequisites

* **macOS** 13.0 (Ventura) or later
* **Xcode** 15.0 or later
* **iOS Simulator** or physical iPhone running **iOS 16.0+**
* Active **Supabase** project URL and anon public API key (configured in `SupabaseManager.swift`)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/k1iff/wander_ios.git
   cd wander_ios
   ```

2. **Open the project in Xcode:**
   ```bash
   open Wander.xcodeproj
   ```

3. **Resolve Swift Package dependencies:**
   * Allow Xcode to automatically resolve `supabase-swift` packages listed in `Package.resolved` (or select **File > Packages > Resolve Package Versions**).

4. **Configure Supabase credentials:**
   * Open `Wander/App/SupabaseManager.swift` and verify your Supabase project URL and public anon key are set.

5. **Build and run:**
   * Select an iOS Simulator (e.g., **iPhone 15 Pro**) and press `Cmd + R` to launch the app.

## Usage Examples

### Exploring Destinations

1. Launch **Wander** and sign in on `LogInPage` (or create an account via `CreateAcctPage`).
2. On the **Explore** tab (`ExplorePage`), tap experience tags in `FilterExperience` to narrow down spots.
3. Tap any `SpotCard` to open `DestinationPage` and review location details.

### Managing Your Trip Itinerary

1. Switch to the **Itinerary** tab (`ItineraryPage`) using `TabViewNavigation`.
2. View your scheduled activities grouped under each `DayHeader` and inspect stop details in each `ItineraryCard`.

## How to Contribute

Contributions, bug reports, and feature suggestions are welcome!

1. **Fork** the repository (`https://github.com/k1iff/wander_ios`).
2. **Create a new feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit your changes** with clear, descriptive messages:
   ```bash
   git commit -m "Add: description of your feature or fix"
   ```
4. **Push to your branch:**
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a **Pull Request** detailing your changes and any UI or Supabase schema updates.

## Important Links

* **Repository:** [github.com/k1iff/wander_ios](https://github.com/k1iff/wander_ios)
* **Issue Tracker:** [github.com/k1iff/wander_ios/issues](https://github.com/k1iff/wander_ios/issues)
* **Supabase Swift SDK:** [github.com/supabase/supabase-swift](https://github.com/supabase/supabase-swift)
* **SwiftUI Documentation:** [developer.apple.com/documentation/swiftui](https://developer.apple.com/documentation/swiftui)

---

Made by [k1iff](https://github.com/k1iff)
