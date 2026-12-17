# Changelog

Release notes for More Docks, newest first. The app updates itself from its menu (Check for Updates…). Downloads: https://moredocks.kitpear.com

## 1.3.2 (build 210)

### Fix

- With magnification on, moving the pointer across a Dock’s separator no longer makes the Dock shrink at both ends.

## 1.3.1 (build 209)

### Smoother, like the macOS Dock

- Dragging a Dock’s separator to resize it is now smooth: the Dock follows the pointer without stutter or shaking.
- When you quit an app that isn’t kept in a Dock, its icon shrinks and fades away and the gap closes, as in the macOS Dock. This also works while the Dock is magnified.
- The window switcher now appears complete right away, even when you haven’t used it for a while.

## 1.3.0 (build 208)

### A 10-day free trial

- New installs get 10 days with everything working.
- When the trial ends, More Docks pauses: its Docks go away and your macOS Dock comes back just as you had it. Your Docks and settings stay saved, and buying a license brings everything back right away.
- If your trial had already started, it keeps the 14 days it began with. If it had already ended, you get 3 more days before More Docks pauses.
- On day 5, a short summary shows what More Docks did for you. It is counted on this Mac only and never sent anywhere.
- Buy More Docks… in the menu bar and in Settings now shows the full refund within 14 days.

### Fixes

- After you quit an app from a Dock, its running dot goes away as soon as the app has quit, and clicking its icon opens the app again.
- Clicking an app that is running without a window (some apps built on Electron) brings a window back, as the macOS Dock does.

## 1.2.0 (build 207)

### Minimized windows, like the macOS Dock

- A minimized window now shows its own contents in the Dock, with its app's icon in the corner. Without Screen Recording permission, a window outline stands in. The contents stay in memory and are never saved.
- With "Minimize windows into application icon" turned on in Desktop & Dock, minimized windows no longer get their own tiles.
- When More Docks hides the macOS Dock, it now keeps it on the same edge as your More Docks Dock, so windows on your main display minimize into More Docks instead of flying to the side. Your own Dock position comes back when you show the macOS Dock again or quit More Docks.

## 1.1.1 (build 206)

### Fixes

- The window switcher now brings the chosen window to the front when you switch between two windows of the same app, such as two Chrome windows.
- Closing (W), bringing (B) and sending (S) work for those windows too.
- Clicking a window preview in the Dock brings that exact window forward for apps like Chrome.

## 1.1.0 (build 205)

### New: a window switcher for each display

- Shows the windows on the display you're working on, including minimized and hidden ones. Release the shortcut to switch.
- Press ↑ or ↓ (or a display's number) to look at another display, or A to see every display as it's arranged.
- B brings a window from another display to this one, S sends it away. Both can be undone.
- Press / to search windows on all displays.
- Off until you turn it on: Settings › General › Window switcher. Use ⌥Tab, or let it replace ⌘Tab. macOS gets its own ⌘Tab back when More Docks quits.

### Also new

- Shift-click an app, or choose Bring All Windows Here, to gather its windows from other displays onto this one.

### Fixes

- An app's icon stops bouncing as soon as its window appears.

## 1.0.0 (build 204)

### Better on every display

- Clicking an app brings its window to that display reliably, including apps that take a moment to respond.
- The very bottom edge of the screen now reaches icons, names and window previews.
- Magnification keeps the icon under the pointer in place.
- Glass, spacing, open-app dots, dividers and app names look closer to the macOS Dock.
- Window previews keep each window's shape. Moving diagonally to a preview no longer switches to a neighbouring app.

### Fixes

- A hidden Dock on an external display no longer leaves a sliver of icons at the edge.
- A Dock at the top no longer takes clicks meant for the menu bar.
- Right-click menus no longer list New Window twice.
- New Finder Window works from the Finder icon.
