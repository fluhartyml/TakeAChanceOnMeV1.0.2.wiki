# User Guide

Complete guide to using Take A Chance On Me for all your random number needs.

## Table of Contents

1. [Basic Usage](#basic-usage)
2. [Setting the Range](#setting-the-range)
3. [Generating Numbers](#generating-numbers)
4. [Understanding the Display](#understanding-the-display)
5. [Tips and Tricks](#tips-and-tricks)
6. [Use Cases](#use-cases)

## Basic Usage

### Your First Random Number

1. **Launch the app**
   - Tap the Take A Chance On Me icon
   - Wait for the app to load (instant)

2. **Review the default range**
   - Default maximum: 100
   - Range shown: "Range: 1 to 100"

3. **Tap "Generate"**
   - Large button at bottom of screen
   - Number appears immediately
   - Result will be between 1 and 100

That's it! You've generated your first random number.

## Setting the Range

### Changing the Maximum Number

**Step 1: Tap the Number Field**
- Located in the center of the screen
- Shows current maximum (default: 100)
- Keyboard appears automatically

**Step 2: Enter Your Number**
- Use the numeric keypad
- Type any positive integer
- Example: Type "50" for numbers 1-50

**Step 3: Dismiss the Keyboard**
- Tap "Done" button above keyboard
- Or tap anywhere on the gradient background
- Or tap "Generate" (auto-dismisses keyboard)

### Range Rules

**Minimum Value**: Always 1
- The app generates numbers starting from 1
- You cannot set a minimum below 1

**Maximum Value**: Up to 999,999,999
- Can enter any positive integer
- Display caps at 999,999,999 (9 digits)
- Larger numbers work but may be capped for display

**Invalid Input**: Automatically handled
- Non-numeric characters are filtered out
- Empty field defaults to 1
- Negative numbers not allowed

### Range Examples

| Maximum Input | Generated Range | Example Results |
|--------------|----------------|-----------------|
| 6 | 1 to 6 | 1, 3, 5, 6 (like a die) |
| 10 | 1 to 10 | 1, 7, 10 |
| 100 | 1 to 100 | 23, 67, 100 |
| 1000 | 1 to 1,000 | 247, 999, 1 |
| 1000000 | 1 to 1,000,000 | 456,789, 12,345 |

## Generating Numbers

### The Generate Button

**Location**: Bottom of screen
- Full-width button with padding
- White outline on gradient background
- "Generate" text in large font

**How to Use**
1. Set your desired maximum (or use default 100)
2. Tap the "Generate" button
3. Random number appears instantly
4. Generate again anytime

### Generation Behavior

**Each Generation is Independent**
- Previous results don't affect new ones
- Each number in range has equal probability
- True randomness every time

**What Happens When You Tap**
1. Keyboard dismisses (if open)
2. Random number calculated
3. Number displayed with comma formatting
4. Previous number replaced

**No Limits**
- Generate as many times as you want
- No cooldown or waiting
- No history stored
- Completely fresh each time

## Understanding the Display

### Main Number Display

**Before First Generation**
- Shows: "?"
- Semi-transparent white
- Indicates no number yet generated

**After Generation**
- Shows: Your random number
- Bold, bright white
- Large size (120 points)
- Comma-formatted for readability

**Number Formatting**
- 1,000 displays as "1,000"
- 50,000 displays as "50,000"
- 1,000,000 displays as "1,000,000"
- Easy to read at a glance

### Range Display

**Location**: Below number input field
- Shows: "Range: 1 to [maximum]"
- Updates in real-time as you type
- Semi-transparent white text

**Purpose**
- Confirms your current settings
- Shows formatted maximum
- Helps avoid errors

### Input Field Display

**Appearance**
- Light gray background (75% white)
- Black text
- Rounded corners
- Large, easy-to-read font

**Label**: "Maximum Number"
- Appears above input field
- White text
- Clarifies field purpose

## Tips and Tricks

### Quick Tips

**Dismiss Keyboard Fast**
- Tap anywhere on the gradient background
- No need to hunt for "Done" button

**Change Range Quickly**
- Just start typing in the number field
- No need to clear previous value
- Select all with a long press, then type

**See Range While Typing**
- Watch the "Range: 1 to X" text
- Updates as you type each digit
- Catch errors before generating

### Common Patterns

**Rolling a Die**
- Set maximum to 6
- Generate for D6 results
- Or use 20 for D20, etc.

**Picking from a List**
- Count items in your list
- Set maximum to that number
- Generated number is the chosen item position

**Making Decisions**
- Use 2 for yes/no (1 = yes, 2 = no)
- Use 100 for percentage probability
- Use any range that fits your decision

### Power User Features

**Large Numbers**
- Enter millions or billions
- App handles gracefully
- Display shows formatted version

**Rapid Generation**
- Keep tapping Generate
- Instant results every time
- No cooldown period

**Precision Control**
- Set exact maximum needed
- No wasted numbers outside range
- Every result is valid

## Use Cases

### Gaming

**Tabletop RPG Dice**
```
D6:  Maximum = 6
D10: Maximum = 10
D20: Maximum = 20
D100: Maximum = 100
```

**Board Games**
- Replace lost dice
- Random player order (1 to player count)
- Resolve ties

**Card Games**
- Pick random card (1 to 52)
- Assign seat positions
- Determine dealer

### Decision Making

**Random Selection**
- Choose from a list
- Pick a winner from entries
- Select random team member

**Yes/No Decisions**
- Maximum = 2
- 1 = Yes, 2 = No
- Simple and unbiased

**Probability Testing**
- Maximum = 100
- If result ≤ X, event happens
- Simulate percentage chances

### Education

**Math Practice**
- Generate problem numbers
- Create random datasets
- Demonstrate probability

**Classroom Activities**
- Pick random student (1 to class size)
- Create groups
- Random quiz questions

### Personal Use

**Picking Restaurants**
1. List your options
2. Number them 1 to N
3. Set maximum to N
4. Generate to decide

**Exercise Routines**
- Random rep counts
- Exercise selection
- Variety in workouts

**Breaking Routines**
- Random wake times (within range)
- Spontaneous decisions
- Avoid decision fatigue

### Creative Work

**Writing Prompts**
- Random word selection
- Character traits
- Plot point choosing

**Art Projects**
- Color selection
- Pattern generation
- Random constraints

**Music Practice**
- Random scale selection
- Tempo variation
- Song order

## Accessibility

### VoiceOver Support

The app works with VoiceOver:
- Number field announces current value
- Generate button is clearly labeled
- Results are read aloud
- Range information is accessible

### Text Size

The app respects Dynamic Type:
- Text scales with system settings
- Large text remains readable
- Layout adjusts automatically

### High Contrast

The gradient and white text provide:
- High contrast for visibility
- Clear distinction between elements
- Readable in various lighting conditions

## Frequently Asked Questions

**Q: Is the randomness truly random?**
A: Yes, uses Swift's cryptographically secure random number generator.

**Q: Can I get the same number twice?**
A: Yes, each generation is independent. Repeats are possible and normal.

**Q: What's the maximum number I can use?**
A: You can enter any positive integer, but display caps at 999,999,999.

**Q: Can I set a minimum other than 1?**
A: Not in version 1.0.2. The range always starts at 1.

**Q: Does it work offline?**
A: Yes, completely offline. No internet required.

**Q: Is my data tracked?**
A: No. The app doesn't store, transmit, or track anything.

For more help, see [Troubleshooting](Troubleshooting).

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
