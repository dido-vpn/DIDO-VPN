<div align="center">

# 🛡️ DIDO VPN

**Современный Android-клиент для зашифрованных сетевых туннелей на базе Xray-core**

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/dido-vpn/DIDO-VPN/releases/latest)
[![Core](https://img.shields.io/badge/Core-Xray--core-0EA5E9?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/XTLS/Xray-core)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Release](https://img.shields.io/github/v/release/dido-vpn/DIDO-VPN?style=for-the-badge&label=Latest&color=10B981)](https://github.com/dido-vpn/DIDO-VPN/releases/latest)

[📥 Скачать APK](https://github.com/dido-vpn/DIDO-VPN/releases/latest) • [✨ Возможности](#-основные-возможности) • [⚙️ Ядро](#%EF%B8%8F-архитектура-и-ядро) • [🇬🇧 English](#-english-overview)

</div>

---

> [!IMPORTANT]
> **DIDO VPN** — это исключительно клиентское приложение. Оно **не содержит встроенных серверов, подписок или прокси-ключей** — все конфигурации добавляются и управляются пользователем самостоятельно.

---

## ⚙️ Архитектура и ядро

| Компонент | Технология |
| :--- | :--- |
| 🚀 **Сетевое ядро** | [Xray-core](https://github.com/XTLS/Xray-core) (`AndroidLibXrayLite`) |
| 🔐 **Туннель** | Системный Android `VpnService` (TUN-интерфейс) |
| 📱 **Платформа** | Android 8.0+ (API 26+), `arm64-v8a` |
| 🎨 **Интерфейс** | Kotlin, Jetpack Compose, Material 3 |
| 💾 **Хранилище** | Локально на устройстве (Room + DataStore), без телеметрии |

---

## ✨ Основные возможности

### 🌐 Поддерживаемые протоколы
- **Протоколы:** `VLESS` (TLS / XTLS-Vision / REALITY), `VMess`, `Trojan`, `Shadowsocks`, `Hysteria2`
- **Транспорты:** `TCP`, `WebSocket (WS)`, `gRPC`, `XHTTP / HTTPUpgrade`

### 🔗 Подписки и импорт
- 📋 Импорт по URL-подписке, из буфера обмена, через **QR-код** и deep-link
- 📊 Отображение остатка трафика и срока действия подписки
- ⏱️ Автоматическое обновление подписок по расписанию
- 💼 Резервное копирование и восстановление настроек в **JSON**

### 🧭 Умная маршрутизация и сеть
- 🧩 **Split Tunneling** — выбор отдельных приложений для обхода или работы через туннель
- 📜 Пользовательские правила **Direct / Proxy / Block** и обход локальной сети (LAN)
- 🗺️ Базы **GeoIP / GeoSite** с удобным обновлением
- 🛠️ Гибкие сетевые параметры: свой **DNS**, **IPv6**, **Fragment**, **Mux**, фильтрация QUIC и рекламных доменов

### ⚡ Стабильность и диагностика
- 📡 Реальный тест задержки (**Ping**) и автовыбор самого быстрого узла
- 🔄 **Auto-Failover** и умное переключение при смене **Wi-Fi / мобильной сети**
- 🛡️ **Kill Switch**, автозапуск при загрузке и рекомендации для стабильной работы в фоне на прошивках OEM (Xiaomi, Honor/Huawei, Samsung, OPPO, Vivo и др.)
- 📈 График скорости в реальном времени, история сессий, журнал событий и встроенная диагностика

### 🎨 Дизайн и комфорт
- 🌗 Адаптация под **Тёмную** и **Светлую** темы оформления
- 🌍 Поддержка **русского** и **английского** языков
- 🔔 Уведомление о выходе новых версий через GitHub Releases со скачиванием через системный браузер

---

## 📥 Установка

1. Откройте страницу **[последнего релиза](https://github.com/dido-vpn/DIDO-VPN/releases/latest)**.
2. Скачайте файл **`DIDO-VPN.apk`**.
3. Установите приложение на смартфон или планшет с **Android 8.0+**.

---

## 🔒 Приватность

Приложение **не собирает аналитику, идентификаторы или личные данные** и не отправляет информацию сторонним сервисам. Все конфигурации, правила маршрутизации и статистика трафика хранятся только локально на вашем устройстве.

---

## ⚖️ Отказ от ответственности (Disclaimer)

Программное обеспечение предоставляется **«как есть» (AS IS)** исключительно для защиты сетевых подключений, удалённого доступа, тестирования сетей и изучения современных протоколов. Разработчики не предоставляют серверную инфраструктуру и не несут ответственности за действия конечных пользователей. Используйте приложение в соответствии с законодательством вашей страны.

---

## 🇬🇧 English Overview

**DIDO VPN** is a modern, client-side Android network utility powered by **Xray-core** (`AndroidLibXrayLite`) for managing user-provided encrypted tunnel configurations.

- **Protocols:** VLESS (TLS / XTLS-Vision / REALITY), VMess, Trojan, Shadowsocks, Hysteria2
- **Highlights:** URL/QR/clipboard import, scheduled subscription updates, per-app Split Tunneling, custom Direct/Proxy/Block rules, GeoIP/GeoSite updates, real latency testing, Auto-Failover, Smart Network Switch, live traffic charts, Dark & Light themes, RU/EN localization, and in-app GitHub Releases update notifications.
- **Privacy & Compliance:** Contains **no built-in servers or subscriptions** and collects zero telemetry. Intended solely for lawful network privacy, remote access, and diagnostics.
