# CrimTube — технический отчёт для Codex

Дата: 23.12.2026  
Репозиторий: `https://github.com/Artem777g/CrimTube`  
Последний коммит с кодом на момент составления: `1c732cd` («Silence client disconnect tracebacks»); сам отчёт добавлен следующим коммитом.  
Рабочая папка на текущем ПК: `C:\Users\Artem\OneDrive\Документы\deepseek-harness\default-workspace`

Этот документ — входная точка для нового агента. Он описывает фактическое
состояние проекта, решения и границы, которые нельзя нарушать. Сначала
прочитай его целиком, затем `CrimTube/README.md`, `CrimTube/AI_HANDOFF_PROMPT.md`,
`CrimTube/SERVER_HANDOFF_PROMPT.md` и `git log`.

---

## 1. Что такое CrimTube

CrimTube — YouTube-клиент для старых устройств, который работает через
публичные API-инстансы Invidious, Piped, yt2009 и YtApiLegacy. Официального
YouTube API и Google Play нет. Проект сознательно поддерживает очень старые
Android-устройства и Windows 10 Mobile, поэтому использует устаревший
инструментарий и не может просто перейти на современные библиотеки.

В проекте сейчас **два Android-приложения** с разными package ID, а также
UWP-приложение, iOS-приложение и локальный mux-сервер:

| Компонент | Package / identity | Версия | Состояние |
| --- | --- | --- | --- |
| CrimTube (legacy Android) | `io.github.gohoski.notpipe` | 0.3.1, versionCode **49** | legacy-интерфейс, launcher `MainActivity`; установлен на старом планшете |
| CrimTube Modern | `io.github.gohoski.notpipe.modern` | 0.5.0, versionCode **22** | отдельное приложение, современный тёмный UI; опубликовано в `v0.5.0-modern` |
| CrimTube UWP | `CrimTube.UWP`, ARM | 0.5.0.0 | APPX собран, на HP Elite x3 **не установлен** |
| CrimTube iOS | iOS 15+, AltStore | 0.1.7 (build 8) | исходники готовы; IPA **не собран** |
| Сервер | Python + ffmpeg, порт 8765 | — | работает локально/LAN; внешний доступ не настроен |

Важно: **CrimTube Modern — не ветка/режим внутри старого приложения, а
отдельный APK с отдельным package ID**. Он ставится рядом со старым и имеет
свои настройки, историю, загрузки и провайдеры.

---

## 2. Структура репозитория

```
CrimTube/
  android/                 исходники старого Android (legacy + TV)
  modern/                  исходники CrimTube Modern (отдельный package)
  uwp/                     UWP-клиент + uwp/server (Python-сервер)
  ios/                     SwiftUI-проект (XcodeGen)
  server/                  связанные серверные материалы
  update/latest.json       шаблон манифеста автообновления
  docs/                    иконки и скриншоты
  dist/                    готовые APK/APPX/IPA (gitignored)
  README.md                описание (частично устарело — см. §8)
  RELEASE_NOTES.md         старый релиз 0.4.7
  RELEASE_NOTES_MODERN.md  описание modern-релиза
  AI_HANDOFF_PROMPT.md     прежний общий handoff (до modern split)
  SERVER_HANDOFF_PROMPT.md инструкция для агента на ноутбуке с сервером
  CODEX_TECHNICAL_REPORT.md этот отчёт
```

Вне Git-репозитория, но рядом в workspace:

```
notPipe-main/              рабочая копия Android legacy
CrimTube-UWP/              рабочая копия UWP + сервер + AppPackages
CrimTubeModern/            рабочая копия modern
CrimTubeServer/            развёрнутый portable-сервер на текущем ПК
CrimTube-0.3.1-debug.apk   локальный legacy APK (vc49)
CrimTubeModern-0.5.0.apk   локальный modern APK (vc22)
CrimTube-TV-0.3.1.apk      копия legacy APK для TV
notpipe-debug.keystore     ключ подписи (не коммитить)
```

Правило синхронизации: `CrimTube/android` и `CrimTube/modern` — то, что
лежит в GitHub; `notPipe-main` и `CrimTubeModern` — рабочие копии. После
правок в рабочей копии файлы копируются в репозиторий и коммитятся. На
момент отчёта ключевые файлы совпадают, но проверяй `git status` и хеши.

---

## 3. Хронология разработки и принятые решения

1. **Наследие notPipe.** Проект вырос из `notPipe` (Gleb/gohoski) — клиента
   для Android 1.5+. Сохранены Java 1.5-совместимый синтаксис, minSdk 3,
   compile/target SDK 25, Gradle 3.3/AGP 2.3.2. Это не случайность: новые
   языковые конструкции и AndroidX сломают сборку/старые устройства.
2. **Форк и бренд CrimTube.** Package `io.github.gohoski.notpipe` сохранён,
   чтобы обновления вставали поверх старых установок. Менялись только
   отображаемое имя/иконка.
3. **API-слой с перебором инстансов.** Вместо одного YouTube API —
   `Manager` с несколькими реализациями (`Invidious`, `Piped`, `Yt2009`,
   `YtApiLegacy`, `Conversion`). Он выбирает инстанс по возможностям,
   ведёт статистику задержек/ошибок, умеет fallback. Это ключевая
   архитектурная ценность и одновременно источник нестабильности: публичные
   инстансы ломаются и отдают разные форматы.
4. **Загрузки, история, подписки, «Позже», продолжение просмотра.**
   Реализованы в legacy и частично перенесены в modern/iOS.
5. **TV-режим.** `TvMainActivity` с `LEANBACK_LAUNCHER`, баннером, сеткой
   4 колонки, D-pad-фокусом и TV-поиском. Второстепенные экраны и плеер до
   сих пор используют телефонные layout'ы.
6. **Помощь и отчёты о падениях.** `CrashHandler` → `CrashActivity`,
   `CrashReporter`/`POST /report`, поля report URL в настройках.
7. **Сервер.** Python 3.12 stdlib + ffmpeg: `/mux` (склейка H.264/AAC),
   `/live` (fMP4), `/update`, `/report`, `/dub` (субтитры → перевод → TTS).
8. **UWP 0.5.0.** ARM-сборка с mux-сервером и автообновлением. Собрана, но
   не установлена из-за offline-телефона.
9. **iOS 0.1.7.** SwiftUI, только AltStore/бесплатная подпись. Mux-сервер
   даёт 480/720/1080; без него Invidious отдаёт только 360p.
10. **Modern UI.** Сначала modern-экран был внутри legacy package, затем
    выделен в отдельное приложение (`9910d63`). После релиза
    `v0.5.0-modern` продолжена доводка: TextureView-плеер, выбор инстанса,
    комментарии через перебор инстансов, пинг, адаптивная сетка.
11. **Сервер на другом ноутбуке.** 02.12.2026 другой агент развернул
    `C:\CrimTubeServer`, нашёл и исправил `NameError` в `_serve_live`
    (`content_type`), проверил `/mux` и `/live`. Внешний доступ остался
    нерабочим: нужен проброс порта и проверка CGNAT.

---

## 4. Архитектура Android

### 4.1. Общий слой (обе версии)

- `NotPipe` (Application): инициализация `CrashHandler`, `ConfigManager`,
  `ensureInstancesConfigured()`, `Manager.init()`, `SSLDisabler`.
  Порядок важен: `Manager` зависит от `ConfigManager`.
- `config/Config` и `ConfigManager`: `SharedPreferences`; списки инстансов
  (Invidious, yt2009, Piped, YtApiLegacy), качество, скорость, внешний
  плеер, потоковое воспроизведение, конвертация/кодек, асинхронный URI,
  полноэкранный ландшафт, URL/частота обновления инстансов.
- `api/Manager`: singleton; хранит списки metadata/video/HQ/channel/audio/
  conversion-инстансов, выбирает по capability, ротирует и ранжирует по
  `InstanceStats`. `Manager.InstanceInfo` — host/name/baseUrl/возможности.
  `Manager.getCommentsFromAny(id)` перебирает все metadata-инстансы и
  возвращает первый непустой список комментариев.
- `api/Invidious`, `Piped`, `Yt2009`, `YtApiLegacy`: реализации
  `Metadata`, `VideoStream`, `ChannelApi`. Invidious — REST + adaptive
  formats + comments; Piped — streams/comments; yt2009 — качество через
  `/get_480`, `/get_720`, `/get_1080`; YtApiLegacy — legacy endpoints.
- `VideoCache`, `StreamResolver` + `ManagerStreamProvider`,
  `PlaybackPolicy`, `PlayerController`, `PlaybackPositionsStore`,
  `PlaybackSpeed`, `HistoryStore`, `WatchLaterStore`, `SubscriptionsStore`.
- `DownloadService`, `DownloadsProvider`, `DownloadsStore`, `DownloadLauncher`:
  фоновая очередь, `.part`, повторы, уведомления, content:// на API 7+.
- `CrashHandler`, `CrashActivity`, `UpdateProvider`, `UpdateChecker`.
- `SSLDisabler` отключает проверку сертификатов ради старых устройств;
  это осознанный компромисс, не «улучшение» безопасности.

### 4.2. Legacy Android (package `io.github.gohoski.notpipe`)

- Точка входа: `MainActivity` (LAUNCHER), `TvMainActivity` (LEANBACK_LAUNCHER),
  `TvSearchActivity`.
- Основные экраны: `MainActivity`, `ChannelActivity`, `VideoActivity`,
  `DownloadsActivity`, `SubscriptionsActivity`, `WatchLaterActivity`,
  `HistoryActivity`, `SettingsActivity`, `InstancesActivity`, `HelpActivity`,
  `CrashActivity`.
- `VideoActivity` — большой legacy-плеер (≈2500 строк): `VideoView`/
  `AspectRatioVideoView`, Android 4.x фиксы, загрузка метаданных, related,
  comments, выбор инстанса (`playback_info`), качество, скорость,
  скачивание, fullscreen split-layout для планшетов, resume, история.
- Версия 0.3.1, versionCode 49. Отображаемая версия намеренно остаётся
  `0.3.1`; **versionCode увеличивается при каждой сборке**.
- В manifest legacy всё ещё присутствуют modern-активности (без launcher
  intent-filter, `exported=false`): это остаток эксперимента. Launcher —
  только `MainActivity`. Не путать с modern-приложением.
- 4.2.2 не умеет GitHub TLS 1.2/SNI, поэтому автообновление legacy идёт
  через HTTP-сервер: `http://<server>:8765/update/android.json` и APK с
  сервера, а не через GitHub raw.

### 4.3. CrimTube Modern (package `io.github.gohoski.notpipe.modern`)

- Отдельный APK, собственный `ModernTheme` (тёмный, без ActionBar), без
  AndroidX/Compose. `minSdkVersion 3` унаследован, target 25; фактически
  рассчитан на новые Android (проверялось на Android 12).
- `ModernMainActivity`: поиск сверху, чипы «Подписки / История / Смотреть
  позже», адаптивная сетка `GridView` (`auto_fit`, `columnWidth=220dp`),
  нижняя навигация «Главная / Загрузки / Настройки». Верхняя кнопка
  «Настройки» и нижний пункт «Поиск» удалены по требованию пользователя.
- Второстепенные экраны: `ModernHistoryActivity`,
  `ModernDownloadsActivity`, `ModernSubscriptionsActivity`,
  `ModernWatchLaterActivity`, `ModernChannelActivity`,
  `ModernSettingsActivity`, `ModernAdvancedSettingsActivity`,
  `ModernInstancesActivity`.
- `ModernSettingsActivity` — оболочка: Инстансы, Обновления, Помощь,
  О приложении, Настройки (→ `ModernAdvancedSettingsActivity`).
- `ModernAdvancedSettingsActivity`: качество, внешний плеер, поток,
  конвертация + кодек, асинхронная инициализация URI, полноэкранный
  ландшафт, обновление инстансов с URL/частотой/кнопкой, переход к
  `ModernInstancesActivity`. Описания к параметрам восстановлены.
- `ModernInstancesActivity`: 4 вкладки (Invidious/yt2009/Piped/YtApiLegacy),
  добавление/редактирование/удаление адресов, сохранение в конфиг,
  `Manager.reloadInstances()`, кнопка «Пинг / диагностика» **над списком**,
  параллельный пинг (4 потока, таймаут 3 с), вывод `N мс` / «нет ответа»
  в строке. Кнопка не должна снова оказаться внутри `FrameLayout` под
  `ScrollView` — именно из-за этого она была некликабельна.
- `ModernPlayerActivity` (≈1380 строк): оболочка + собственный плеер.
  - Видео: `TextureVideoView` (MediaPlayer + TextureView) вместо
    `VideoView`/SurfaceView.
  - Критичный фикс: при `setVideoURI` старый `Surface` освобождался, а
    новый не создавался; теперь `ensureSurface()` пересоздаёт `Surface` из
    `SurfaceTexture` до `prepareAsync` и в `onPrepared`. Без этого видео
    было чёрным при готовом MediaPlayer.
  - Постер (`video.thumbnail`) + кнопка Play; пока постер виден, поток не
    стартует. Высота видео ограничена `min(width*9/16, height*45%)`, чтобы
    контролы и метаданные были видны; по бокам возможны чёрные поля.
  - Канал: аватар/название/подписчики, подписка, переход в
    `ModernChannelActivity`.
  - Кнопки «Нравится/Не нравится» (счётчик + Toast), «Поделиться»,
    «Скачать» (`DownloadLauncher`), «Позже» (`WatchLaterStore`).
  - Вкладки «Похожие» (`VideoAdapter`) и «Комментарии» (`CommentAdapter`).
  - `StreamResolver` (как в legacy) вместо прямого `Manager.getVideoUrl`;
    строка «Воспроизведение через … >» открывает выбор инстанса
    (`Manager.videoInstancesInfo()`), выбор применяется к следующему
    резолву. При выборе 110.12.31.135:53000 видео проверено.
  - Resume (`PlaybackPositionsStore`), история (`HistoryStore`), скорость
    1×–2× (reflection `setPlaybackParams`, API 23+), качество 360/480/720/1080,
    fullscreen/жесты (горизонтальный свайп ±10 с, вертикальный — громкость/
    яркость, тап — play/pause), KEEP_SCREEN_ON.
  - Комментарии: 3 попытки `Manager.getMetadata().getComments()`, затем
    `Manager.getCommentsFromAny()`. Реализовано, но **живую загрузку
    комментариев после этого фикса ещё нужно подтвердить**; на старом
    `VideoActivity` для Rick Astley было «Комментариев не найдено».
  - `openLegacyPlayer()` остался в коде как аварийный/устаревший путь; сам
    modern-плеер теперь воспроизводит видео самостоятельно. Не удалять
    `TextureVideoView` и не возвращать фиксированную высоту 230dp.
- Modern manifest: `ModernMainActivity` — LAUNCHER; `TvMainActivity` —
  LEANBACK_LAUNCHER; `ModernChannelActivity` и др. зарегистрированы,
  `exported=false`. Провайдеры — `io.github.gohoski.notpipe.modern.updates`
  и `.modern.downloads`.
- `minSdkVersion 3` в `modern/app/build.gradle` — техническая
  наследственность; не обещай поддержку Android 1.5–4.x для modern.
  В `modern/app/build.gradle` отключены AIDL/RenderScript задачи
  (`tasks.whenTaskAdded`), потому что в локальном build-tools 25.0.0 нет
  `aidl.exe`/`llvm-rs-cc`; AIDL/RenderScript в проекте не используются.

---

## 5. UWP (Windows 10 Mobile)

- Исходники: `CrimTube-UWP/` и `CrimTube/uwp/`; проект C#/XAML, ARM,
  `CrimTube.UWP`, Package.appxmanifest версии **0.5.0.0**, min Windows
  10.0.14393, Phone min 10.0.14393, MaxVersionTested 10.0.15254.0.
- Страницы: `MainPage` (поиск/список), `VideoPage` (плеер), `SettingsPage`
  (инстанс, mux-сервер, update URL, report URL, помощь).
- Сервисы: `InvidiousClient`, `PipedClient`, `Yt2009Client`, `VideoApi`
  (выбор клиента), `UpdateService`, `CrashReporter`, `ErrorText`.
- Модели: `VideoDetails`, `VideoItem`, `StreamOption`, `DashTrack`.
- `VideoPage`: `MediaPlayer` + `AdaptiveMediaSource` (DASH), отдельные
  аудио/видео дорожки, синхронизация `AlignAudio`/`SyncAudio`; высокие
  качества через mux-сервер (`/mux`), иначе ограничения форматов.
- Сборка: MSBuild 2019 BuildTools, `Platform=ARM`, сертификат `CN=CrimTube`,
  thumbprint `A0B6AE0F4B74895A19A1C348AB9D5E1B85F2E6CA`. Пакет:
  `CrimTube-UWP/CrimTube.UWP/AppPackages/CrimTube.UWP_0.5.0.0_ARM_Test/CrimTube.UWP_0.5.0.0_ARM.appx`;
  размер 824212, SHA-256
  `454FACA847CFCD2991069D0C86237A842C2819D9C4F183724DA2725D960CC007`.
- Установка: Device Portal HP Elite x3 `https://192.168.31.36` (без auth),
  multipart `file`, `package`; старый пакет удалять при лимите sideload.
  На момент отчёта **не установлен** (телефон был offline).
- UWP использует GitHub `update/latest.json` и может скачать APPX, но
  тихая установка невозможна.

---

## 6. iOS (AltStore)

- SwiftUI, iOS 15+, без сторонних зависимостей; `RootView`/@main,
  `PopularView`, `SearchView`, `LibraryView` (канал/подписки/история),
  `PlayerView`/`FullscreenPlayer`, `DownloadsView`, `SettingsView`,
  `InstancesView`.
- `InvidiousAPI` — прямые запросы к Invidious; `Instances` — пинг и выбор
  инстанса; `Library` — `UserDefaults`-хранилища истории/позже/подписок;
  `Downloads` — `URLSession`/файлы; `Dubbing` — клиент `/dub`.
- Ключевое ограничение качества: Invidious `formatStreams` — только
  **360p** (готовый видео+аудио поток). 480/720/1080 — adaptive-дорожки
  (видео отдельно, аудио отдельно), `AVPlayer` не склеивает их. Поэтому
  iOS без mux-сервера показывает только 360p; с `muxServer` в настройках —
  mux-качества. Это не баг, а ограничение источников/AVPlayer.
- Сборка: XcodeGen + GitHub Actions `ios.yml` / `codemagic.yaml`.
  `macos-14` ARM не подошёл, `macos-13` снят; используется
  `macos-15-intel`. Mac у пользователя нет.
- Установка: AltStore, бесплатная подпись 7 дней; App Store/платный
  аккаунт не используются. Версия 0.1.7, build 8; **IPA ещё не собран**.
- В iOS нет экрана помощи и отчётов о падениях; озвучка требует субтитров
  и доступности Google Translate/TTS.

---

## 7. Сервер

### 7.1. Раскладка

- Развёрнутый на текущем ПК: `CrimTubeServer/` (portable Python, ffmpeg,
  `mux_server.py`, `dubbing.py`, `update/`, `reports/`, `cache/`,
  `start_server.bat`, `install_autostart.ps1`, `setup_laptop.bat`).
- В репозитории: `CrimTube/uwp/server/mux_server.py` + `dubbing.py` +
  `LAPTOP_SETUP.md`; также `CrimTube-UWP/server/`.
- `CrimTubeServer.zip` (~59 МБ) — переносимый пакет; `CrimTubeServer` не
  обязан совпадать с Git-копией байт-в-байт, но исправления нужно
  синхронизировать.

### 7.2. HTTP API

- `GET /mux/{videoId}?q=360|480|720|1080` — дождаться полной склейки и
  отдать MP4 с `Range`/206; кэш `cache/{id}_{q}p.mp4`.
- `GET /live/{videoId}?q=...` — потоковый fragmented MP4 (chunked);
  `start_stream` запускает ffmpeg с `-movflags frag_keyframe+empty_moov+
  default_base_moof`; если файл уже в кэше — отдаёт его через `_serve_file`.
- `GET /update/{name}` — файлы из `uwp/server/update/` (JSON, APK, APPX);
  `GET /update/latest.json`, `/update/android.json`.
- `POST /report` — сохраняет JSON в `reports/`.
- `GET /dub/prepare/{id}?lang=ru`, `/dub/status/{id}`, `/dub/{id}` —
  подготовка/статус/готовый MP4.
- Порт по умолчанию 8765.

### 7.3. Mux/live пайплайн

1. `find_tracks` перебирает `DEFAULT_INSTANCES` Invidious
   (`/api/v1/videos/{id}?local=true`).
2. Ищет H.264 (`video/mp4` + `avc1`) высотой не ниже запрошенной и лучший
   AAC (`audio/mp4`).
3. `mux`: ffmpeg `-c copy -movflags +faststart` собирает MP4; кэш.
4. `start_stream`: ffmpeg `-c copy` в fragmented MP4, пишет `.live`,
   HTTP отдаёт по мере появления; после конца переименовывает в кэш.
5. Ошибка источника → 502 с текстом; `/live` bug `content_type` исправлен
   на `"video/mp4"`.

### 7.4. Озвучка

`dubbing.py`: Invidious captions → при «Sorry» Piped TTML; парсинг
VTT/TTML; Google Translate; Google TTS; ffmpeg `adelay`/`amix`; mux с
видео; кэш `cache/dub`. Требует субтитры; Google может блокировать.

### 7.5. Развёртывание на другом ноутбуке (факт)

- Windows 10 x64, `C:\CrimTubeServer`; LAN `192.168.31.43`, роутер
  `192.168.31.1`; порт 8765 слушается.
- Проверено: `/update/latest.json` 200 локально и по LAN; `/mux/dQw4w9WgXcQ?
  q=360` с Range → 206 `video/mp4`; `/live/9bZkp7q19f0?q=360` → 200
  `video/mp4`, chunked, реальный fMP4.
- **Внешний доступ не работает**: нужен проброс TCP 8765 → 192.168.31.43
  на роутере и проверка WAN-IP (CGNAT). Известный прежний внешний IP
  `185.92.139.179:8765` не отвечал. Автозапуск после перезагрузки ещё не
  подтверждён.
- На текущем ПК внешний IP/порт также не были доступны; не считать
  «сервер работает» = «доступен из интернета».

---

## 8. Релизы, обновления и расхождения

- GitHub Releases:
  - `v0.5.0-modern` — **CrimTubeModern-0.5.0.apk** (versionCode 22) +
    `SHA256SUMS-modern.txt`. SHA-256 APK
    `F520F4C7101DD0A788E99BB8576C33B9862AB2E73B72175130C021E570FCDF25`.
  - `v0.4.7` — старые **CrimTube-0.3.1.apk (versionCode 31)**,
    `CrimTube.UWP_0.4.7.0_ARM.appx`, зависимости, сертификат, README,
    SHA256SUMS. Это **не** текущий legacy vc49 и не UWP 0.5.0.
- `CrimTube/update/latest.json` всё ещё указывает на v0.4.7:
  Android versionCode 31, UWP 0.4.7.0. Его нужно обновить перед тем, как
  полагаться на автообновление legacy/UWP.
- `CrimTube/README.md` устарел: таблица версий/versionCode и упоминания UWP
  0.4.7, нет modern-раздела; не считать его источником истины.
- Локальные артефакты:
  - legacy APK `CrimTube-0.3.1-debug.apk` — vc49, SHA-256
    `DD5B840F6EB3AAD8047DD911C2F26BE30B5C291D12F0BC6E4A6848237BDD5C45`;
  - modern APK — vc22, SHA-256
    `F520F4C7101DD0A788E99BB8576C33B9862AB2E73B72175130C021E570FCDF25`;
  - UWP 0.5.0.0 APPX — SHA-256
    `454FACA847CFCD2991069D0C86237A842C2819D9C4F183724DA2725D960CC007`.
- `dist/` в `.gitignore`; APK/APPX не коммитятся, а прикладываются к
  Releases.
- Пуш из CLI ранее не работал из-за отсутствия credentials/schannel. В
  этой сессии пуш выполнены через сохранённый токен GitHub Desktop и
  `git -c http.sslBackend=openssl`; **не записывай токен/URL с токеном в
  конфиг, логи или отчёт**. Пользователь обычно жмёт Push origin в
  GitHub Desktop.

---

## 9. Сборка

### Android legacy

- JDK 8, Android SDK 25, build-tools 25.0.0, Gradle 3.3, AGP 2.3.2.
- Исходники совместимы с Java 1.5 (без diamond, лямбд, try-with-resources,
  `switch` по String и т.п.).
- **Путь с кириллицей ломает AGP 2.3.2** (`Документы`): копируй проект в
  ASCII-каталог, например `%TEMP%\androidbuildN`, задай `JAVA_HOME`,
  `ANDROID_HOME`, `ANDROID_SDK_ROOT`, `ANDROID_SDK_HOME`, затем
  `gradle assembleDebug --no-daemon -g <gradle-home>`.
- Подпись: `apksigner` из build-tools 25.0.0, keystore
  `notpipe-debug.keystore`, alias `androiddebugkey`, pass `android`,
  v1+v2. Подписывать тем же ключом, иначе обновление не встанет.
- Сборка/установка на планшет M10 (`B10K2312FR01231`) делалась ADB;
  старый IdeaTab (`JBQ4DINFIRQG7TFE`) — Android 4.2.2, только HTTP-обновления.

### Android Modern

- Тот же тулчейн; package `.modern`; versionCode 22.
- В `modern/app/build.gradle` отключены AIDL/RenderScript (нет бинарей в
  build-tools 25.0.0); это безопасно, т.к. исходников AIDL/RS нет.
- `TextureVideoView` — обычный `TextureView` + `MediaPlayer`; при
  манипуляциях с Surface/URL не забывать `ensureSurface()`.
- Проверено на M10 Android 12; minSdk 3 оставлен, но modern не тестировался
  на старых Android.

### UWP

- MSBuild 2019 BuildTools, ARM, сертификат/thumbprint выше; APPX 0.5.0.0
  уже собран. `build-uwp.ps1` в `uwp/`; временный pfx не коммитить.

### iOS

- XcodeGen + CI; локального Mac нет. `project.yml` — источник; не править
  сгенерированный `.xcodeproj` без `project.yml`.
- `macos-15-intel` — актуальный выбор воркфлоу; `macos-14` ARM не подходит.

### Сервер

- Python 3.12 stdlib + ffmpeg. Локально `CrimTubeServer` использует
  `uvicorn`? Нет — `http.server.ThreadingHTTPServer`; запуск
  `start_server.bat`/`mux_server.py --ffmpeg ... --port 8765`.
- После правки `py_compile`; проверять HTTP, а не только синтаксис.
- В `_serve_live` заголовок должен быть `"video/mp4"`; в `_serve_file`
  **нельзя** заменять параметр `content_type` на жёсткую строку — от него
  зависят JSON/APK/APPX.

---

## 10. Известные ошибки и нерешённые проблемы

### Android legacy

- `VideoActivity` — legacy-дизайн; на планшетах используется split-layout,
  на телефонах/ТВ — телефонные контролы.
- Старый экран комментариев для Rick Astley показывал «Комментариев не
  найдено»; Invidious API при этом отдаёт комментарии (проверено curl), т.е.
  проблема в выборе инстанса/обработке, а не в наличии комментариев.
- Автообновление legacy не переведено на vc49: `update/latest.json` и
  `android.json` всё ещё могут указывать на vc31/старый APK.
- CrashHandler/`POST /report` не проверены end-to-end на устройстве
  (`adb shell am crash` ранее не сработал).
- Android 4.2 не поддерживает TLS GitHub; обновления только через HTTP
  сервер. Не «исправлять» это простым переключением на HTTPS.
- Некоторые внешние инстансы отдают `504`/мусор; fallback/ранжирование
  улучшает, но не гарантирует воспроизведение.
- 4PDA-пост был подготовлен для неверного раздела; не публиковать его как
  есть.

### Android Modern

- Чёрный экран modern-плеера исправлен `ensureSurface()`; регрессия
  возможна при возврате к `VideoView`/удалении пересоздания Surface.
- Комментарии: fallback `Manager.getCommentsFromAny()` добавлен, но
  фактическая загрузка после него **не подтверждена**; проверить на видео
  с заведомо существующими комментариями.
- Пинг: кнопка перенесена над список, параллельный `PingTask`; результаты
  нужно проверить после завершения (раньше последовательный пинг занимал
  десятки секунд, статус долго висел «Проверяю…»).
- Карточки: адаптивная сетка `auto_fit`/220dp внедрена; визуально
  проверить в портрете и альбомной ориентации на M10/проекторе.
- Плеер: высота видео ограничена 45% экрана — по бокам чёрные поля; это
  компромисс, не баг рендера. Полноэкранный режим/жесты проверялись на
  legacy; modern fullscreen требует отдельной проверки.
- `modern` содержит копию всего legacy-кода; `minSdkVersion 3`, но
  фактически новые API (TextureView/MediaPlayer.setSurface и т.п.).
- `ModernPlayerActivity` хранит выбранный инстанс только в памяти;
  после переоткрытия снова «Авто».
- `CrimTube Modern` и legacy имеют разные package ID; случайное изменение
  package/провайдеров сломает установку рядом и данные.
- `CrimTubeModern`/`CrimTube/modern` и `notPipe-main`/`CrimTube/android`
  — дубли; правки нужно синхронизировать, иначе релиз и рабочая копия
  разойдутся.

### UWP

- 0.5.0.0 не установлена на HP Elite x3; help/crash reporting не проверены
  в реальном устройстве.
- UWP — ARM-only, W10M 15254; не рассчитана на Windows 10 x64/Phone 8.
- Высокие качества зависят от mux-сервера/адаптивных дорожек; без него
  часть форматов недоступна.
- Сертификат/thumbprint и sideload-лимиты — хрупкие места; не менять
  сертификат без переустановки.

### iOS

- IPA 0.1.7 не собран/не установлен; CI-воркфлоу требует проверки.
- Без mux-сервера только 360p; 480/720/1080 — через mux-сервер.
- Нет экрана помощи и отчётов о падениях.
- AltStore free signing — 7 дней; не предполагать App Store/plaid.
- Озвучка требует субтитров и доступности Google; может не работать для
  видео без captions/TTML.

### Сервер

- Внешний доступ: порт 8765 не проброшен/не проверен; возможен CGNAT.
  Не считать LAN-доступ внешним.
- Автозапуск после перезагрузки ноутбука не подтверждён.
- `/live` для роликов не в кэше может отдать 502, если Invidious вернул
  мусор; это нестабильность внешних инстансов.
- `/mux`/`/live` делают `-c copy`, поэтому зависят от H.264/AAC и
  совместимости конкретного устройства; не все видео/качества подойдут.
- Озвучка зависит от субтитров/Google; нет очереди/лимитов на публичный
  доступ, не выставлять сервер в интернет без аутентификации/контроля.
- `CrimTubeServer` и Git-копии `mux_server.py` могут разойтись; после
  исправлений синхронизировать и проверять `_serve_live`/`_serve_file`.
- `server.log` мог засоряться `ConnectionResetError`; перехват добавлен в
  репозитории (`handle_one_request`), на сервере на другом ноутбуке нужно
  обновить файл и перезапустить.

---

## 11. Изменения, которые нельзя делать (и почему)

### Идентичность и совместимость

1. **Не менять package ID legacy (`io.github.gohoski.notpipe`) и modern
   (`io.github.gohoski.notpipe.modern`).** Иначе Android будет считать это
   другим приложением: не встанут обновления, пропадут настройки/история,
   нарушится установка рядом. Package legacy — исторический; менять нельзя.
2. **Не сливать modern обратно в legacy package и не назначать modern
   launcher старому приложению.** Пользователь явно попросил две отдельные
   версии: старый интерфейс не трогать, новый ставить рядом. Legacy должен
   запускать `MainActivity`; modern — `ModernMainActivity`.
3. **Не менять authority провайдеров** (`*.updates`, `*.downloads`; modern —
   `.modern.*`). Совпадение authority/данных ломает установку рядом и
   доступ к файлам/обновлениям.
4. **Не менять ключ подписи** (`notpipe-debug.keystore`, alias/pass) и не
   коммитить его. Другой ключ — обновление поверх существующей установки
   не встанет.
5. **Не менять UWP identity/сертификат/thumbprint/ARM без переустановки**;
   иначе пакет не обновится/не установится на HP Elite x3.
6. **Не менять bundle ID/минимальную iOS 15/AltStore-модель** без явного
   решения: бесплатная подпись и совместимость с iPhone 7 iOS 15.8 —
   основа текущей поставки.

### Android legacy

7. **Не использовать AndroidX/Compose, Kotlin, Java 6+/7+ синтаксис и
   повышать minSdk/compileSdk «для современности».** Проект собирается
   Gradle 3.3/AGP 2.3.2, JDK 8, SDK 25 и должен работать на Android 1.5+/
   4.2.2. Это не вкусовщина, а причина, по которой проект вообще собирается
   и ставится на старые планшеты.
8. **Не собирать в пути с кириллицей.** AGP 2.3.2 падает на AAPT/resource
   paths; используй ASCII-каталог.
9. **Не трогать `cc.nnproject.json`** — это bundled-библиотека; не
   переписывать её под современный JSON.
10. **Не убирать `SSLDisabler`/старые HTTP-пути** без проверки на Android
    4.2: GitHub TLS/SNI там не работает, а HTTP-сервер обновлений — часть
    рабочей схемы.
11. **Не удалять/не ломать legacy `VideoActivity` и его фичи** (resume,
    quality, download, related/comments, instance dialog). Modern использует
    копию legacy-кода; старый APK должен оставаться рабочим.
12. **Не менять versionCode вниз/не переиспользовать**; поднимать при
    каждой сборке. Отображаемая `versionName` legacy намеренно 0.3.1.
13. **Не публиковать legacy APK vc31 как будто это vc49**; проверять
    `aapt dump badging`/`dumpsys package` и не путать release asset с
    локальной сборкой.

### Android Modern / плеер

14. **Не возвращать `VideoView`/SurfaceView вместо `TextureVideoView` и не
    удалять `ensureSurface()`.** Причина чёрного экрана — потеря Surface
    при смене URL; фикс проверен на M10.
15. **Не возвращать жёсткую высоту видео 230dp и не делать видео на весь
    экран без ограничения высоты** — иначе контролы/метаданные уходят под
    экран (именно так было сломано отображение). Текущая схема — 16:9 с
    ограничением 45% высоты.
16. **Не убирать кнопку пинга из потока над `ScrollView` и не возвращать
    её внутрь `FrameLayout`.** Она была перекрыта списком и не нажималась.
17. **Не заменять `Manager.getCommentsFromAny()` обратно на один
    `getMetadata().getComments()`**: публичные инстансы отдают пусто/ошибку;
    нужен перебор. Не удалять 3 попытки и fallback.
18. **Не ломать адаптивную сетку** (`auto_fit`, columnWidth 220dp) и не
    возвращать 2 колонки на всех ширинах — на планшете карточки
    растягиваются.
19. **Не менять `modern` build-настройки AIDL/RenderScript** без проверки
    локального тулчейна; их отключение сделано из-за отсутствующих
    бинарей, а не потому что задачи нужны.
20. **Не превращать modern в копию legacy по дизайну**: пользователь
    утвердил тёмный современный UI, чипы, нижнюю навигацию без «Поиск»,
    настройки только внизу. Не возвращать верхнюю кнопку «Настройки» и
    нижний «Поиск».
21. **Не менять `ModernPlayerActivity` на «заглушку, которая всегда
    открывает старый VideoActivity»**: это был временный обходной путь;
    сейчас modern должен играть сам через TextureVideoView. `openLegacyPlayer`
    можно оставить только как аварийный fallback.

### UWP/iOS

22. **Не менять UWP на x64/x86/другую версию min OS** без необходимости и
    не ломать ARM-пакет: целевое устройство — HP Elite x3 ARM, W10M.
23. **Не менять `Package.appxmanifest` identity/PhoneIdentity** и не
    рассчитывать на тихую установку APPX — UWP не позволяет её без
    менеджмента.
24. **Не делать iOS-версию только для App Store/платного аккаунта и не
    требовать Mac.** Пользователь ставит через AltStore; сборка — CI/
    XcodeGen.
25. **Не обещать 720/1080 на iOS без mux-сервера.** `formatStreams` —
    только 360p, AVPlayer не mux'ит adaptive; это фундаментальное
    ограничение. Не «чинить» это копированием URL без аудио.
26. **Не менять/не удалять `muxServer`-настройку iOS**, не ломать
    Dubbing-контракт `/dub/prepare|status|{id}`.

### Сервер

27. **Не менять порт 8765 и контракты `/mux/{id}?q=`, `/live/{id}?q=`,
    `/update/{name}`, `/report`, `/dub/...`** без синхронного обновления
    Android/iOS/UWP. Клиенты уже завязаны на эти пути.
28. **Не заменять `_serve_file` параметр `content_type` на жёсткое
    `"video/mp4"`.** JSON-манифесты и APK/APPX должны получать свои MIME;
    жёсткий `video/mp4` ломает `/update`.
29. **Не убирать `"video/mp4"` из `_serve_live`** — это фикс `NameError`.
    Проверять `/live` с `Range`/chunked и смотреть, что реально идут
    `ftyp`/`moov`.
30. **Не выставлять сервер в интернет без контроля.** `/report` и `/dub`
    не имеют аутентификации; публичный доступ требует reverse proxy/
    Cloudflare Tunnel/ограничений. Не публиковать сервер «просто так».
31. **Не считать проброс порта сделанным, пока нет проверки с LTE**.
    CGNAT (WAN ≠ public IP) делает port forwarding бесполезным; проверяй
    `api.ipify.org` и WAN роутера.
32. **Не хардкодить публичный IP `185.92.139.179`** в клиентах/манифестах:
    он уже неактуален и зависит от сети. Использовать LAN/внешний URL,
    который реально проверен.
33. **Не удалять кэш/отчёты без спроса, не менять `cache_path`/** и не
    запускать `mux`/`live` без проверки `ffmpeg`.** ffmpeg не коммитится;
    бинарь должен быть в PATH или передан `--ffmpeg`.
34. **Не оставлять `ConnectionResetError` в логе**: перехват
    `handle_one_request` добавлен; на сервере другого ноутбука нужно
    обновить файл, иначе старые трейсбеки вернутся.
35. **Не путать `CrimTubeServer` с Git-копией**: после правок синхронизировать
    `CrimTube/uwp/server/mux_server.py`, `CrimTube-UWP/server/mux_server.py`,
    `CrimTubeServer/mux_server.py`, проверять `py_compile` и HTTP.

### Релизы/процесс

36. **Не делать PR/пуш в upstream `gohoski/notPipe`** — это не репозиторий
    пользователя. Работать только с `Artem777g/CrimTube`.
37. **Не коммитить** `dist/`, `cache/`, `reports/`, `ffmpeg`-бинарники,
    `notpipe-debug.keystore`, `*.pfx`, временные build-каталоги и токены.
    `.gitignore` уже настроен; не обходить его.
38. **Не перезаписывать чужие правки/не делать force-push.** Рабочие копии
    и репозиторий синхронизируются копированием; проверяй `git status` и
    `git diff`.
39. **Не публиковать новый релиз без проверки APK/APPX на устройстве**:
    пользователь ценит работающие файлы; «собралось» ≠ «работает».
40. **Не менять существующие теги `v0.5.0-modern`/`v0.4.7`.** Для нового
    релиза — новый тег; ассеты прикладывать к нужному релизу.
41. **Не доверять `README.md`/`update/latest.json` как источнику версий** —
    они отстают; сначала проверяй `build.gradle`, `Info.plist`,
    `Package.appxmanifest`, `git log` и GitHub Releases.

---

## 12. Приоритетные дальнейшие шаги

1. **Проверить modern-фиксы на M10:** пинг (кнопка, параллельный результат),
   комментарии (`getCommentsFromAny`, видео с комментариями), адаптивные
   карточки, fullscreen/жесты, выбор инстанса.
2. **Обновить legacy-релиз/манифесты:** выпустить vc49 (legacy) отдельным
   релизом или явно решить, что v0.4.7 остаётся старым; обновить
   `update/latest.json` и `android.json`; синхронизировать README.
3. **UWP:** установить `CrimTube.UWP_0.5.0.0_ARM.appx` на HP Elite x3,
   проверить help/crash/report/mux.
4. **iOS:** пересобрать IPA 0.1.7 через Actions/Codemagic, установить через
   AltStore; проверить 360 vs mux, dubbing, downloads.
5. **Сервер:** проброс TCP 8765 → 192.168.31.43 на 192.168.31.1, проверить
   WAN/CGNAT, перезагрузить ноутбук и подтвердить автозапуск, проверить
   `/update/latest.json`, `/mux`, `/live` с телефона по LTE. При CGNAT —
   Cloudflare Tunnel/ngrok/VPS.
6. **TV:** отдельный TV-плеер/второстепенные экраны (крупные контролы,
   D-pad, фокус) вместо телефонных layout'ов.
7. **Паритет modern/iOS:** плейлисты, очередь/автопереход, управление
   очередью загрузок, отчёты о падениях/помощь на iOS; проверить
   CrashHandler на Android.
8. **4PDA:** переписать пост под раздел «Android — Программы» и отдельную
   тему W10M; не публиковать старый черновик.
9. **Технический долг:** устранить дублирование исходников (или
   автоматизировать синхронизацию), добавить CI/смоук-тесты для
   `mux_server` (`_serve_live`, `_serve_file` MIME), проверить
   `minSdk`/API modern, задокументировать реальные supported versions.

---

## 13. Быстрые команды для нового агента

```powershell
# состояние репозитория
git -C CrimTube status
git -C CrimTube log --oneline -15

# проверить версии
Select-String -Path CrimTube\android\app\build.gradle,CrimTube\modern\app\build.gradle `
  -Pattern 'applicationId|versionCode|versionName'

# сервер: синтаксис и локальные проверки
C:\CrimTubeServer\python\python.exe -m py_compile C:\CrimTubeServer\mux_server.py
Invoke-WebRequest http://127.0.0.1:8765/update/latest.json -UseBasicParsing
Invoke-WebRequest "http://127.0.0.1:8765/mux/dQw4w9WgXcQ?q=360" -Headers @{Range='bytes=0-1023'} -UseBasicParsing
Invoke-WebRequest "http://127.0.0.1:8765/live/9bZkp7q19f0?q=360" -UseBasicParsing

# Android: сборка только в ASCII-пути; см. §9
# GitHub: пользователь обычно Push origin в GitHub Desktop; не светить токены
```

При любом изменении сначала проверь, какая версия приложения/сервера
затронута, и не нарушай ограничения из §11. Если сомневаешься — задай
пользователю один короткий вопрос и не делай необратимых изменений
(package ID, ключи, удаление данных, публикация сервера).
