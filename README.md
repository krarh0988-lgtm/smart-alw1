name: Build Smart Alwa APK

on:
  push:
    paths:
      - '.github/workflows/build-apk.yml'
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract project
        run: unzip -q smartalwa-java-project-v22.zip -d buildsrc

      - name: Build APK
        run: gradle -p buildsrc/smartalwa_android_java assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Smart-Alwa-APK
          path: buildsrc/smartalwa_android_java/app/build/outputs/apk/debug/*.apk
