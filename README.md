# Air Gesture — Downloads

Control an Android phone with hand gestures in front of the front camera.
Floating pointer, pinch tap, index+middle hold/drag, palm-orientation scroll, Back/Home/
recenter, two-hand zoom and volume. No root, no microphone, fully offline.
Source code is private; this repository only hosts installable builds.

## Download

Get the latest APK from the [Releases page](../../releases/latest).

All versions stay available on the [Releases page](../../releases) — pick any tag:

| Version | APK | Notes |
|---|---|---|
| v0.3.3 | `air-gesture-v0.3.3.apk` | New one-hand gesture map, gated two-hand zoom/volume |
| v0.3.2 | `air-gesture-v0.3.2.apk` | Stop-crash fix, offline build (no Internet permission) |
| v0.3.1 | `air-gesture-v0.3.1.apk` | Pinch click fix |
| v0.3.0 | `air-gesture-v0.3.0.apk` | Gesture map with two-hand zoom/volume |
| v0.2.0 | `air-gesture-v0.2.0.apk` | Pointer/smoothing fixes |

Every build is signed with the same key, so any version installs over any older one.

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

One hand at a time (the hand on the right side of the screen is the pointer hand):

| Gesture | Action |
|---|---|
| Index finger | Move the pointer |
| Pinch (thumb + index) | Tap at the pointer |
| Index + middle finger | Press and hold; move to drag, drop the middle finger to lift |
| Pinky finger | Back |
| Pinky + ring finger | Home |
| Fist | Recenter the pointer |
| Palm facing the camera | Scroll down |
| Back of the hand facing the camera | Scroll up |

Scroll speed follows how open the hand is: closed hand = no scroll, half open = one
step, fully open = fast scroll. Both palm sides scroll.

Two hands work only after the left hand is **deliberately brought closer to the camera**
(it must look bigger than the right hand). A left hand just sitting in view is ignored,
so the pointer keeps working normally.

| Gesture | Action |
|---|---|
| Left index finger up (left hand brought forward) | Zoom mode |
| Both hands pinch, move hands apart / together | Zoom in / out |
| Lower the left hand | Back to the pointer |
| Left fist + thumb up / down (left hand brought forward) | Volume up / down |

## Requirements

- Android 12 or newer
- Front camera
- Non-rooted phone

## Notes

- Banking apps and password fields block injected taps (Android security).
- Stop from the app or the persistent notification.
- The camera indicator stays visible while gesture mode is on.
- The app has no Internet permission; everything runs offline on the phone.

## Changelog

### v0.3.3
- New one-hand gesture map: pinch is a tap; index + middle is press-and-hold/drag.
- Scroll is now palm orientation: palm to the camera scrolls down, back of the hand
  scrolls up. Speed follows how open the hand is (closed = no scroll, full palm = fast).
- Pinky = Back, pinky + ring = Home.
- Two-hand zoom and volume are back, but only switch on when the left hand is
  deliberately brought closer to the camera. A left hand that just happens to be in the
  frame no longer disturbs the pointer.

### v0.3.2
- Fixed a crash when stopping gesture mode (the app used to close down mid-frame).
- Camera and tracking errors are now reported instead of failing silently; if the GPU
  tracking delegate dies, the app keeps working on the CPU.
- Camera frames are released as soon as they are processed, so long sessions stay smooth.
- The Start button is no longer stuck disabled after accessibility is switched on.
- The app no longer asks for Internet access — it is fully offline.

### v0.3.1
- Fixed pinch not clicking: a relaxed fist now ends the pinch and lifts the finger.
- Taps no longer drift: the pointer holds still for 250 ms after the pinch starts.
- Tap vs drag rebuilt: small hand wobble no longer cancels a click.
- Safety: a stuck pinch lifts the finger after 12 seconds.

### v0.3.0
- New gesture map: quick pinch = tap; pinch-hold = long press; pinch-hold + move = drag.
- Pinky = Home, palm = Back, fist = recenter the pointer.
- Thumb up/down = scroll; add index for smooth scroll; add middle for fast scroll.
- Two-hand zoom: raise the left index, then pinch with both hands and move apart/together.
- Two-hand volume: left fist + thumb up/down (single-hand volume removed).
- Real continuous touches for pinch, so native long-press and drag work.

### v0.2.0
- Tap now lands exactly on the visible pointer (fixed offset).
- Pointer survives brief tracking dropouts.
- One Euro smoothing for steadier movement.
- Pointer freezes 250 ms around a click; clicks snap to the nearest clickable element.

### v0.1.0
- First public build: pointer, pinch click, scroll, Home/Back, volume.
