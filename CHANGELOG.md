# Changelog

Release notes for More Docks, newest first. The app updates itself from its menu (Check for Updates…). Downloads: https://moredocks.kitpear.com

## 1.3.11 (build 219)

### New

- With hover previews on, minimized windows are listed too. Click one to restore just that window.
- Full-screen settings now have two switches: tuck the Dock away until you move to the screen edge, or never show it. Your earlier choice is kept.

### Fixes

- In full-screen apps the Dock comes out sooner when you move the pointer to the screen edge. Just brushing the edge doesn’t bring it up.
- Fixed the Dock staying unavailable for a while after you leave full screen, and a few other cases where it might not come out.
- The Dock stutters less as it slides out, including while an app is opening. Clicking again while an app is still starting doesn’t open it twice.
- The pointer can now move across the space just above the icons without the Dock thinking it has left.
- Removed the square gray corners around the preview panel.

## 1.3.10 (build 218)

### Fixes

- The Dock now slides away and its icons shrink in one smooth motion when the pointer leaves, just like the macOS Dock. The icon’s name fades out along with it.
- Move the pointer out of the Dock along the edge of the screen and the Dock stays put. It hides once the pointer leaves the edge.

## 1.3.9 (build 217)

### New

- The Dock now uses Apple’s Liquid Glass and looks much closer to the macOS Dock. We’ve tried it on macOS 27. macOS 26 uses the same material, but we haven’t tried it there yet. macOS 14 and 15 keep the translucent look.
- On macOS 27, Calendar, Clock and Trash have a new look that fits in with the macOS Dock.
- Setup now ends with a quick try: click an app in the Dock and see its window come to the display you clicked.
- More Docks asks once whether you want to share anonymous usage statistics. They stay off unless you allow them, and never include app names, window titles or file names.

### Fixes

- The dark edges on both sides of the Dock are gone.
- Icons shrink back more smoothly when the pointer leaves the Dock.
- On small screens, a Dock at the bottom no longer covers the Allow button in System Settings. It steps aside until you’re done.
- If More Docks is forced to quit, the macOS Dock comes back, and your choice to hide it is kept for the next time More Docks opens.
- If you take the permission away while More Docks uses ⌘Tab, ⌘Tab goes back to macOS.
- During setup, the steps stay readable next to System Settings on narrow screens and return to the full page when you close System Settings.

## 1.3.8 (build 216)

### Fixes

- On macOS 27.3 and later, setup now has a page with the exact steps for allowing window control, and it stays beside System Settings while you follow them.
- If only some apps are allowed, More Docks now says so and shows how to allow all of them. It used to show “Allowed”.
- If you clicked Choose Apps for More Docks on macOS 27.3, open More Docks’ Settings and follow the steps there to allow all apps.
- A Dock no longer floats above the bottom edge after the macOS Dock is hidden.
- The first tips no longer cover the Dock.

## 1.3.7 (build 215)

### Fixes

- Fixed a launching app icon appearing near the top-left of the screen on stacked displays.
- Hidden, clipped, or collapsed Docks no longer display launch bounce overlays while tucked away.

## 1.3.6 (build 214)

### macOS 14.4 Sonoma

- More Docks now runs on macOS 14.4 Sonoma or later on Apple silicon Macs. On macOS 14 and 15, Docks use translucent material and hide the macOS 26 Liquid Glass option.

### Fixes

- Fixed right-click menus appearing empty and prevented a rounded-corner crash in small menu panels on macOS 14.
- Refreshed bottom Dock placement immediately after hiding or restoring the macOS Dock.

## 1.3.5 (build 213)

### macOS 27.3

- On macOS 27.3, allowing More Docks to work with windows shows a red warning. The welcome page now says this is expected and what to choose, and Settings › About explains each option.

### Fix

- Activity Monitor now shows More Docks instead of an old internal name.

## 1.3.4 (build 212)

### Closer to the macOS Dock

- With Glass effect set to Follow System in Dark Mode, the Dock’s edges now look like the macOS Dock’s: a soft light line along the long sides and soft ends, instead of a hard dark or bright frame.
- The Dock’s corners are rounder, matching the macOS Dock.

### Fixes

- The menu from the More Docks icon in the menu bar now opens right under the menu bar, lined up with the icon.
- If you move the pointer back to an auto-hiding Dock while it is still hiding, its glass no longer comes up short along one edge.

## 1.3.3 (build 211)

### Fix

- When you open several apps at once, every bouncing icon now stays above the Dock instead of being partly hidden behind it.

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
