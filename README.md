# DIDO VPN

**DIDO VPN** — современный Android-клиент для настройки и управления зашифрованными сетевыми туннелями на базе открытого ядра **Xray-core**.

> **Важно:** Приложение является исключительно клиентским программным обеспечением. Оно **не содержит встроенных серверов, подписок или бесплатных прокси** — пользователь самостоятельно добавляет собственные конфигурации и управляет ими.

---

## Ядро и технологии

- **Сетевое ядро:** [Xray-core](https://github.com/XTLS/Xray-core) (`AndroidLibXrayLite`)
- **Туннелирование:** системный Android `VpnService` (TUN-интерфейс)
- **Платформа:** Android 8.0+ (API 26+), Kotlin, Jetpack Compose, Material 3
- **Хранение данных:** локально на устройстве (Room + Jetpack DataStore), без сбора аналитики и телеметрии

---

## Основные функции

### Поддерживаемые протоколы и транспорты
- **Протоколы:** VLESS (включая TLS / XTLS-Vision / REALITY), VMess, Trojan, Shadowsocks, Hysteria2
- **Транспорты:** TCP, WebSocket (WS), gRPC, XHTTP / HTTPUpgrade

### Управление конфигурациями и подписками
- Импорт конфигураций по ссылке подписки, из буфера обмена, через QR-код или deep-link
- Отображение лимитов трафика и срока действия подписок
- Автоматическое обновление подписок по расписанию
- Экспорт и импорт резервной копии настроек в формате JSON

### Маршрутизация и сеть
- **Раздельное туннелирование (Split Tunneling):** выбор отдельных приложений для обхода или направления через туннель
- **Правила маршрутизации:** пользовательские списки Direct / Proxy / Block, обход локальной сети (LAN)
- **Базы GeoIP / GeoSite:** встроенные базы маршрутизации с возможностью обновления
- **Расширенные сетевые параметры:** настройка DNS (DoH / системный / пользовательский), IPv6, Fragment, Mux, фильтрация рекламных доменов и QUIC

### Стабильность и диагностика
- Реальное измерение задержки (Ping) и автоматический выбор лучшего узла
- **Auto-Failover** и умное переключение при смене сети (Wi-Fi / мобильная связь)
- Поддержка **Kill Switch**, автозапуска при загрузке устройства и подсказки по фоновой работе на прошивках OEM (Xiaomi, Huawei/Honor, Samsung, OPPO, Vivo и др.)
- Статистика скорости в реальном времени, история сессий, журнал событий и встроенная диагностика

### Интерфейс и обновления
- Поддержка **Тёмной** и **Светлой** тем оформления
- Интерфейс на **русском** и **английском** языках
- Проверка новых релизов через GitHub Releases с переходом на скачивание в браузере

---

## Установка

1. Перейдите в раздел **[Releases](https://github.com/dido-vpn/DIDO-VPN/releases/latest)**.
2. Скачайте актуальный файл `DIDO-VPN.apk`.
3. Установите APK на устройство с Android 8.0 или выше.

---

## Приватность

DIDO VPN не собирает, не хранит и не передаёт персональные данные пользователя третьим лицам. Все конфигурации, правила маршрутизации и локальная статистика хранятся исключительно на вашем устройстве.

---

## Отказ от ответственности (Disclaimer)

Данное программное обеспечение предоставляется «как есть» (AS IS) исключительно для защиты сетевых соединений, удалённого доступа, диагностики и изучения современных сетевых протоколов. Разработчики не предоставляют сетевые серверы и не несут ответственности за способы использования приложения конечными пользователями. Пожалуйста, используйте приложение в соответствии с законодательством вашей страны.

---

# English Summary

**DIDO VPN** is a client-side Android network utility powered by **Xray-core** for managing user-provided proxy and tunnel configurations.

- **Core:** Xray-core (`AndroidLibXrayLite`) + Android `VpnService`
- **Protocols:** VLESS (TLS / Vision / REALITY), VMess, Trojan, Shadowsocks, Hysteria2
- **Key Features:** URL/QR/clipboard subscription import, real ping testing, Split Tunneling per app, custom Direct/Proxy/Block routing rules, GeoIP/GeoSite database updates, custom DNS, Fragment/Mux, live traffic & session stats, diagnostics, Dark/Light themes, RU/EN localization, and GitHub Releases update checker.
- **Privacy & Disclaimer:** This app bundles **no built-in servers or subscriptions** and collects no telemetry. Users must supply their own configurations and comply with all applicable local laws.
