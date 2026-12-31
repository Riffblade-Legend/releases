# Riffblade Legend

[**Скачать для Windows**](https://github.com/Riffblade-Legend/releases/releases/latest/download/RiffbladeLegend-Setup.exe) · [Все версии](https://github.com/Riffblade-Legend/releases/releases) · [Сайт игры](https://riffblade.com/)

Установщик сам определит версию Windows и разрядность системы. Для первой установки нужен интернет. Если загрузка через универсальный установщик недоступна, выберите пакет вручную.

| Система | Установщик |
| --- | --- |
| Windows 10 и 11, 64 бита | [Десктопный клиент](https://github.com/Riffblade-Legend/releases/releases/latest/download/RiffbladeLegend-win10-x64-setup.exe) |
| Windows 7 SP1, 64 бита | [Совместимая версия x64](https://github.com/Riffblade-Legend/releases/releases/latest/download/RiffbladeLegend-win7-x64-setup.exe) |
| Windows 7 SP1, 32 бита | [Совместимая версия x86](https://github.com/Riffblade-Legend/releases/releases/latest/download/RiffbladeLegend-win7-ia32-setup.exe) |

**Обновления.** Запускайте игру через установленный ярлык. Перед запуском клиент проверяет наличие новой стабильной версии. Обновление устанавливается автоматически без запроса после проверки подписи манифеста и контрольной суммы пакета. Если сервер обновлений недоступен, запускается уже установленная версия. Для перехода с переносной версии установите клиент один раз.

**Windows 10 и 11.** Клиент также проверяет обновления каждые 15 минут во время работы. Готовое обновление устанавливается с перезапуском после 30 секунд без действий на экране выбора сервера или в главном меню. Если закрыть игру вручную, она останется закрытой.

Клиент использует [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). При необходимости установщик загрузит среду выполнения Microsoft. В состав входят [yt-dlp](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.12.12) и [FFmpeg](https://github.com/imageio/imageio-ffmpeg).

**Windows 7 SP1.** Экспериментальная версия открывает игру в отдельном окне [Supermium 150 R4](https://github.com/win32ss/supermium/releases/tag/v150-r4) с собственным профилем. Системный браузер не меняется. Функции нативного клиента, включая интеграцию Discord, системные уведомления и импорт по ссылке, недоступны. Для загрузки обновлений необходимы TLS 1.2 и действующие корневые сертификаты.

## English

On Windows 10/11 x64 the client also checks for updates every 15 minutes while running. After downloading and verifying an update it can restart automatically after 30 seconds of inactivity in the launcher or main menu. Windows 7 builds check at startup only.

[**Download for Windows**](https://github.com/Riffblade-Legend/releases/releases/latest/download/RiffbladeLegend-Setup.exe) or select a specific installer from [Releases](https://github.com/Riffblade-Legend/releases/releases). The installer selects the package for your system. Start the game via its shortcut for automatic updates. The launcher verifies the signed update manifest and package hash before installing a newer version silently. Windows 10/11 x64 uses WebView2. The experimental Windows 7 SP1 x86/x64 builds run in a dedicated Supermium window without native desktop integrations.
