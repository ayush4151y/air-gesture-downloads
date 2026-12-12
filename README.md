# Air Gesture — Downloads

Control an Android phone with hand gestures in front of the front camera.
Floating pointer, pinch to click, scroll, Home/Back, volume. No root, no microphone,
fully offline. Source code is private; this repository only hosts installable builds.

## Download

Get the latest APK from the [Releases page](../../releases/latest).

## Install

1. Download `air-gesture-vX.Y.Z.apk` on the phone.
2. Allow "Install unknown apps" for the browser or file manager.
3. Open **Air Gesture**.
4. Allow **Camera** and **Notifications**.
5. Tap **Enable** next to *Gesture control* and turn on **Air Gesture control** in
   Accessibility settings.
6. Prop the phone in front of you, screen facing you, and tap **Start gesture mode**.

If Play Protect warns about an unknown developer, choose **Install anyway**
(debug-signed build).

## Gestures

| Gesture | Action |
|---|---|
| Index finger | Move the pointer |
| Pinch (thumb + index) | Click |
| Two fingers up | Scroll mode, move hand up/down |
| Open palm | Home |
| Fist | Back |
| Thumb up / down | Volume |

## Requirements

- Android 12 or newer
- Front camera
- Non-rooted phone

## Notes

- Banking apps and password fields block injected taps (Android security).
- Stop from the app or the persistent notification.
- The camera indicator stays visible while gesture mode is on.

## Changelog

### v0.2.0
- Tap now lands exactly on the visible pointer (fixed offset).
- Pointer survives brief tracking dropouts.
- One Euro smoothing for steadier movement.
- Pointer freezes 250 ms around a click; clicks snap to the nearest clickable element.

### v0.1.0
- First public build: pointer, pinch click, scroll, Home/Back, volume.
