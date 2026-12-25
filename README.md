# Пиксельный Клинок: Колода Героя (Android APK Build)

## Что внутри архива
- `package.json` — зависимости Capacitor для сборки Android.
- `capacitor.config.json` — настройки приложения (`Pixel Blade`, папка `www`).
- `.github/workflows/build-android-apk.yml` — автосборка Debug APK в GitHub Actions и публикация в Releases по тегу `v*`.
- `save-manifest.json` — паспорт текущей версии проекта.
- `www/index.html` — заглушка, которую нужно заменить вашим сохранённым `index.html` из Preview.

## Как собрать APK
1. Замените `www/index.html` на ваш актуальный файл игры.
2. Загрузите содержимое архива в репозиторий на GitHub (включая скрытую папку `.github/`).
3. Откройте вкладку **Actions** → **Build Android Debug APK** → **Run workflow**.
4. Скачайте готовый APK из раздела **Artifacts**.
