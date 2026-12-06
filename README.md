# TG WS Proxy

[![Последний релиз](https://img.shields.io/github/v/release/elowerspec/tg-ws-proxy-apps?label=release)](https://github.com/elowerspec/tg-ws-proxy-apps/releases/latest)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/elowerspec/tg-ws-proxy-apps/releases/latest)

Android-приложение, которое поднимает локальный прокси для Telegram: **MTProto → WebSocket** или **SOCKS5 → WebSocket**. Трафик можно направлять напрямую, через CloudFlare-прокси или CloudFlare Worker.

## Возможности

- Два режима: MTProto (порт 1443) и SOCKS5 (порт 1080)
- Прямое WebSocket-подключение к дата-центрам Telegram
- Работа на мобильной сети: IPv4/DoH, plain WS 80, автопереход на CloudFlare и TCP fallback
- Расширенный пул WebSocket-хостов: kws1–kws5, pluto/venus/aurora/vesta/flora, zws1/zws2/zws4/zws5 и медиа-варианты
- Профили сети для Wi-Fi и мобильной сети: CF-прокси, TCP fallback, размер WS-пула и таймаут
- Автоопределение смены сети со сбросом пула и DNS
- Автоматическое закрытие зависших соединений и быстрое переподключение Telegram при обрыве WebSocket
- CloudFlare-прокси со своими доменами и HTTP/2 для медиа
- CloudFlare Worker со своим доменом
- Правила Telegram DC → IP построчно
- Пул WebSocket-сессий, настраиваемый буфер CF и таймауты
- Плитка «TG WS Proxy» в шторке уведомлений: включение и выключение прокси
- Действия в уведомлении: «Стоп», «Переподключить», «Открыть Telegram»
- Статистика трафика: сессия и накопленные значения за сегодня, 3 дня, 7 дней и всё время; сброс статистики
- Диагностика соединения: локальный порт, DNS, DC2/DC4, CloudFlare/Worker и SOCKS5
- Фильтры логов: ALL, DEBUG, INFO, WARN, ERROR, WS, SOCKS, CF, NET, TCP; отправка через «Поделиться»
- Автоперезапуск прокси при сбое (watchdog)
- Языки интерфейса: русский, английский, белорусский, казахский
- Автопроверка обновлений и загрузка APK
- Экспорт и импорт настроек в JSON
- Тема оформления: авто, светлая, тёмная
- Анимации переходов: слайд, затухание, выкл; экономия при заряде ≤10%
- Подробное логирование, лимит размера лога и автоочистка (от 1 секунды)
- Экспорт логов и краш-дампов
- FAQ с пошаговой инструкцией по подключению Telegram
- Подсказка о добавлении плитки для MIUI, Xiaomi и HyperOS

## Скриншоты

![Подключение](screenshots/01-connection-ru.png)

| Статистика трафика | Сервера |
|:---:|:---:|
| ![Статистика трафика](screenshots/02-traffic-stats-ru.png) | ![Сервера](screenshots/03-servers-ru.png) |

| Логи | Диагностика |
|:---:|:---:|
| ![Логи](screenshots/04-logs-ru.png) | ![Диагностика](screenshots/05-diagnostics-ru.png) |

| Профили сети | Подсказка для MIUI |
|:---:|:---:|
| ![Профили сети](screenshots/06-settings-profiles-ru.png) | ![Подсказка для MIUI](screenshots/07-settings-miui-hint-ru.png) |

## Установка

1. Скачайте APK из [раздела Releases](https://github.com/elowerspec/tg-ws-proxy-apps/releases/latest).
2. Разрешите установку из неизвестных источников, если Android попросит.
3. Установите и откройте приложение.

Требования: Android 8.0 (API 26) и выше.

## Использование

1. Выберите режим: **MTProto** или **SOCKS5**.
2. При необходимости настройте сервера, CloudFlare, Worker и правила DC → IP.
3. Включите прокси. Если добавлена плитка «TG WS Proxy», прокси можно включать и выключать из шторки уведомлений.
4. В Telegram укажите прокси:
   - MTProto: `127.0.0.1:1443`
   - SOCKS5: `127.0.0.1:1080`

## Версия

Текущая версия: **1.4.3** (versionCode 9).

Список изменений доступен на [странице релиза](https://github.com/elowerspec/tg-ws-proxy-apps/releases/tag/v1.4.3) и в приложении: «Настройки» → «История обновлений».

## Лицензия

Разработка Android-приложения: **© 2026 elowerspec**. Приложение распространяется под лицензией **GNU General Public License v3.0 (GPLv3)** — полный текст в файле [LICENSE](LICENSE).

Этот проект является форком [tg-ws-proxy-android](https://github.com/amurcanov/tg-ws-proxy-android). Оригинальный код [tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) от Flowseal распространяется под лицензией **MIT**.
