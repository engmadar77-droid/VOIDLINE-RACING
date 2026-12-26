# VOIDLINE RACING

Mobile-first 3D arcade time-trial prototype made with Godot 4.4.1 (GDScript, Compatibility renderer).

## Current prototype
- Procedural 3D circuit and safety rails.
- Simple geometric player car and follow camera.
- Keyboard and on-screen touch controls.
- Three-lap time trial HUD, pause button and restart-ready project structure.
- No characters, ads, in-app purchases, external assets, or network permissions.

## Build an Android debug APK
The repository includes `.github/workflows/android-apk.yml`. Upload this folder to a GitHub repository, then open **Actions → Build VOIDLINE RACING APK → Run workflow**. When it completes, download the `VOIDLINE-RACING-APK` artifact. This workflow is a build setup, not a claim that an APK has already been built or tested.

Godot version: 4.4.1. Android export preset: `Android`. Package: `com.voidline.racing`.

## Important
This is an early prototype and has not yet been runtime-tested on a physical Android device. A successful cloud build and device test are still required before considering it ready for Google Play.
