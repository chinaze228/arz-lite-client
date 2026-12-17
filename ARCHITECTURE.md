# ARZ Lite — Architecture & PR #2 Integration Plan

## 1. Базовая архитектура (PR #1)

Репозиторий `arz-lite-client` построен на базе `kuzia15/SAMP-Mobile` (ветка `GTA-2.10`, коммит `c67c8bdfbc95840ec2d016c456a1a978bdef8fbf`) под лицензией `GPL-3.0`.

### Зафиксированный тулчейн и параметры сборки

Значения взяты напрямую из `build.gradle`, `app/build.gradle`, `gradle/wrapper/gradle-wrapper.properties` и `app/src/main/cpp/`:

- **Gradle Wrapper**: `8.9` (`gradle-8.9-bin.zip`)
- **Android Gradle Plugin (AGP)**: `8.2.1`
- **JDK**: `17` (требование AGP 8.2.1; `sourceCompatibility` и `targetCompatibility` = `JavaVersion.VERSION_1_8`)
- **Android SDK**: `compileSdk 34`, `targetSdk 34`, `minSdk 26`
- **NDK**: `26.2.11394342`
- **CMake**: в проекте `cmake_minimum_required(VERSION 3.12)` (`app/src/main/cpp/CMakeLists.txt`), `CMAKE_CXX_STANDARD 20` (`app/src/main/cpp/samp/CMakeLists.txt`); в CI используется SDK CMake `3.22.1`
- **Prefab**: `buildFeatures { prefab true }` для `com.bytedance.android:shadowhook:1.0.9` (`find_package(shadowhook REQUIRED CONFIG)`)
- **Целевые ABI**: `armeabi-v7a`, `arm64-v8a` (`ndk.abiFilters`)

### Брендинг и принятые допущения в PR #1

1. **Разделение `applicationId` и `namespace`**:
   - `applicationId` изменён на `com.arzlite.client`, имя приложения (`@string/app_name` и `rootProject.name`) — `ARZ Lite`.
   - `namespace` в `app/build.gradle` оставлен `com.samp.mobile`, а пакеты Java-классов (`com.samp.mobile.*`) сохранены без переименования, чтобы не ломать существующие JNI-сигнатуры (`Java_com_samp_mobile_game_SAMP_*`, `Java_com_samp_mobile_game_ui_dialog_DialogManager_*`).
   - Из `app/src/main/AndroidManifest.xml` убран устаревший атрибут `package="com.samp.mobile"`, так как AGP 8.x требует задавать namespace только в `build.gradle`.
2. **Подпись debug-сборки**:
   - В upstream `app/build.gradle` использовался `../../keys/new.jks`, отсутствующий в репозитории. Для `debug` включена стандартная отладочная подпись Android SDK, а `signingConfigs.release` применяется только при наличии файла `../../keys/new.jks`.
3. **Firebase / `google-services.json`**:
   - В `app/google-services.json` прописана заглушка под `com.arzlite.client`, чтобы проходила сборка с плагинами `com.google.gms.google-services` и `com.google.firebase.crashlytics` без отправки телеметрии в чужой проект.
4. **Чистота репозитория и prebuilt-бинарники**:
   - Предсобранные артефакты `app/release/` (`app-release.aab`, `launcher.apk`) и директория `.safedk/` не переносились в репозиторий.
   - Игровой кэш и проприетарные ассеты GTA: SA не добавляются в репозиторий.
   - В `app/src/main/jniLibs/` сохранены библиотеки базового клиента из `kuzia15/SAMP-Mobile` (включая upstream `libmonetloader.so` / `libluajit-5.1.so`), но исходники `MonetLoaderOSS` 3.8.0 в PR #1 не вшиваются.
5. **Известные особенности upstream, требующие доработки после PR #1**:
   - В `README.md` upstream указан путь кэша `/storage/emulated/0/GTA/`, однако `WarMedia.GetGameBaseDirectory()` (`app/src/main/java/com/wardrumstudios/utils/WarMedia.java`) и фрагменты лаунчера сейчас обращаются к `getExternalFilesDir(null)` (`/storage/emulated/0/Android/data/com.arzlite.client/files/`). Унификация пути кэша под `/storage/emulated/0/GTA/` (с учётом разрешений Scoped Storage на Android 11+) — отдельная задача.
   - В `SplashActivity.java` присутствует вызов `SignatureChecker.isSignatureValid(this, getPackageName())` с захардкоженным SHA-256 отпечатка ключа upstream (при этом `LAUNCHER`-активити в `AndroidManifest.xml` является `com.samp.mobile.game.SAMP`).

---

## 2. План интеграции `xefinity/MonetLoaderOSS` 3.8.0 (PR #2)

Источник: `https://github.com/xefinity/MonetLoaderOSS` (версия `3.8.0`).

### 2.1. Как собирается `libmonetloader.so`

По `CMakeLists.txt` репозитория `xefinity/MonetLoaderOSS`:

- **Подключение в проект**: исходники `MonetLoaderOSS` подключаются как подпроект (например, `third_party/monetloader` через git submodule или subtree) и добавляются в `app/src/main/cpp/CMakeLists.txt` через `add_subdirectory(...)` (перед этим нужно удалить prebuilt `app/src/main/jniLibs/{armeabi-v7a,arm64-v8a}/libmonetloader.so` из upstream, чтобы избежать конфликта дублирующихся `.so` при упаковке APK).
- **Требования CMake и компилятора**:
  - `cmake_minimum_required(VERSION 3.21.0)` (удовлетворяется SDK CMake `3.22.1` в нашем CI).
  - `CMAKE_CXX_STANDARD 20`.
  - Флаги компиляции из `MonetLoaderOSS`: `-ffunction-sections -fdata-sections -fno-rtti -fexceptions`, а для `armeabi-v7a` дополнительно `-mfloat-abi=softfp`.
- **Внутренние зависимости (`MonetLoaderOSS/lib/`)**:
  - `spdlog` (`add_subdirectory(lib/spdlog)`, линкуется `spdlog::spdlog`).
  - `libressl` (`LIBRESSL_APPS=OFF`, `LIBRESSL_TESTS=OFF`, `add_subdirectory(lib/libressl)`, линкуются `crypto`, `ssl`, `tls`).
  - Прочие библиотеки из `lib/CMakeLists.txt`: `imgui`, `imgui_fonts`, `raknet`, `rapidjson`, `sol`, `stb_image`, `bass.h`, `encoding.h`, `utf8.h`.
- **Макросы конфигурации сборки**:
  - `SAMP_MODE=1` (SA-MP опционален) или `SAMP_MODE=2` (SA-MP обязателен — для ARZ Lite целесообразен `1` или `2`).
  - `NEW_INPUT_SYSTEM=1`
  - `PROJECT_VERSION*`, `PROJECT_BUILD_TIMESTAMP`.

### 2.2. Откуда берутся `lib/lua/bin` и стандартные библиотеки `dist/`

1. **Бинарники LuaJIT (`lib/lua/bin`)**:
   - В `MonetLoaderOSS` предсобранные бинарники LuaJIT 2.1 находятся в:
     - `lib/lua/bin/${ANDROID_ABI}/shared_debug/libluajit-5.1.so` (для `Debug`)
     - `lib/lua/bin/${ANDROID_ABI}/shared_release/libluajit-5.1.so` (для `Release`)
     - (также доступны `static_debug` / `static_release` с `libluajit-5.1.a` при `LUAJIT_SHARED OFF`).
   - При `LUAJIT_SHARED ON` (значение по умолчанию в `MonetLoaderOSS/CMakeLists.txt`) в APK должен попадать соответствующий `libluajit-5.1.so` для каждого ABI (`armeabi-v7a` и `arm64-v8a`), заменяя prebuilt-версию из upstream.
2. **Стандартные Lua-библиотеки (`dist/`)**:
   - В `MonetLoaderOSS/dist/lib/` лежат стандартные модули и зависимости скриптов: `MoonMonet`, `SAMemory`, `mimgui`, `samp`, `socket`, `ssl`, `copas`, `cjson`, `monetloader.lua`, `moonloader.lua`, `monethook.lua`, `sampfuncs.lua`, `requests.lua`, `inicfg.lua`, `jsoncfg.lua`, `memory.lua`, `fAwesome6.lua`, `fAwesome6_solid.lua` и др.
   - В PR #2 содержимое `dist/` следует упаковать в `app/src/main/assets/monetloader/` и при первом запуске клиента (или при активации переключателя `MLOADER`) копировать в рабочую директорию скриптов во внешнем хранилище (`.../monetloader/lib/`), не затирая пользовательские скрипты.

### 2.3. Точное место и порядок загрузки `libmonetloader.so`

Текущая точка загрузки находится в `app/src/main/java/com/samp/mobile/game/GTASA.java`:

1. **`static {}` блок класса `GTASA`** (строки 22–39):
   - `ShadowHook.init(new ShadowHook.ConfigBuilder().setMode(ShadowHook.Mode.UNIQUE).build());`
   - `System.loadLibrary("ImmEmulatorJ");` (опционально, в `try/catch`)
   - `System.loadLibrary("GTASA");`
   - `System.loadLibrary("bass");`
   - `System.loadLibrary("samp");`
2. **`GTASA.onCreate(Bundle)`** (строки 101–109):
   - Сначала вызывается `super.onCreate(bundle);` (`WarMedia` -> `NvEventQueueActivity`, инициализирует `STORAGE_ROOT` и запускает нативный `init(false)`).
   - Затем, если включён флаг `SharedPreferenceCore().getBoolean(this, "MLOADER")`, вызывается `System.loadLibrary("monetloader");`.

**Почему порядок критичен**:
В `MonetLoaderOSS/cpp/main.cpp` функция `JNI_OnLoad` вызывает `do_preinit()`, где `check_libs_loaded()` проверяет наличие `libGTASA.so` и `libsamp.so` в памяти через `dlopen(..., RTLD_LAZY | RTLD_NOLOAD)`. При загрузке `monetloader` в `GTASA.onCreate()` (строго **после** `libGTASA.so`, `libbass.so` и `libsamp.so`, и с загруженным `libluajit-5.1.so` при `LUAJIT_SHARED ON`) `MonetLoaderOSS` сразу находит адреса обеих библиотек без бесконечного ожидания в `init_thread()`.
Дополнительно в PR #2 стоит проверить, не конфликтует ли момент вызова `do_init()` в `onCreate` (после `super.onCreate`, когда `NvEventQueueActivity` уже запустил поток `DoResumeEvent`) с установкой хуков на `AND_TouchEvent` / `NvEventInsertNewest`.

### 2.4. Потенциальные конфликты хуков (`ShadowHook` vs `MonetHook`)

В проекте одновременно оказываются два движка нативных хуков:

1. **`ShadowHook 1.0.9`** (используется в `libsamp.so` через `CHook` в `app/src/main/cpp/samp/vendor/armhook/patch.h`):
   - `CHook::InlineHook(...)` -> `shadowhook_hook_func_addr(...)`
   - `CHook::Redirect(...)` -> прямая перезапись пролога (`ARM`/`Thumb`/`ARM64` jump)
   - `CHook::InstallPLT(...)` -> подмена записей GOT/PLT
   - В `hooks.cpp` ставятся хуки на `_Z14AND_TouchEventiiii`, `_Z10NvUtilInitv`, `_Z7NvFOpenPKcS0_bb`, `_Z11OS_FileReadPvS_i`, `_Z32_rxOpenGLDefaultAllInOneRenderCBP10RwResEntryPvhj` и др.
2. **`MonetHook`** (`MonetLoaderOSS/cpp/hook/monethook.{h,cpp}`, `backend32`, `backend64`):
   - Используется в `libmonetloader.so` (`cpp/main.cpp`, `cpp/game/rakhook.cpp`, `cpp/gui/render.cpp`) для `monethook::hook` (inline) и `monethook::plt_hook` (PLT).
   - Цели в `libGTASA.so` и `libsamp.so`: `AND_TouchEvent` (PLT), `NvEventInsertNewest` (inline при `use_samp_touch_workaround = true`), `CRunningScript::Process` (inline), `CWorld::Add` / `CWorld::Remove` (PLT), `eglSwapBuffers`, функции RakNet (`ReceiveIgnoreRPC`, конструктор `CNetGame`).

**Риски и способы разрешения в PR #2**:
- **Двойной inline-хук одной функции**: если и `ShadowHook`, и `MonetHook` пропатчат пролог одной и той же функции, второй движок прочитает уже перезаписанный бранч вместо оригинальной инструкции, что приведёт к повреждению трамплина или вылету (особенно на `armeabi-v7a` с Thumb-2 и выравниванием).
- **Перехват касаний (`AND_TouchEvent` / `NvEventInsertNewest`)**: в `hooks.cpp:1881` `libsamp.so` ставит `CHook::InlineHook("_Z14AND_TouchEventiiii", ...)`. При `use_samp_touch_workaround = true` `MonetLoaderOSS` переходит с `AND_TouchEvent` на `NvEventInsertNewest` в `libGTASA.so` (не пересекаясь с `AND_TouchEvent`), но смещение `nveventinsertnewest_offset` в `compat/profile.json` зависит от конкретной сборки `libGTASA.so`.
- **Профиль совместимости `compat/profile.json`**: паттерны `receiveignorerpc_pattern`, `cnetgame_ctor_pattern` и смещение `rakclientinterface_netgame_offset` должны быть пересняты именно для собранного из нашего исходного кода `libsamp.so` отдельно для `armeabi-v7a` и `arm64-v8a` (либо заменены экспортом/резолвом по символам `libsamp.so`, так как `libsamp.so` собирается с `-fvisibility=hidden`, нужно явно экспортировать нужные символы или обновить паттерны).
- **Обработчики сигналов**: `main.cpp` в `libsamp.so` регистрирует `sigaction` для `SIGSEGV`, `SIGABRT`, `SIGFPE`, `SIGBUS` — нужно убедиться, что `libmonetloader.so` не перетирает цепочку вызова `act_old`.

### 2.5. Пути `Android/media/<applicationId>/monetloader/` для Android 11+

В `MonetLoaderOSS/cpp/file_manager.cpp`:
```cpp
public_external_storage = std::filesystem::path { andutils::jni::get_external_media() };
```
На Android 11+ (API 30+, Scoped Storage) `getExternalMediaDirs()` предоставляет приложению публично доступную (через проводник без `MANAGE_EXTERNAL_STORAGE`) директорию:
`/storage/emulated/0/Android/media/com.arzlite.client/monetloader/`

Ожидаемая структура:
- `/storage/emulated/0/Android/media/com.arzlite.client/monetloader/` — `.lua` / `.luac` скрипты
- `/storage/emulated/0/Android/media/com.arzlite.client/monetloader/lib/` — библиотеки из `dist/lib`
- `/storage/emulated/0/Android/media/com.arzlite.client/monetloader/config/` — конфиги скриптов
- `/storage/emulated/0/Android/media/com.arzlite.client/monetloader/compat/profile.json` — профиль совместимости

**Что необходимо исправить в Java-коде лаунчера в PR #2**:
- `FavouriteServerInformationFragment.java` (строка 147): сейчас захардкожено `Environment.getExternalStorageDirectory() + "/Android/media/com.samp.mobile"`. Нужно заменить на `getExternalMediaDirs()[0]` (или `"/Android/media/" + context.getPackageName()`) и гарантировать создание родительских директорий (`file4.getParentFile().mkdirs()`). Также в строке 154 опечатка upstream: `file.createNewFile()` вместо `file4.createNewFile()`.
- `ServerInformationFragment.java` (строка 110): сейчас используется `activity.getExternalMediaDirs() + "/monetloader/compat/profile.json"`, где `getExternalMediaDirs()` возвращает `File[]`, из-за чего путь превращается в некорректную строку вида `[Ljava.io.File;@...`. Нужно брать `activity.getExternalMediaDirs()[0].getAbsolutePath()` и вынести генерацию `profile.json` в единый helper-класс.
