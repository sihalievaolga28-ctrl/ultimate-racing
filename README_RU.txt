ULTIMATE RACING 3D — Android-проект

Это исходный проект Android Studio, упаковывающий игру в полноэкранное Android-приложение через WebView.
Сам APK здесь не собран: для сборки нужен Android Studio и Android SDK.

Как собрать APK:
1. Установи Android Studio на компьютер.
2. Открой в Android Studio папку UltimateRacingAndroid.
3. Дождись синхронизации Gradle и установки нужных компонентов SDK.
4. Выбери Build → Build Bundle(s) / APK(s) → Build APK(s).
5. После сборки нажми Locate в уведомлении Android Studio.
   APK обычно находится в app/build/outputs/apk/debug/app-debug.apk.

Для игры нужен интернет: Three.js загружается с CDN.
Управление и сохранения работают внутри приложения; данные сохраняются в локальном хранилище WebView.
