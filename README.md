# ReelMeter

<img src="assets/icon.png" width="112" height="112" alt="ReelMeter octopus icon">

ReelMeter helps you see how many short videos you watch and how much time you spend in your feeds. Your activity stays on your device.

## Features

- **Video count and watch time.** See your daily count and watch time. On Android, optional automatic tracking and a floating counter work in supported short-video feeds. Watch time includes pauses while a supported feed is visible.
- **History and daily goals.** Review 7- and 30-day activity, see a daily breakdown by source, and set goals for video count and watch time.
- **Manual logging on Android and iOS.** Add or undo a manual entry and start a new session while keeping your daily history.
- **Local storage.** ReelMeter requires no account and makes no network requests.

## Demo

See the [Android screenshots](#screenshots) for Home in both themes, viewing history, tracking controls, and the privacy setup. The screenshots use sample activity.

## Technology stack

- **Kotlin Multiplatform** shares app logic between Android and iOS.
- **Compose Multiplatform** shares the mobile UI.
- **Android Accessibility Service** powers optional automatic tracking in supported feeds.
- **Jetpack DataStore** keeps activity and preferences on the device.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/home-light.png" width="235" alt="ReelMeter Home in light mode"></td>
    <td align="center"><img src="assets/home-dark.png" width="235" alt="ReelMeter Home in dark mode"></td>
    <td align="center"><img src="assets/history.png" width="235" alt="ReelMeter’s seven-day activity history"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/apps.png" width="235" alt="ReelMeter per-app tracking controls"></td>
    <td align="center"><img src="assets/setup.png" width="235" alt="ReelMeter privacy and permission setup"></td>
  </tr>
</table>
