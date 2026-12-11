# Duel Realm: збірка APK (Capacitor)

Потрібно: Node.js 18+, Android Studio (з Android SDK), JDK 17.

1. У папці проєкту: `npm install`
2. `npm run setup`   (створює папку android/ і копіює гру)
3. Відкрий `android/app/src/main/AndroidManifest.xml`, у тегу <activity ...> додай:
   `android:screenOrientation="portrait"`
4. `npm run open` (відкриє Android Studio) -> Build -> Build Bundle(s)/APK(s) -> Build APK(s).
   APK буде в `android/app/build/outputs/apk/debug/app-debug.apk`.
5. Скопіюй APK на телефон і встанови (дозволь встановлення з невідомих джерел).

Через командний рядок: `cd android && ./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).

Гра лежить у `www/index.html`. Після її змін виконай `npm run sync`.
Працює офлайн, інтернет не потрібен.
