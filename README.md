# RenderMonitor

An iOS and iPadOS SwiftUI application project, currently initialized from the standard Xcode SwiftUI template.

## Project Overview

- **Platform:** iOS / iPadOS (`iOS 18.5+`)
- **Language:** Swift 5.0
- **UI Framework:** SwiftUI
- **Bundle Identifier:** `atharv.choughule.dev.RenderMonitor`
- **Version:** `1.0` (Build `1`)

## Current Structure

```text
RenderMonitor/
├── RenderMonitor.xcodeproj/       # Xcode project configuration
└── RenderMonitor/
    ├── RenderMonitorApp.swift     # @main SwiftUI app entry point
    ├── ContentView.swift          # Root SwiftUI view (currently template placeholder)
    └── Assets.xcassets/           # AppIcon and AccentColor assets
```

### Key Files

- **`RenderMonitor/RenderMonitorApp.swift`**: Defines `RenderMonitorApp`, the `@main` entry point launching `ContentView` inside a `WindowGroup`.
- **`RenderMonitor/ContentView.swift`**: Defines `ContentView` (currently displaying the default SF Symbol `globe` and `"Hello, world!"` placeholder) along with a SwiftUI `#Preview`.
- **`RenderMonitor/Assets.xcassets`**: Houses the `AppIcon` and `AccentColor` asset sets.

## Getting Started

### Prerequisites

- macOS with Xcode installed (supporting iOS 18.5 SDK)

### Running the Project

1. Open `RenderMonitor.xcodeproj` in Xcode:
   ```sh
   open RenderMonitor.xcodeproj
   ```
2. Select an iOS or iPadOS simulator (or a connected device) from the scheme destination menu.
3. Press **Cmd + R** (or click **Run**) to build and launch the app.

## Current Status

This repository is at its initial commit (`Initial Commit`) and contains the baseline Xcode SwiftUI template with no external dependencies or test targets configured yet.
