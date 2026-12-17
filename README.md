# ARZ Lite

Чистая базовая сборка Android SA:MP-клиента **ARZ Lite** (`com.arzlite.client`) на основе [kuzia15/SAMP-Mobile](https://github.com/kuzia15/SAMP-Mobile) (ветка `GTA-2.10`).

> **Статус проекта:** PR #1 — базовая сборка клиента и автоматический CI/CD (`assembleDebug`) в GitHub Actions.  
> Интеграция `MonetLoaderOSS 3.8.0` из исходников запланирована на **PR #2** (подробный план см. в [ARCHITECTURE.md](ARCHITECTURE.md)).

## Особенности базы

- Поддержка архитектур **ARM32 (`armeabi-v7a`)** и **ARM64 (`arm64-v8a`)**.
- Хуки на базе **ShadowHook** (`com.bytedance.android:shadowhook:1.0.9`).
- Отдельный `applicationId`: `com.arzlite.client` (не конфликтует с установленными пакетами `com.samp.mobile` и другими лаунчерами).
- Автоматическая облачная сборка debug-APK в GitHub Actions без необходимости локального Android SDK/NDK.

## Скачивание APK

Готовые debug-APK собираются автоматически при каждом коммите и Pull Request в ветке workflow:
- Перейдите во вкладку [**GitHub Actions → Build Debug APK**](https://github.com/chinaze228/arz-lite-client/actions/workflows/build-apk.yml).
- Откройте последний успешный запуск (`✓`) и скачайте артефакт `arz-lite-debug-apk-...` в разделе **Artifacts**.

## Установка и игровой кэш

В репозиторий **не включены** игровой кэш и проприетарные файлы GTA: San Andreas.

1. Скачайте и установите debug-APK из раздела **Actions**.
2. Подготовьте собственный лицензионный кэш GTA: San Andreas для Android (архитектуры ARM32/ARM64, текстуры DXT) и разместите его в целевой директории кэша:
   ```text
   /storage/emulated/0/GTA/
   ```
   *(Примечание: в унаследованном коде лаунчера из `kuzia15/SAMP-Mobile` часть проверок также обращается к `Android/data/com.arzlite.client/files/`; см. подробности и план унификации в [ARCHITECTURE.md](ARCHITECTURE.md)).*
3. Запустите **ARZ Lite** и выдайте необходимые разрешения на доступ к хранилищу и микрофону.

## Сборка в CI

Параметры тулчейна:
- JDK 17, Gradle `8.9`, Android Gradle Plugin `8.2.1`
- `compileSdk 34`, `targetSdk 34`, `minSdk 26`
- NDK `26.2.11394342`, CMake `3.22.1`
- Команда сборки: `./gradlew :app:assembleDebug`

## Атрибуция и правовой дисклеймер

- **Базовый код**: основано на [kuzia15/SAMP-Mobile](https://github.com/kuzia15/SAMP-Mobile) (ветка `GTA-2.10`).
- **Лицензия**: распространяется под лицензией **GNU General Public License v3.0** (см. [LICENSE](LICENSE)).
- **Проприетарные ассеты**: данный репозиторий содержит только исходный код клиента/лаунчера и конфигурацию сборки; оригинальные ресурсы, кэш и данные *Grand Theft Auto: San Andreas* не распространяются и должны предоставляться пользователем самостоятельно.
- **Торговые марки и серверы**: *Grand Theft Auto*, *Grand Theft Auto: San Andreas* и *SA-MP* являются товарными знаками их соответствующих правообладателей. Проект **ARZ Lite** является независимой открытой разработкой, не аффилирован и не поддерживается Rockstar Games, Take-Two Interactive, командой SA-MP или администрацией официальных игровых серверов.
