SIGame Direct IP 1.0.9-rc2 — сборка из патчей

Для игры сборка не нужна: скачайте готовый мод из Releases.

Требования: Windows x64, Git, .NET 10 SDK, Node.js 22.12+ / npm,
Rust MSVC >=1.90, C++ Build Tools и Windows SDK. Нужен Интернет.

Сборка из корня репозитория:
powershell -NoProfile -File .\build-from-source.ps1

Скрипт скачает SI и SIOnline на точных коммитах из patches/upstream.json,
проверит SHA-256 патчей, применит их и проверит итоговые деревья Git.
Исходники и зависимости появятся в .build; эта папка не публикуется в Git.
Из SI используются только нужные проекты движка. Неиспользуемые шрифты
FuturaC и готовые Steam DLL исключены из рабочего дерева SIOnline.
Версии пакетов клиента закреплены lock-файлами; npm, Cargo и NuGet
восстанавливают зависимости при сборке.

Результат в publish-exe: SIGame.exe, DirectHost, README-RU.txt,
DirectIP-Docs и DirectIP-Tools. Скрипт ничего не устанавливает в игру.
Steam DLL берутся из установленной игры; в мод они не включаются.

Только подготовить исходники:
powershell -NoProfile -File .\build-from-source.ps1 -PrepareOnly

Существующие каталоги не перезаписываются. Для повторной сборки укажите
новые -WorkDirectory .build-2 -OutputDirectory publish-2 либо удалите
свои предыдущие каталоги сборки. Другой SDK: -Dotnet "C:\путь\dotnet.exe".
После -PrepareOnly исходники можно редактировать и собирать для разработки в .build:
SIOnline — npm ci, npm run build-steam, npm run build-direct-web;
SIOnline/tauri — npm ci, npm run tauri build -- --features steam_client --no-bundle;
DirectHost — dotnet publish -c Release -r win-x64 --self-contained true -p:PublishTrimmed=false.

Для проверки клиента в .build/SIOnline:
npm run build-dev
node --no-experimental-global-navigator node_modules/jest/bin/jest.js --runInBand
npm run lint
В исходном проекте имеются прежние ошибки lint; чистый прогон не заявляется.


Сборка из архива SIGame-Direct-IP-source-v1.0.9-rc2.zip с вложенными SI и SIOnline
powershell -NoProfile -File .\build-from-source.ps1 -BundledSources

Тестовая версия для Windows x64 собрана на Linux с Rust 1.100.1, MinGW-w64
и .NET SDK 10.0.405. Обычная сборка из PowerShell использует MSVC.
В варианте GNU после npm run build-steam и npm run build-direct-web
в каталоге SIOnline/tauri/src-tauri выполнена команда
cargo build --locked --release --bin SIGame --target x86_64-pc-windows-gnu --features steam_client,tauri/custom-protocol
Профиль Cargo использует lto=off, codegen-units=16, opt-level=1, strip=symbols.
При нестандартном размещении выходных файлов Cargo может понадобиться
создать подкаталог build/build внутри каталога release до вызова tauri-build.
Для GNU скопируйте x64/WebView2Loader.dll из webview2-com-sys 0.38.0 рядом
с SIGame.exe. SHA-256 совпадает с Microsoft.Web.WebView2 1.0.3296.44.
Для MSVC загрузчик компонуется статически. Сервер опубликован с
-p:PublishTrimmed=false -p:DebugType=None -p:DebugSymbols=false.
Уведомления и ограничения приведены в DirectIP-Docs/NOTICE.txt.
