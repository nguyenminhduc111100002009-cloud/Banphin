name: Build APK
on:
  push:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Giải nén zip nếu có
        run: |
          Z=$(ls -1 BanPhim*.zip 2>/dev/null | sort -V | tail -n 1)
          if [ -n "$Z" ]; then
            echo "Dùng $Z"
            unzip -o "$Z"
          else
            echo "Không có zip, dùng mã nguồn trong repo"
          fi
          test -f settings.gradle || { echo "Thiếu settings.gradle"; exit 1; }
          test -d app/src/main || { echo "Thiếu app/src/main"; exit 1; }

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Tạo khóa ký nếu chưa có
        run: |
          if [ ! -f app/banphim.jks ]; then
            keytool -genkeypair -v -keystore app/banphim.jks \
              -storepass banphim123 -keypass banphim123 \
              -alias banphim -keyalg RSA -keysize 2048 -validity 10000 \
              -dname "CN=BanPhim"
          fi

      - name: Lưu khóa vào repo (chỉ khi repo riêng tư)
        if: github.event.repository.private
        run: |
          git add -f app/banphim.jks
          if ! git diff --cached --quiet; then
            git config user.name "github-actions"
            git config user.email "github-actions@users.noreply.github.com"
            git commit -m "Lưu khóa ký"
            git push
          fi

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7

      - name: Build
        run: gradle assembleDebug --no-daemon --stacktrace

      - uses: actions/upload-artifact@v4
        with:
          name: BanPhim-APK
          path: app/build/outputs/apk/debug/*.apk
