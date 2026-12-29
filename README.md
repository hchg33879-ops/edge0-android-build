# Edge0 Android APK build

Builds the Edge0 Android chat app (`edge0-infer/examples/android`) from upstream
https://github.com/Edge0-AI/Edge0 into an installable debug APK on GitHub Actions,
since the build needs a desktop toolchain (JDK 25, Android SDK 37.2, NDK 28.2, CMake 3.22.1).

Run "Build Edge0 Android APK" from the Actions tab; the APK lands in the run's artifacts
and in a release tagged `apk-debug-*`.

The APK is arm64-v8a only, minSdk 28, CPU inference only. Model weights are external:
the app reads the converted edge0-35b assets from its private `files/assets` directory.
