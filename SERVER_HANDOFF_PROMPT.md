# Промт для DSH на другом ноутбуке: развернуть CrimTubeServer

Скопируй текст ниже целиком в DSH на ноутбуке.

---

Ты — DSH-агент на Windows-ноутбуке. Твоя задача — полностью развернуть и проверить **CrimTubeServer** (локальный mux/live/dub/update/report-сервер для CrimTube), настроить автозапуск, брандмауэр и внешний доступ, затем подключить к нему приложения CrimTube.

## Контекст

- Сервер нужен для:
  - склейки видео+аудио YouTube в один MP4 (`/mux`);
  - live/HLS (`/live`);
  - раздачи манифеста обновлений (`/update`);
  - озвучки (`/dub`);
  - приёма отчётов о крашах (`/report`).
- Порт по умолчанию: **8765**.
- Стек: Python 3.12 (portable), ffmpeg, стандартная библиотека, без Docker.
- На текущем ПК уже есть рабочая папка `CrimTubeServer` и архив `CrimTubeServer.zip`. На этом ноутбуке они могут лежать в `Downloads`, `Desktop` или в рабочей папке DSH — найди их.
- Известный внешний IP прежней попытки: `185.92.139.179`, порт `8765`. Он может быть неактуален.
- Не ломай другие сервисы на порту 8765. Если порт занят — найди процесс и согласуй с пользователем.

## Что должно получиться

1. `CrimTubeServer` распакован в стабильную папку без кириллицы в пути, например `C:\CrimTubeServer`.
2. `python\python.exe`, `ffmpeg\ffmpeg.exe`, `mux_server.py`, `dubbing.py`, `update\`, `reports\`, `cache\` на месте.
3. Сервер запускается и отвечает локально на `http://127.0.0.1:8765/`.
4. Работают проверки `/mux`, `/update`, `/report`.
5. Открыт входящий TCP 8765 в брандмауэре Windows.
6. Настроен автозапуск при входе пользователя.
7. Проверен внешний доступ с другого устройства (телефон по LTE, не по Wi-Fi).
8. В приложениях CrimTube указан адрес сервера, проверена склейка 720p/1080p на iOS и Android.
9. Отчёт: локальный URL, LAN-IP, внешний URL, что осталось сделать.

## Порядок работы

### 1. Найди и подготовь файлы

Ищи:
```powershell
Get-ChildItem -Path $HOME, "$env:USERPROFILE\Downloads", "$env:USERPROFILE\Desktop", "C:\" -Filter "CrimTubeServer.zip" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName,Length -First 5
Get-ChildItem -Path $HOME, "$env:USERPROFILE\Downloads", "$env:USERPROFILE\Desktop", "C:\" -Filter "mux_server.py" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName -First 10
```

Если архива нет — скажи пользователю, что нужен `CrimTubeServer.zip`, и остановись.

Распакуй в ASCII-путь:
```powershell
Expand-Archive -LiteralPath "<путь к CrimTubeServer.zip>" -DestinationPath "C:\" -Force
Rename-Item "C:\CrimTubeServer" "C:\CrimTubeServer" -ErrorAction SilentlyContinue
```

Проверь структуру:
```powershell
Get-ChildItem C:\CrimTubeServer
Test-Path C:\CrimTubeServer\python\python.exe
Test-Path C:\CrimTubeServer\ffmpeg\ffmpeg.exe
Test-Path C:\CrimTubeServer\mux_server.py
```

### 2. Запусти установочный скрипт

Если есть `setup_laptop.bat`:
```powershell
Start-Process -FilePath "C:\CrimTubeServer\setup_laptop.bat" -Verb RunAs -Wait
```
Скрипт должен:
- проверить Python/ffmpeg;
- создать `cache`, `reports`, `update`;
- открыть порт 8765;
- поставить автозапуск;
- запустить сервер.

Если скрипта нет — выполни шаги 3–6 вручную.

### 3. Запусти сервер вручную для проверки

```powershell
Set-Location C:\CrimTubeServer
Start-Process -FilePath "C:\CrimTubeServer\start_server.bat" -WindowStyle Hidden
Start-Sleep -Seconds 3
Get-NetTCPConnection -LocalPort 8765 -State Listen -ErrorAction SilentlyContinue
```

Если порт не слушается:
```powershell
Get-Content C:\CrimTubeServer\server.log -Tail 80 -ErrorAction SilentlyContinue
Get-Process python -ErrorAction SilentlyContinue
```

### 4. Проверь эндпоинты локально

```powershell
try { (Invoke-WebRequest "http://127.0.0.1:8765/" -UseBasicParsing -TimeoutSec 10).StatusCode } catch { $_.Exception.Message }
try { (Invoke-WebRequest "http://127.0.0.1:8765/update" -UseBasicParsing -TimeoutSec 10).Content } catch { $_.Exception.Message }
```

Проверь `/mux` на коротком видео:
```powershell
$u = "http://127.0.0.1:8765/mux?url=" + [uri]::EscapeDataString("https://www.youtube.com/watch?v=dQw4w9WgXcQ") + "&quality=360"
try { $r=Invoke-WebRequest $u -UseBasicParsing -TimeoutSec 120; "$($r.StatusCode) $($r.Headers['Content-Type']) $($r.RawContentLength)" } catch { $_.Exception.Message }
```

Проверь `/report`:
```powershell
try {
  Invoke-WebRequest "http://127.0.0.1:8765/report" -Method POST -ContentType "application/json" -Body '{"app":"test","message":"handoff check"}' -UseBasicParsing -TimeoutSec 10
  Get-ChildItem C:\CrimTubeServer\reports | Select-Object -Last 3
} catch { $_.Exception.Message }
```

Критерий: `/` и `/update` отвечают 200, `/mux` отдаёт видео/редирект, `/report` создаёт файл.

### 5. Брандмауэр

От администратора:
```powershell
New-NetFirewallRule -DisplayName "CrimTube Server 8765" -Direction Inbound -Protocol TCP -LocalPort 8765 -Action Allow -Profile Private,Domain
```
Если ноутбук в «Общественной» сети — добавь `Public` только если пользователь подтвердил.

Проверь:
```powershell
Get-NetFirewallRule -DisplayName "CrimTube Server 8765" | Select-Object DisplayName,Enabled,Direction,Action
```

### 6. Автозапуск

Если есть `install_autostart.ps1`:
```powershell
Start-Process powershell -Verb RunAs -ArgumentList '-ExecutionPolicy','Bypass','-File','C:\CrimTubeServer\install_autostart.ps1' -Wait
Get-ScheduledTask | Where-Object { $_.TaskName -match 'CrimTube' } | Select-Object TaskName,State
```

Либо создай задачу:
```powershell
$action = New-ScheduledTaskAction -Execute "C:\CrimTubeServer\start_server.bat" -WorkingDirectory "C:\CrimTubeServer"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "CrimTubeServer" -Action $action -Trigger $trigger -Description "CrimTube media server" -Force
```

Перезагрузи ноутбук и проверь, что порт 8765 поднялся сам.

### 7. LAN и внешний доступ

Узнай LAN-IP:
```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -notlike '127.*' } | Select-Object InterfaceAlias,IPAddress
```
Проверь с телефона в той же Wi-Fi: `http://<LAN-IP>:8765/`.

Внешний IP:
```powershell
(Invoke-RestMethod "https://api.ipify.org?format=json").ip
```
Сравни с WAN-IP в роутере. Если они **не совпадают** — у тебя CGNAT, проброс порта не поможет. Тогда:
- Cloudflare Tunnel (`cloudflared tunnel --url http://127.0.0.1:8765`) — быстрый временный URL;
- ngrok;
- VPS с reverse proxy.

Если WAN-IP совпадает:
- в роутере пробрось TCP 8765 на LAN-IP ноутбука;
- проверь с телефона по LTE: `http://<внешний-IP>:8765/`;
- не проверяй с того же ноутбука — будет ложный успех.

Если внешний доступ не нужен — настрой только LAN и скажи об этом.

### 8. Подключи приложения

- iOS: Настройки → Mux-сервер → `http://<IP>:8765`.
- Android: Настройки → сервер/обновления → тот же URL.
- Проверь на iOS видео 720p/1080p (появились пункты качества) и на Android звук на 1080p.
- `/update`: убедись, что манифест обновлений отдаёт актуальные версии; при необходимости обнови файлы в `CrimTubeServer\update`.

### 9. Отчёт

В конце напиши:
- папка сервера;
- локальный URL;
- LAN-IP и LAN-URL;
- внешний IP/URL (или «внешний доступ не настроен, причина»);
- статус брандмауэра и автозапуска;
- результаты проверок `/`, `/update`, `/mux`, `/report`;
- что осталось сделать пользователю (например, проброс на роутере).

## Уточнения по факту настройки (декабрь 2026)

На ноутбуке уже проверено:

- сервер лежит в `C:\CrimTubeServer`;
- LAN-IP ноутбука: `192.168.31.43`, роутер: `192.168.31.1`;
- порт `8765` слушается;
- `/update/latest.json` локально и по LAN отвечает `200`;
- `/mux/dQw4w9WgXcQ?q=360` с `Range: bytes=0-1023` отвечает `206`, `video/mp4`, 1024 байта;
- `/live/9bZkp7q19f0?q=360` отвечает `200`, `video/mp4`, chunked, отдаёт реальный fMP4 (`ftyp iso5`, `moov`);
- исправлен баг в `_serve_live`: `content_type` был не определён, заменён на `"video/mp4"`;
- кэш очищен, оставлен рабочий `dQw4w9WgXcQ_360p.mp4`.

Осталось:

1. Пробросить TCP `8765` на `192.168.31.43` в роутере `192.168.31.1`.
2. Проверить WAN-IP: если не совпадает с публичным — CGNAT, проброс не поможет.
3. Перезагрузить ноутбук и убедиться, что автозапуск поднимает уже исправленную версию.
4. Проверить с телефона по LTE: `http://<внешний-IP>:8765/update/latest.json`.

Мелочь: при обрыве клиента в `server.log` бывают `ConnectionResetError`; на работу не влияет, можно позже перехватить в `handle_one_request`.

## Ограничения

- Не используй Docker.
- Не меняй порт без необходимости.
- Не публикуй сервер в интернет без явного согласия пользователя.
- Не удаляй `reports` и `cache` без спроса.
- Не вставляй токены/пароли в отчёт.
- Если что-то не работает — сначала покажи логи и точную ошибку, потом предлагай решение.
