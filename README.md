# Pulse — локальный музыкальный плеер

Kotlin + Jetpack Compose + Media3. Тёмная тема, зелёные акценты.
Экраны: Главная, Моя музыка, Поиск, Плейлисты, полноэкранный плеер, мини-плеер.

## Сборка APK через GitHub
1. Создайте пустой репозиторий на github.com.
2. Загрузите в него содержимое этой папки (или `git init && git add . && git commit -m init && git remote add origin <URL> && git push -u origin main`).
3. Вкладка **Actions → Build APK → Run workflow** (запустится и сам при push в `main`).
4. Когда сборка зелёная, откройте её и скачайте артефакт **pulse-debug-apk** → `app-debug.apk`.
5. Установите APK на телефон (разрешите установку из неизвестных источников).
