# Tentek Maps · 2GIS and Yandex Maps MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-kaicex-tentek-maps-e66320f5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-kaicex-tentek-maps-e66320f5)


Локальный MCP-сервер для 2ГИС и Яндекс Карт. Попросите Claude или Codex найти компании в выбранном городе, объединить результаты и сохранить Excel или CSV.

**Бета 0.1.0.** Для реального поиска нужно хотя бы одно расширение с поддержкой MCP. Проверьте версию перед установкой. Если в личном кабинете нет пункта «Claude и Codex», дождитесь обновления парсера. Сам сервер без расширений не собирает данные.

| Источник | Нужная версия | Инструкция |
|---|---|---|
| [2ГИС](https://chromewebstore.google.com/detail/jkhmlhdigfipgahjbjfhgijbhgcldcgf) | 1.13+ | [Подключить 2ГИС MCP](https://parser2gis.ru/mcp?utm_source=github&utm_medium=referral&utm_campaign=tentek_maps) |
| [Яндекс Карты](https://chromewebstore.google.com/detail/ojfnihcbiegebhomipghbnlaapknoamp) | 1.2+ | [Подключить Яндекс Карты MCP](https://yandex-maps.tentek.pro/mcp?utm_source=github&utm_medium=referral&utm_campaign=tentek_maps) |

## Первый запуск

1. Для Claude Desktop откройте [tentek-maps.mcpb](https://github.com/kaicex/tentek-maps/releases/download/v0.1.0/tentek-maps.mcpb). Для Claude Code и Codex выберите приложение в инструкции выше и скопируйте промпт. Нужен Node.js 20+.
2. Перезапустите клиент и попросите «Вызови maps_status». В домашней папке появится каталог Tentek Maps.
3. Откройте «Личный кабинет» → «Claude и Codex» в расширении. Выберите 2gis.pair или yandex.pair и разрешите подключение. Не отправляйте этот файл в чат.
4. Проверьте, что maps_status показывает connected: true для нужного источника.

> Найди в 2ГИС до 20 кофеен Алматы с телефоном. Сохрани Excel и покажи путь к файлу.

Каждый источник учитывает свою выгрузку по правилам тарифа. Похожие карточки с разным написанием адреса могут остаться в таблице. Проверяйте результат по ссылкам на карты.

## English

Tentek Maps is a local stdio MCP server for Claude Desktop, Claude Code and Codex. It requires the Tentek 2GIS browser extension 1.13+ or Yandex Maps extension 1.2+. Check the extension version before installing this beta. A browser without a paired extension cannot run searches.

| Tool | Purpose |
|---|---|
| maps_status | Check extension connections and free export allowance |
| maps_start | Start a city and category search |
| maps_progress | Check per-source progress |
| maps_stop | Stop a job |
| maps_export | Save XLSX or CSV to Downloads using each source’s export allowance |
| maps_results | Read exported rows into the AI conversation |

Keep the browser tabs open until export finishes. Treat pairing files as secrets. Export returns the local path and counts. Asking for rows sends the requested data to your AI client. This is an independent Tentek product.

© Tentek. Все права защищены.
