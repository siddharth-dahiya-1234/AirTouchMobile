# AIR TOUCH MOBILE

Native Android gesture-control prototype.

## Build APK

A GitHub Actions workflow builds `app-debug.apk` on pushes to `main` or manual dispatch. Open the repository Actions tab, select **Build AIR TOUCH MOBILE APK**, and download the `AIR-TOUCH-MOBILE-debug-apk` artifact from a successful run.

## Requirements and permissions

This prototype requires Android 8.0+ and explicit user approval for camera, overlay, accessibility interaction and (optionally) modify-system-settings access. An ongoing foreground notification is shown while the camera is active. Gesture actions are experimental and vary by target app/device.

## Project status

Source prototype only until the Actions build succeeds and the APK is device-tested. The drawing studio is currently in-app; drawing hand gestures are not wired through the camera stream yet.