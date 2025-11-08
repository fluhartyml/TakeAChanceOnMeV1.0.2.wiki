# Getting Started

Welcome! This guide will help you get started with Take A Chance On Me, whether you're an end user or a developer.

## For Users

### System Requirements

- **iOS Version**: iOS 15.6 or later
- **Devices**: iPhone, iPad
- **Storage**: Less than 5 MB
- **Internet**: Not required (works offline)

### Installation

#### From Source (TestFlight or Development)

1. **Clone the Repository**
   ```bash
   git clone https://github.com/fluhartyml/TakeAChanceOnMeV1.0.2.git
   cd TakeAChanceOnMeV1.0.2
   ```

2. **Open in Xcode**
   - Double-click `TakeAChanceOnMe.xcodeproj`
   - Or open Xcode and select "Open a project or file"

3. **Select Your Device**
   - Choose your iOS device or simulator from the scheme selector

4. **Build and Run**
   - Click the Play button or press `Cmd + R`
   - The app will install and launch on your device

#### Requirements for Building

- **macOS**: Ventura or later
- **Xcode**: Version 14.0 or later
- **Swift**: Version 5.7 or later
- **Apple Developer Account**: Required for device installation

### First Launch

When you first open Take A Chance On Me, you'll see:

1. **Title**: "Take A Chance On Me" at the top
2. **Display Area**: Shows "?" until you generate your first number
3. **Maximum Number Input**: Default set to 100
4. **Range Display**: Shows "Range: 1 to 100"
5. **Generate Button**: Large button to create random numbers

## For Developers

### Quick Setup

```bash
# Clone repository
git clone https://github.com/fluhartyml/TakeAChanceOnMeV1.0.2.git
cd TakeAChanceOnMeV1.0.2

# Open in Xcode
open TakeAChanceOnMe.xcodeproj
```

### Project Structure

```
TakeAChanceOnMeV1.0.2/
├── TakeAChanceOnMe/
│   ├── TakeAChanceOnMeApp.swift      # App entry point
│   ├── ContentView.swift              # Main UI and logic
│   └── Assets.xcassets/               # App icons and resources
├── TakeAChanceOnMeTests/
│   └── TakeAChanceOnMeTests.swift    # Unit tests
└── TakeAChanceOnMeUITests/
    └── TakeAChanceOnMeUITests.swift  # UI tests
```

### Key Files

1. **TakeAChanceOnMeApp.swift**
   - Main app entry point
   - Defines the app structure
   - Uses `@main` attribute

2. **ContentView.swift**
   - Contains all UI and business logic
   - SwiftUI view implementation
   - State management with `@State` and `@FocusState`

### Development Environment

Recommended setup:
- **macOS**: Latest stable version
- **Xcode**: Latest stable release
- **iOS Simulator**: iOS 15.6+ for testing
- **Physical Device**: For real-world testing

### Building the Project

1. **Debug Build**
   ```
   Cmd + B (Build)
   Cmd + R (Run)
   ```

2. **Release Build**
   - Product → Scheme → Edit Scheme
   - Select "Release" for Run configuration
   - Build and run

3. **Archive for Distribution**
   - Product → Archive
   - Distribute App
   - Follow App Store or ad-hoc distribution flow

### Running Tests

**Unit Tests**
```
Cmd + U (Run all tests)
```

**UI Tests**
- Select TakeAChanceOnMeUITests scheme
- Press `Cmd + U`

### Code Signing

For device installation:
1. Open project settings
2. Select "Signing & Capabilities"
3. Choose your development team
4. Ensure "Automatically manage signing" is checked

## Next Steps

Once you have the app running:

1. **For Users**: Check out the [User Guide](User-Guide) to learn all features
2. **For Developers**: Read [Development](Development) for contribution guidelines
3. **Learn More**: Explore [Technical Details](Technical-Details) for architecture insights

## Troubleshooting Installation

### Common Issues

**"Unable to install"**
- Ensure your device is running iOS 15.6 or later
- Check that you have a valid provisioning profile
- Verify your Apple Developer account is active

**Build Errors**
- Clean build folder: `Cmd + Shift + K`
- Delete derived data: `Rm -rf ~/Library/Developer/Xcode/DerivedData`
- Restart Xcode

**Simulator Not Showing**
- Xcode → Window → Devices and Simulators
- Download required runtime if missing

For more help, see the [Troubleshooting](Troubleshooting) page.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
