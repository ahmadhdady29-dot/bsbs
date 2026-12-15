# BSBS

This repository contains a minimal Android app and a GitHub Actions workflow
that builds an APK.

Push a version tag such as `v1.0.0` to build the APK and attach it to a GitHub
Release. You can also run the **Build Android APK** workflow manually; that
uploads the APK as a workflow artifact.

The generated APK is debug-signed for testing and sideloading. It is not
configured for Google Play distribution. This Android app does not run iOS
applications.
