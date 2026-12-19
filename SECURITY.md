name: APK StadeLive HD
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o StadeLiveHD_Android_v1.9.zip
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: android-actions/setup-android@v3
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.7' }
      - run: gradle assembleRelease --no-daemon
        working-directory: StadeLiveHD_Android
      - run: cp StadeLiveHD_Android/app/build/outputs/apk/release/app-release.apk StadeLiveHD_v1.9.apk
      - uses: actions/upload-artifact@v4
        with: { name: StadeLiveHD-APK, path: StadeLiveHD_v1.9.apk }
