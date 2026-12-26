name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o -q '*.zip' -d project
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Build APK
        run: |
          cd "$(dirname "$(find project -name 'settings.gradle*' | head -n 1)")"
          gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: APK
          path: project/**/*.apk
