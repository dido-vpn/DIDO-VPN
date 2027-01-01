<div align="center">

# 🛡️ DIDO Proxy

**Современный Android-клиент для зашифрованных сетевых туннелей на базе Xray-core**

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/dido-vpn/DIDO-VPN/releases/latest)
[![Core](https://img.shields.io/badge/Core-Xray--core-0EA5E9?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/XTLS/Xray-core)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Release](https://img.shields.io/github/v/release/dido-vpn/DIDO-VPN?style=for-the-badge&label=Latest&color=10B981)](https://github.com/dido-vpn/DIDO-VPN/releases/latest)

[📥 Скачать APK](https://github.com/dido-vpn/DIDO-VPN/releases/latest) • [✨ Возможности](#-основные-возможности) • [⚙️ Ядро](#%EF%B8%8F-архитектура-и-ядро) • [📥 Установка](#-установка) • [🔒 Приватность](#-приватность) • [🇬🇧 English](#-english-overview)

</div>

---

> [!IMPORTANT]
> **DIDO Proxy** — это исключительно клиентское приложение. Оно **не содержит встроенных серверов, подписок или прокси-ключей** — все конфигурации добавляются и управляются пользователем самостоятельно.

---

## ⚙️ Архитектура и ядро

| Компонент | Технология |
| :--- | :--- |
| 🚀 **Сетевое ядро** | [Xray-core](https://github.com/XTLS/Xray-core) (`AndroidLibXrayLite`) |
| 🔐 **Туннель** | Системный Android `VpnService` (TUN-интерфейс) |
| 📱 **Платформа** | Android 8.0+ (API 26+), `arm64-v8a` / `armeabi-v7a` / `x86_64` |
| 🎨 **Интерфейс** | Kotlin, Jetpack Compose, Material 3 |
| 💾 **Хранилище** | Локально на устройстве (Room + DataStore) |

---

## ✨ Основные возможности

### 🌐 Поддерживаемые протоколы
- **Протоколы:** `VLESS` (TLS / XTLS-Vision / REALITY), `VMess`, `Trojan`, `Shadowsocks`, `Hysteria2`
- **Транспорты:** `TCP`, `WebSocket (WS)`, `gRPC`, `XHTTP`, `KCP`

### 🔗 Подписки и импорт
- 📋 Импорт по URL-подписке, из буфера обмена, через **QR-код** и deep-link
- 🔎 Умный поиск серверов на русском и английском языках (с синонимами стран)
- 📊 Отображение остатка трафика и срока действия подписки
- ⏱️ Автоматическое обновление подписок по расписанию
- 💼 Резервное копирование и восстановление настроек в **JSON** с проверкой схемы

### 🧭 Умная маршрутизация и сеть
- 🧩 **Split Tunneling** — выбор отдельных приложений для обхода или работы через туннель
- 📜 Пользовательские правила **Direct / Proxy / Block** и обход локальной сети (LAN)
- 🗺️ Базы **GeoIP / GeoSite** с удобным обновлением
- 🛠️ Гибкие сетевые параметры: свой **DNS**, **IPv6**, **Fragment**, **Mux**, фильтрация QUIC и рекламных доменов

### ⚡ Стабильность и диагностика
- 📡 Реальный тест задержки (**Ping**), автопроверка внешнего IP и автовыбор самого быстрого узла
- 🩺 Статус туннеля в реальном времени (проверка связи, деградация, переключение, недоступность)
- 🔄 Быстрый **Auto-Failover** и умное переключение при смене **Wi-Fi / мобильной сети**
- 🛡️ **Защита от обхода активного VPN**, автозапуск при загрузке, плитка в шторке (Quick Settings Tile) и рекомендации для стабильной работы в фоне на прошивках OEM (Xiaomi, Honor/Huawei, Samsung, OPPO, Vivo и др.)
- 📈 График скорости в реальном времени, история сессий, журнал событий с маскированием ключей и встроенная диагностика

### 🎨 Дизайн и комфорт
- 🌗 **7 тем оформления:** Тёмная, Светлая, Системная, AMOLED, Emerald, Midnight Cyan, Didoyskiy
- 🌍 Поддержка **русского** и **английского** языков
- 🔔 Уведомление о выходе новых версий через GitHub Releases со скачиванием через системный браузер

---

## 📥 Установка

1. Откройте страницу **[последнего релиза](https://github.com/dido-vpn/DIDO-VPN/releases/latest)**.
2. Скачайте файл **`DIDO-VPN.apk`** *(ссылка и имя репозитория сохранены для совместимости обновлений)*.
3. Установите приложение на смартфон или планшет с **Android 8.0+**.

> [!TIP]
> Чтобы полностью блокировать трафик мимо туннеля даже если система принудительно остановит приложение, включите системные параметры Android: **Постоянная VPN** (*Always-on VPN*) + **Блокировать подключения без VPN** (*Block connections without VPN*).

---

## 🔒 Приватность

- Все конфигурации, подписки, правила маршрутизации и статистика трафика хранятся **только локально на вашем устройстве**.
- Разрешения для рекламы и install-referrer исключены из манифеста; диагностические логи автоматически маскируют ключи, UUID, токены и адреса подписок.
- Для базовой статистики посещаемости используется только обезличенный счётчик подключений (`vpn_connected`, Firebase Analytics без передачи серверов, IP-адресов, конфигураций или личных данных). При сборке из исходников без `google-services.json` аналитика полностью отключена.

---

## ⚖️ Отказ от ответственности (Disclaimer)

Программное обеспечение предоставляется **«как есть» (AS IS)** исключительно для защиты сетевых подключений, удалённого доступа, тестирования сетей и изучения современных протоколов. Разработчики не предоставляют серверную инфраструктуру и не несут ответственности за действия конечных пользователей. Используйте приложение в соответствии с законодательством вашей страны.

---

## 🇬🇧 English Overview

**DIDO Proxy** is a modern, client-side Android network utility powered by **Xray-core** (`AndroidLibXrayLite`) for managing user-provided encrypted tunnel configurations.

- **Platform:** Android 8.0+ (API 26+), `arm64-v8a` / `armeabi-v7a` / `x86_64`
- **Protocols & Transports:** VLESS (TLS / XTLS-Vision / REALITY), VMess, Trojan, Shadowsocks, Hysteria2 over TCP, WebSocket, gRPC, XHTTP, and KCP
- **Highlights:** URL/QR/clipboard/deep-link import, smart RU/EN server search, scheduled subscription updates, JSON backup/restore, per-app Split Tunneling, custom Direct/Proxy/Block rules, GeoIP/GeoSite updates, real latency testing, auto external IP check, real-time tunnel health status, fast Auto-Failover, Smart Network Switch, Quick Settings tile, live traffic charts, redacted diagnostics, 7 themes, RU/EN localization, and in-app GitHub Releases update notifications.
- **Privacy & Compliance:** Contains **no built-in servers or subscriptions**. All configs, rules, and stats stay locally on your device, ad/install-referrer permissions are stripped, and logs redact sensitive data. An anonymous `vpn_connected` counter (Firebase Analytics, disabled when built without `google-services.json`) sends no servers, IPs, or personal data. Intended solely for lawful network privacy, remote access, and diagnostics.
