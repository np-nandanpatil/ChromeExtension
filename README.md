The existing README needs significant updates as it doesn't accurately reflect the actual codebase functionality. Here's a corrected README:

# Chrome Extension - Daily Motivation & Countdown Timer

## Overview
This Chrome Extension (compatible with Chrome, Edge, and other Chromium-based browsers) displays motivational quotes along with a countdown timer when you open a new tab. The extension features a hardcoded target date (March 30, 2025) and shows both days remaining and time left in the current day, mixed with inspirational messages to help with goal tracking and daily motivation.

## Features
- **Random Quote Display**: Shows motivational quotes focused on consistency and goal achievement
- **Countdown Timer**: Displays days remaining until March 30, 2025
- **Daily Time Tracker**: Shows hours and minutes remaining in the current day
- **Clean Interface**: Simple, distraction-free design for new tab pages
- **Dynamic Content**: Combines static motivational quotes with real-time countdown data

## Tech Stack
- **HTML5**: Structure and layout (`index.html`)
- **CSS3**: Styling and visual design (`style.css`)
- **Vanilla JavaScript**: Core functionality and date calculations (`script.js`)
- **Chrome Extension Manifest V2/V3**: Extension configuration (`manifest.json`)

## Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/np-nandanpatil/ChromeExtension.git
   ```
2. Open Chrome/Edge and navigate to `chrome://extensions/` (or `edge://extensions/` for Edge)
3. Enable "Developer mode" by clicking the toggle switch in the top right corner
4. Click the "Load unpacked" button and select the cloned directory
5. The extension should now appear in your extensions list

## Usage
- Once installed and enabled, the extension automatically activates
- Open a new tab to see a randomly selected quote or countdown message
- The display includes:
  - Static motivational quotes ("Be consistent!", "Focus on small wins.", etc.)
  - Days remaining until March 30, 2025
  - Time remaining in the current day (hours and minutes)

## Code Structure
- `manifest.json`: Extension configuration and permissions
- `index.html`: New tab page structure
- `style.css`: Visual styling for the quote display
- `script.js`: Core logic for date calculations and quote selection
- `icon.png`: Extension icon
- `LICENSE.txt`: MIT license file

## Customization
To modify the target date, edit the `target` variable in `script.js`:
```javascript
const target = new Date('2025-03-30') // Change to your desired date
```

To add or modify quotes, update the `quotes` array in `script.js`.

## License
This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.