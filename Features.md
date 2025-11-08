# Features

Take A Chance On Me offers a comprehensive set of features designed for simplicity, beauty, and functionality.

## Core Features

### Random Number Generation

**Customizable Range**
- Generate numbers from 1 to any positive integer
- Default range: 1 to 100
- Maximum supported value: 999,999,999 (9 digits)
- Inclusive range (both minimum and maximum are possible results)

**True Randomness**
- Uses Swift's `Int.random(in:)` for cryptographically secure randomness
- Each number in the range has equal probability
- Independent results (previous results don't affect future ones)

### User Interface

**Beautiful Gradient Background**
- Soft purple-blue gradient
- Colors: Blue (RGB: 0.6, 0.7, 1.0) to Purple (RGB: 0.8, 0.6, 1.0)
- Gradient flows from top-left to bottom-right
- Covers entire screen, including safe areas

**Large Number Display**
- 120-point bold, rounded font
- White text on gradient background
- Automatic scaling to fit screen (minimum 1% scale factor)
- Comma formatting for readability (e.g., "1,234,567")
- Shows "?" placeholder before first generation

**Responsive Layout**
- Adapts to iPhone and iPad screen sizes
- Portrait and landscape orientation support
- Proper spacing and padding on all devices
- Safe area awareness

### Input System

**Smart Number Input**
- Numeric keypad for easy entry
- Real-time validation (only accepts digits)
- Automatic filtering of non-numeric characters
- Prevents negative numbers or zero
- Default value: 100

**Keyboard Management**
- "Done" button appears above keyboard
- Tap background to dismiss keyboard
- Auto-dismiss when generating number
- Focus management with `@FocusState`

**Range Display**
- Shows current range: "Range: 1 to [max]"
- Updates in real-time as you type
- Comma formatting for large numbers
- Semi-transparent white text

### Generation Button

**Large, Accessible Button**
- Full-width design with 40-point horizontal padding
- "Generate" label in 28-point medium weight font
- White outline (3-point stroke)
- Rounded corners (16-point radius)
- High contrast for visibility

**Interaction**
- Single tap to generate
- Dismisses keyboard automatically
- Instant number display
- No loading or delay

## Technical Features

### Performance

**Efficient Rendering**
- SwiftUI declarative views
- Minimal state updates
- Optimized for smooth animations
- Low memory footprint

**Instant Generation**
- No network required
- Offline functionality
- Millisecond response time
- No caching or history (privacy-focused)

### Compatibility

**iOS Version Support**
- iOS 15.6 and later
- Built with modern Swift and SwiftUI
- No deprecated APIs
- Future-proof architecture

**Device Support**
- iPhone (all sizes)
- iPad (all sizes)
- iPhone SE and Plus models
- iPad Mini, Air, and Pro

### Accessibility

**Built-in Accessibility**
- VoiceOver compatible
- Dynamic Type support (text scaling)
- High contrast display
- Large touch targets

**User-Friendly Design**
- Clear visual hierarchy
- Intuitive controls
- Minimal learning curve
- No hidden features

## Advanced Features

### Number Formatting

**Comma Separators**
- Automatically adds thousands separators
- Uses `NumberFormatter` with decimal style
- Locale-aware formatting
- Example: 1000000 displays as "1,000,000"

**Display Limits**
- Caps display at 999,999,999 (9 digits)
- Prevents number truncation on screen
- Maintains visual clarity
- Handles extremely large inputs gracefully

### Input Validation

**Real-Time Filtering**
- Removes non-numeric characters instantly
- Allows only digits (0-9)
- Prevents paste of invalid content
- Maintains cursor position

**Boundary Handling**
- Minimum value: 1
- Empty input defaults to 1
- No upper limit on input (capped at display)
- Graceful handling of edge cases

## Version-Specific Features

### Version 1.0.2 (Current)

**Keyboard Bug Fix**
- Fixed keyboard dead-end bug
- Improved keyboard dismissal
- Better focus management

**Range Update**
- Changed minimum from 0 to 1
- More intuitive range (1-based)
- Updated UI to reflect new range

### Version 1.0.1

**iOS 15.6 Compatibility**
- Refactored for older iOS versions
- Removed SwiftData dependency
- Backward compatibility improvements

**Bug Fixes**
- Minor UI adjustments
- Stability improvements

### Initial Release (1.0.0)

**Core Functionality**
- Basic random number generation
- Gradient UI design
- Number input and validation
- App Store submission ready

## Privacy Features

**No Data Collection**
- No analytics or tracking
- No network connections
- No data storage
- No user accounts

**Privacy-First Design**
- All processing on-device
- No history or logs
- Fresh start every launch
- Complete anonymity

## UI/UX Features

### Visual Design

**Color Scheme**
- Calming gradient background
- White text for maximum contrast
- Semi-transparent elements for depth
- Consistent color language

**Typography**
- System fonts for familiarity
- Rounded design for friendliness
- Multiple font weights for hierarchy
- Scalable text sizes

### Interaction Design

**Tap Gestures**
- Background tap to dismiss keyboard
- Button tap to generate
- Text field tap to focus
- Clear feedback for all actions

**Visual Feedback**
- Number appears immediately
- Range updates in real-time
- Button press states
- Smooth transitions

## Future Feature Ideas

While not currently implemented, potential future enhancements could include:

- Multiple number generation
- History of recent numbers
- Dice roll modes (D6, D20, etc.)
- Sound effects
- Dark mode toggle
- Number exclusion list
- Share results
- Custom color themes

See [Development](Development) for contribution guidelines.

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
