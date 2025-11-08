# Development

Developer documentation for contributing to and extending Take A Chance On Me.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Setup](#development-setup)
3. [Code Architecture](#code-architecture)
4. [Contributing Guidelines](#contributing-guidelines)
5. [Testing](#testing)
6. [Release Process](#release-process)

## Project Overview

### Technology Stack

**Language**: Swift 5.7+
- Modern Swift features
- Type-safe implementation
- Protocol-oriented design

**Framework**: SwiftUI
- Declarative UI
- State-driven architecture
- Native iOS performance

**Minimum Deployment**: iOS 15.6
- Backward compatibility
- Broad device support

### Repository Structure

```
TakeAChanceOnMeV1.0.2/
├── TakeAChanceOnMe/
│   ├── TakeAChanceOnMeApp.swift      # App entry point
│   ├── ContentView.swift              # Main view
│   └── Assets.xcassets/               # Icons, images
├── TakeAChanceOnMeTests/
│   └── TakeAChanceOnMeTests.swift    # Unit tests
├── TakeAChanceOnMeUITests/
│   ├── TakeAChanceOnMeUITests.swift  # UI tests
│   └── TakeAChanceOnMeUITestsLaunchTests.swift
└── TakeAChanceOnMe.xcodeproj          # Xcode project
```

### Git Workflow

**Branches**
- `main`: Production-ready code
- Feature branches: For new development

**Commit Style**
```
YYYY MMM DD Description (INITIALS) HHMM

Example:
2025 OCT 11 Fix keyboard dead-end bug and change range to 1-max new version 1.0.2 (MLF) 1027
```

## Development Setup

### Prerequisites

**Software Requirements**
- macOS Ventura (13.0) or later
- Xcode 14.0 or later
- Git 2.0+
- Apple Developer account (for device testing)

**Recommended Tools**
- Xcode Command Line Tools
- SF Symbols app (for icon browsing)
- iOS Simulator runtimes

### Initial Setup

**1. Clone Repository**
```bash
git clone https://github.com/fluhartyml/TakeAChanceOnMeV1.0.2.git
cd TakeAChanceOnMeV1.0.2
```

**2. Open Project**
```bash
open TakeAChanceOnMe.xcodeproj
```

**3. Configure Signing**
- Select project in navigator
- Choose "Signing & Capabilities"
- Select your development team
- Update bundle identifier if needed

**4. Select Scheme**
- Choose TakeAChanceOnMe scheme
- Select target device or simulator

**5. Build and Run**
```
Cmd + R
```

### Development Environment

**Recommended Xcode Settings**

1. **Editor**
   - Indentation: 4 spaces
   - Line length: 120 characters
   - Trim whitespace: On

2. **Code Style**
   - Use spaces, not tabs
   - Add newline at end of file
   - Follow Swift API Design Guidelines

3. **Behaviors**
   - Show issues while building
   - Auto-save on build
   - Clear console on run

## Code Architecture

### App Structure

**Entry Point**: `TakeAChanceOnMeApp.swift`
```swift
@main
struct TakeAChanceOnMeApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

**Main View**: `ContentView.swift`
- Single view architecture
- All UI and logic in one file
- State-driven updates

### State Management

**@State Properties**
```swift
@State private var maxNumber: Int = 100          // Maximum range value
@State private var generatedNumber: Int?         // Current random number
@State private var inputText: String = "100"     // Text field content
```

**@FocusState**
```swift
@FocusState private var isInputFocused: Bool     // Keyboard visibility
```

### Key Functions

**Number Generation**
```swift
private func generateNumber() {
    isInputFocused = false
    guard maxNumber >= 1 else {
        generatedNumber = nil
        return
    }
    let randomValue = Int.random(in: 1...maxNumber)
    generatedNumber = min(randomValue, 999_999_999)
}
```

**Number Formatting**
```swift
private func formatNumber(_ number: Int) -> String {
    let formatter = NumberFormatter()
    formatter.numberStyle = .decimal
    formatter.groupingSeparator = ","
    return formatter.string(from: NSNumber(value: number)) ?? "\(number)"
}
```

### UI Components

**Gradient Background**
```swift
LinearGradient(
    gradient: Gradient(colors: [
        Color(red: 0.6, green: 0.7, blue: 1.0),
        Color(red: 0.8, green: 0.6, blue: 1.0)
    ]),
    startPoint: .topLeading,
    endPoint: .bottomTrailing
)
```

**Input Validation**
```swift
.onChange(of: inputText) { newValue in
    let filtered = newValue.filter { $0.isNumber }
    if filtered != newValue {
        inputText = filtered
    }
    if let number = Int(filtered), number >= 1 {
        maxNumber = number
    } else if filtered.isEmpty {
        maxNumber = 1
    }
}
```

## Contributing Guidelines

### How to Contribute

1. **Fork the Repository**
   ```bash
   # On GitHub, click Fork
   git clone https://github.com/YOUR-USERNAME/TakeAChanceOnMeV1.0.2.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**
   - Follow code style guidelines
   - Add tests for new features
   - Update documentation

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "YYYY MMM DD Description (YOUR-INITIALS) HHMM"
   ```

5. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create Pull Request on GitHub
   ```

### Code Style

**Swift Style Guide**
- Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- Use meaningful variable names
- Add comments for complex logic
- Keep functions small and focused

**SwiftUI Best Practices**
- Extract complex views into subviews
- Use view modifiers efficiently
- Minimize state changes
- Avoid force unwrapping

**Example Code Style**
```swift
// GOOD
private func calculateResult(from input: Int) -> Int {
    return input * 2
}

// AVOID
private func calc(_ i: Int) -> Int {
    return i * 2
}
```

### Documentation

**Code Comments**
```swift
// MARK: - Properties
@State private var maxNumber: Int = 100

// MARK: - UI Components
var body: some View {
    // Implementation
}

// MARK: - Helper Functions
private func generateNumber() {
    // Implementation
}
```

**File Headers**
```swift
//
//  FileName.swift
//  TakeAChanceOnMe
//
//  Brief description of file purpose
//
```

### Pull Request Guidelines

**PR Checklist**
- [ ] Code builds without warnings
- [ ] All tests pass
- [ ] New tests added for new features
- [ ] Documentation updated
- [ ] Follows code style guidelines
- [ ] No hardcoded values
- [ ] Accessibility considered

**PR Description Template**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How was this tested?

## Screenshots
If UI changes, include screenshots
```

## Testing

### Unit Tests

**Location**: `TakeAChanceOnMeTests/`

**Running Tests**
```bash
# In Xcode
Cmd + U

# Command line
xcodebuild test -scheme TakeAChanceOnMe -destination 'platform=iOS Simulator,name=iPhone 14'
```

**Writing Tests**
```swift
import XCTest
@testable import TakeAChanceOnMe

class TakeAChanceOnMeTests: XCTestCase {
    func testRandomNumberGeneration() {
        // Test implementation
    }
}
```

### UI Tests

**Location**: `TakeAChanceOnMeUITests/`

**Purpose**
- Test user interactions
- Verify UI elements exist
- Check navigation flows

**Example UI Test**
```swift
func testGenerateButton() {
    let app = XCUIApplication()
    app.launch()

    let generateButton = app.buttons["Generate"]
    XCTAssertTrue(generateButton.exists)
    generateButton.tap()
}
```

### Manual Testing

**Test Cases**

1. **Basic Functionality**
   - Generate with default range
   - Change maximum value
   - Generate with custom range

2. **Input Validation**
   - Enter non-numeric characters
   - Enter very large numbers
   - Leave field empty

3. **Keyboard Handling**
   - Tap Done button
   - Tap background to dismiss
   - Generate while keyboard open

4. **Edge Cases**
   - Maximum = 1 (only one possible result)
   - Very large numbers (billions)
   - Rapid generation

5. **UI/UX**
   - Landscape orientation
   - Different device sizes
   - VoiceOver enabled

## Release Process

### Version Numbering

**Semantic Versioning**: X.Y.Z
- X: Major version (breaking changes)
- Y: Minor version (new features)
- Z: Patch version (bug fixes)

**Current Version**: 1.0.2

### Release Checklist

1. **Pre-Release**
   - [ ] All tests passing
   - [ ] No compiler warnings
   - [ ] Documentation updated
   - [ ] Version number incremented

2. **Build**
   - [ ] Archive for release
   - [ ] Validate archive
   - [ ] Check code signing

3. **Testing**
   - [ ] Test on physical device
   - [ ] Test on multiple iOS versions
   - [ ] Verify all features work

4. **Distribution**
   - [ ] App Store submission
   - [ ] Update GitHub release
   - [ ] Tag version in git

5. **Post-Release**
   - [ ] Monitor for crashes
   - [ ] Respond to feedback
   - [ ] Plan next version

### Creating a Release

**1. Update Version**
- Project settings → General → Version
- Update in code if hardcoded

**2. Archive Build**
```
Product → Archive
```

**3. Git Tag**
```bash
git tag -a v1.0.2 -m "Version 1.0.2: Keyboard fixes and range update"
git push origin v1.0.2
```

**4. GitHub Release**
- Create release on GitHub
- Attach builds if applicable
- Write release notes

## Development Roadmap

### Potential Features

**High Priority**
- Dark mode support
- Custom minimum range
- Multiple number generation

**Medium Priority**
- Dice roll presets
- History/recent numbers
- Sound effects

**Low Priority**
- Color theme customization
- Share functionality
- Widget support

### Known Issues

Check [GitHub Issues](https://github.com/fluhartyml/TakeAChanceOnMeV1.0.2/issues) for current bugs and feature requests.

## Resources

### Documentation
- [Swift Documentation](https://swift.org/documentation/)
- [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

### Tools
- [Xcode](https://developer.apple.com/xcode/)
- [SF Symbols](https://developer.apple.com/sf-symbols/)
- [TestFlight](https://developer.apple.com/testflight/)

### Community
- [Swift Forums](https://forums.swift.org/)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/swift)

## Getting Help

**For Developers**
- Open an issue on GitHub
- Email: [michael@fluharty.com](mailto:michael@fluharty.com)
- Check existing documentation

**For Users**
- See [User Guide](User-Guide)
- Check [Troubleshooting](Troubleshooting)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
