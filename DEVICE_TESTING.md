# Android device testing

The Android build needs verification on physical hardware. No device results have been recorded here yet.

## Test procedure

1. Build and install the Android app using the instructions in [ANDROID.md](ANDROID.md).
2. Open a DRM-free video you own and load a manifest with manually verified timestamps.
3. Check a permitted skip, a blur, a mixed span, and a violence-only span. Confirm the last remains visible and playback resumes at the expected time.
4. Seek backward and forward, rotate the device, and repeat near the start and end of the video.
5. Record the device model, Android version, app commit, manifest version, result and any timing differences.

## Timestamp samples

Use a short video you own or have permission to use. Record the start and end times by watching it, then mark the entries as verified. Include the video duration and identify the exact edition. Do not mark generated timestamps as verified until someone has checked them.

| Device | Android version | Build | Result |
| --- | --- | --- | --- |
| Pending | Pending | Pending | Not yet tested |

