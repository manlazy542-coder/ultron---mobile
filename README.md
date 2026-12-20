name: Build Ultron
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Unpack project zips (newest upload wins)
        run: |
          for f in *.zip; do echo "$(git log -1 --format=%ct -- "$f") $f"; done | sort -n | cut -d' ' -f2- | while IFS= read -r f; do echo "Unpacking $f"; unzip -q -o "$f"; done
          ls ultron-app
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Accept Android licenses
        run: yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses > /dev/null || true
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7
      - name: Build APK
        working-directory: ultron-app
        run: gradle assembleDebug -PappVersionCode=${{ github.run_number }} -PappVersionName=1.0.${{ github.run_number }} -PgithubRepo=${{ github.repository }}
      - name: Publish release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          cp ultron-app/app/build/outputs/apk/debug/app-debug.apk Ultron.apk
          gh release create v1.0.${{ github.run_number }} Ultron.apk --title "Ultron 1.0.${{ github.run_number }}" --latest
