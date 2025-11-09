# Freedom Day Countdown Board

A **Freedom Board** for the [NHL LED Scoreboard](https://github.com/falkyre/nhl-led-scoreboard) that displays a countdown to Independence Day (July 4th) celebration.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Display Modes](#display-modes)

---

## Features

- Dynamic countdown to July 4th celebration
- Automatic holiday observance adjustment for weekends
- Festive animations with fireworks and flag graphics
- Special celebration mode on Independence Day
- Historic July 4th quote display
- Supports LED matrix displays

---

## Installation

1. Use the NHL Led Scoreboard's plugin manager python script to install:

   ```bash
   python plugins.py add https://github.com/tsmooth3/nls-plugin-freedom-day.git
   ```

2. Add `freedom_board` to your NHL-LED-Scoreboard's main configuration:

   ```bash
   nano config/config.json
   ```

   For example, to add it to the board rotation:

   ```json
   "states": {
       "off_day": [
           "season_countdown",
           "freedom_board",
           "scoreticker",
           "clock"
       ]
   }
   ```

   **Note:** You must restart the scoreboard for changes to take effect.

---

## Configuration

The board requires the following assets to be present in your scoreboard's assets directory:
- `assets/images/fireworks.gif` - Animated fireworks display
- `assets/images/64flag.gif` - Animated American flag

---

## How It Works

1. The board calculates the days until the next July 4th celebration
2. It automatically adjusts for weekend observances:
   - If July 4th falls on Sunday, celebrated on Friday, July 2nd
   - If July 4th falls on Saturday, celebrated on Friday, July 3rd
   - If July 4th falls on Monday, celebrated on Monday, July 4th
3. Displays two distinct modes:
   - Countdown Mode: Shows days remaining with flag animation
   - Celebration Mode: Activates on Independence Day

---

## Display Modes

### Countdown Mode
- Displays remaining days until celebration
- Shows animated American flag
- Text size adjusts automatically for 1-3 digit numbers
- Updates every 15 seconds

### Celebration Mode
- Alternates between fireworks and flag animations
- Displays "FREEDOM!!!" text
- Shows scrolling historic July 4th quote from John Adams
- Festive visual effects

The board automatically switches between modes based on the current date and adjusts the display accordingly.
