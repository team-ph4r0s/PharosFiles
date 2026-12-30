<div align="center">

<p><img src="docs/assets/icons/files.png" width="96" height="96" alt="PharosFiles icon"></p>
# PharosFiles

**Open-source Android file manager: live PHRK02 vaults, DocumentsProvider, Recents, 30-day Trash, and encrypted archives**

<a href="#русская-версия"><img src="https://img.shields.io/badge/Русский-2E7D6F?style=for-the-badge" alt="Русская версия"></a>
<a href="#english-version"><img src="https://img.shields.io/badge/English-1D1D1F?style=for-the-badge" alt="English version"></a>
<a href="https://github.com/team-ph4r0s/PharosFiles/actions"><img src="https://img.shields.io/github/actions/workflow/status/team-ph4r0s/PharosFiles/android.yml?branch=main&style=for-the-badge&label=CI" alt="CI"></a>
<a href="https://github.com/team-ph4r0s/PharosFiles/releases"><img src="https://img.shields.io/github/v/release/team-ph4r0s/PharosFiles?style=for-the-badge&label=RELEASE" alt="Releases"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-315A9D?style=for-the-badge" alt="GPL-3.0-or-later"></a>
<a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/Support-Lava.top-9C580C?style=for-the-badge" alt="Support"></a>

<p>
<a href="https://github.com/team-ph4r0s/PharosFiles/releases/latest/download/app-files-standard-release.apk"><img src="https://img.shields.io/badge/Download-Standard%20APK-334155?style=for-the-badge" alt="Download Standard APK"></a>
<a href="https://github.com/team-ph4r0s/PharosFiles/releases/latest/download/app-files-offline-release.apk"><img src="https://img.shields.io/badge/Download-Offline%20APK-0B7550?style=for-the-badge" alt="Download Offline APK"></a>
<a href="https://github.com/team-ph4r0s/PharosFiles/releases"><img src="https://img.shields.io/badge/All-Releases-334155?style=for-the-badge" alt="All Releases"></a>
<a href="docs/EDITIONS.md"><img src="https://img.shields.io/badge/Standard%20vs%20Offline-EDITIONS.md-475569?style=for-the-badge" alt="Standard vs Offline"></a>
<a href="https://github.com/team-ph4r0s/PharosSuite"><img src="https://img.shields.io/badge/Full%20Suite-PharosSuite-1D1D1F?style=for-the-badge" alt="Full Suite Monorepo"></a>
</p>

<p><a href="https://github.com/team-ph4r0s/PharosFiles/releases"><strong>Releases</strong></a> · <a href="docs/EDITIONS.md"><strong>Editions</strong></a> · <a href="PRIVACY_POLICY.md"><strong>Privacy</strong></a> · <a href="SECURITY_AUDIT.md"><strong>Security Audit</strong></a> · <a href="CHANGELOG.md"><strong>Changelog</strong></a> · <a href="CONTRIBUTING.md"><strong>Contributing</strong></a> · <a href="https://github.com/team-ph4r0s/PharosSuite"><strong>Pharos Suite</strong></a> · <a href="https://app.lava.top/pharosteam"><strong>Support</strong></a></p>

</div>

<div align="center">

| File browser (light theme) | Encrypted vaults | Remote connections |
| :---: | :---: | :---: |
| <img src="docs/screenshots/files-browse.png" width="220" alt="PharosFiles - File browser (light theme)"> | <img src="docs/screenshots/files-vault.png" width="220" alt="PharosFiles - Encrypted vaults"> | <img src="docs/screenshots/files-remote.png" width="220" alt="PharosFiles - Remote connections"> |

</div>

---

<a id="русская-версия"></a>

## Русская версия

<p><a href="https://github.com/team-ph4r0s/PharosFiles/releases"><strong>Релизы</strong></a> · <a href="docs/EDITIONS.md"><strong>Редакции</strong></a> · <a href="PRIVACY_POLICY.md"><strong>Конфиденциальность</strong></a> · <a href="SECURITY_AUDIT.md"><strong>Аудит безопасности</strong></a> · <a href="CHANGELOG.md"><strong>Журнал изменений</strong></a> · <a href="CONTRIBUTING.md"><strong>Участие</strong></a> · <a href="https://github.com/team-ph4r0s/PharosSuite"><strong>Pharos Suite</strong></a> · <a href="https://app.lava.top/pharosteam"><strong>Поддержать</strong></a></p>

**PharosFiles** (`team.pharos.files`) — Открытый файловый менеджер для Android: живые хранилища PHRK02, DocumentsProvider, Недавние, 30-дневная корзина и шифрованные архивы.

PharosFiles — автономный файловый менеджер из открытого пакета Pharos Suite. Поддерживает центр «Недавние», категории, 30-дневную корзину, отменяемую очередь переноса, тома SD и USB OTG, опциональный доступ ко всем файлам (MANAGE_EXTERNAL_STORAGE) с резервом через SAF, живые зашифрованные хранилища каталогов PHRK02 в стиле Cryptomator с zero-plaintext DocumentsProvider, безопасные архивы ZIP и TAR, контейнеры .phvault (PHAR02 / PHAR03) и контрольные суммы SHA-256 / SHA-512.

<div align="center">

| Браузер файлов (светлая тема) | Шифрованные хранилища | Удалённые подключения |
| :---: | :---: | :---: |
| <img src="docs/screenshots/files-browse.png" width="220" alt="PharosFiles - Браузер файлов (светлая тема)"> | <img src="docs/screenshots/files-vault.png" width="220" alt="PharosFiles - Шифрованные хранилища"> | <img src="docs/screenshots/files-remote.png" width="220" alt="PharosFiles - Удалённые подключения"> |

</div>

### Основные возможности

- Живые шифрованные хранилища каталогов PHRK02 в стиле Cryptomator: реестр хранилищ, разблокировка по биометрии, автоблокировка, миграция старых архивов и zero-plaintext DocumentsProvider
- Центр «Недавние», категории файлов, полоса занятого места, навигация по пути, многовкладочный браузер, тома SD / USB OTG, 30-дневная корзина и отменяемая очередь переноса
- Опциональный доступ ко всем файлам (MANAGE_EXTERNAL_STORAGE) с полным резервным режимом через Android SAF
- Архивы ZIP и TAR с защитой от выхода за пределы каталога и шифрованные контейнеры .phvault (PHAR02 и PHAR03: AES-256-GCM, ГОСТ «Кузнечик» и каскад)
- Удалённые протоколы в редакции standard: SFTP, FTPS, FTP, WebDAV и SMB с SSH-ключами, проверкой хоста TOFU, TLS/SMB3-защитой и отдельной вкладкой «Сеть» (полностью исключены в offline)
- Безопасное открытие файлов через Arca, быстрый предпросмотр, проверка контрольных сумм SHA-256 / SHA-512 и живое переключение локали RU/EN с корректными формами множественного числа
- Полная автономная работа в редакции offline без сетевых разрешений и библиотек jsch, smbj, bcprov

### Редакции Standard и Offline

Полное сравнение доступно в [docs/EDITIONS.md](docs/EDITIONS.md).

| Редакция | Разрешения манифеста | Назначение |
| --- | --- | --- |
| `offline` | Без `INTERNET`, `ACCESS_NETWORK_STATE` и `USE_EXACT_ALARM`; опциональный `MANAGE_EXTERNAL_STORAGE` (с резервом через SAF) | Полностью локальная работа с локальными томами, SD/OTG и живыми хранилищами PHRK02 без доступа в сеть |
| `standard` | `INTERNET` и `ACCESS_NETWORK_STATE` для добровольных сетевых протоколов (SFTP/FTPS/FTP/WebDAV/SMB) и обновлений; опциональный `MANAGE_EXTERNAL_STORAGE` (с резервом через SAF); без `USE_EXACT_ALARM` | Локальные функции плюс удалённые подключения и проверка обновлений |

### E2EE-синхронизация и проверка обновлений (Zero-PII)

- Облачная E2EE-синхронизация в `standard` выключена по умолчанию: Google Drive (`appDataFolder`, OAuth 2.0 PKCE), Яндекс Диск (`app:/` или WebDAV), Nextcloud/WebDAV (обязательный TLS). Локальный экспорт/импорт `.phvault` и Proton Drive через Android SAF bridge доступны в обеих редакциях.
- Проверка обновлений в `standard` обращается только к публичному GitHub Releases API (HTTPS `GET`) без телеметрии, cookies и идентификаторов устройства. Интервал по умолчанию — **7 дней** (настраивается **7–30 дней**, ручная проверка или полное отключение). В `offline` сетевые запросы полностью отсутствуют.

> **Единый хаб и обновления (опционально):** установить и обновлять приложение можно вместе с остальным пакетом через **[PharosSuite](https://github.com/team-ph4r0s/PharosSuite)** ([скачать APK](https://github.com/team-ph4r0s/PharosSuite/releases/latest/download/app-suite-standard-release.apk)) — **даже редакция `offline` (без разрешения `INTERNET`) может обновляться через `PharosSuite`** с проверкой SHA-256 и сертификата подписи. Прямая загрузка APK из этого репозитория по-прежнему полностью поддерживается.

### Сборка и тестирование

Требования: JDK 17+, Android SDK (`compileSdk 36`, `targetSdk 36`, `minSdk 26`), Gradle Wrapper.

```bash
./gradlew :app-files:testStandardDebugUnitTest :app-files:testOfflineDebugUnitTest :app-files:assembleOfflineRelease
```

Дополнительные задачи:

```bash
./gradlew :app-files:assembleStandardRelease
./gradlew :app-files:lintStandardDebug
```

Параметры подписи передаются только через переменные окружения (`SIGNING_KEYSTORE_PATH`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`). Ключи и пароли нельзя коммитить в репозиторий.

### Проверка контрольных сумм и подписи релиза

```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --print-certs <apk>
```

Ожидаемый отпечаток SHA-256 публичного сертификата подписи релиза:

```text
C7:10:1F:23:D6:23:75:F7:3F:DB:CC:E8:18:C8:D0:6B:0E:DC:7C:B7:73:CB:58:A3:B1:DC:B4:E7:3C:92:3A:ED
```

### Непрерывная интеграция (CI)

Основной сборочный раннер — выделенный `[self-hosted, windows, x64, oneplus8pro]` с автоматическим резервированием на `ubuntu-latest` при недоступности. Проверки `pull_request` выполняются строго на `ubuntu-latest`.

### Лицензия, атрибуция (GPL-3.0 §7(b)) и поддержка

Проект распространяется по лицензии **GPL-3.0-or-later с дополнительными условиями Section 7(b)** — см. [LICENSE](LICENSE) и [NOTICE](NOTICE).

- Оригинальный монорепозиторий: [https://github.com/team-ph4r0s/PharosSuite](https://github.com/team-ph4r0s/PharosSuite)
- Аккаунты организации (2): @team-ph4r0s, @ph4r0s-team
- Разработчики (3): @Johnny-Wickky, @bezpaniki-arch, @ghostoftheeleven
- Форки, зеркала и производные работы должны сохранять уведомление об авторских правах, текст лицензии GPL-3.0-or-later, ссылку на оригинальный репозиторий и атрибуцию указанных аккаунтов и авторов.
- Добровольная поддержка (Lava.top): [https://app.lava.top/pharosteam](https://app.lava.top/pharosteam)

---

<a id="english-version"></a>

## English version

**PharosFiles** (`team.pharos.files`) — Open-source Android file manager: live PHRK02 vaults, DocumentsProvider, Recents, 30-day Trash, and encrypted archives.

PharosFiles is a standalone file manager from the open-source Pharos Suite. It provides a Recents hub, file categories, a 30-day Trash bin, a cancellable transfer queue, SD/USB OTG volume support, optional all-files access (MANAGE_EXTERNAL_STORAGE) with SAF fallback, Cryptomator-style live PHRK02 encrypted directory vaults exposed via a zero-plaintext DocumentsProvider, path-safe ZIP and TAR archive operations, encrypted .phvault containers (PHAR02 / PHAR03), and SHA-256 / SHA-512 checksum verification.

### Key Features

- Cryptomator-style live PHRK02 encrypted directory vaults: vault registry, biometric unlock, auto-lock, legacy migration, and zero-plaintext DocumentsProvider
- Recents hub, file categories, storage bar, breadcrumbs, multi-tab browser, SD / USB OTG volumes, 30-day Trash bin, and cancellable transfer queue
- Optional all-files access (MANAGE_EXTERNAL_STORAGE) with full Android SAF fallback
- Path-safe ZIP and TAR archive handling plus encrypted .phvault containers (PHAR02 and PHAR03: AES-256-GCM, GOST Kuznyechik, and cascade)
- Remote protocols in standard edition: SFTP, FTPS, FTP, WebDAV, and SMB with SSH keys, TOFU host verification, TLS/SMB3 hardening, and dedicated Network tab (omitted in offline)
- Arca-verified safe file opening, quick preview, SHA-256 / SHA-512 checksum verification, and live RU/EN locale switching with proper plural forms
- Fully local operation in the offline edition with zero network permissions and no jsch, smbj, or bcprov libraries

### Standard vs Offline Editions

See [docs/EDITIONS.md](docs/EDITIONS.md) for the full comparison.

| Edition | Manifest Permissions | Intended Use |
| --- | --- | --- |
| `offline` | No `INTERNET`, `ACCESS_NETWORK_STATE`, or `USE_EXACT_ALARM`; optional `MANAGE_EXTERNAL_STORAGE` (with SAF fallback) | Strictly local storage, SD/OTG, and live PHRK02 vaults with zero network access |
| `standard` | `INTERNET` and `ACCESS_NETWORK_STATE` for opt-in remote protocols (SFTP/FTPS/FTP/WebDAV/SMB) and update checks; optional `MANAGE_EXTERNAL_STORAGE` (with SAF fallback); no `USE_EXACT_ALARM` | Local features plus remote network shares and release update checker |

### E2EE Sync and Zero-PII Update Checker

- Opt-in E2EE cloud sync in `standard` is off by default: Google Drive (`appDataFolder`, OAuth 2.0 PKCE), Yandex Disk (`app:/` or WebDAV), and Nextcloud/WebDAV (TLS required). Local `.phvault` export/import and Proton Drive via the Android SAF bridge work in both editions.
- The `standard` update checker sends a minimal HTTPS `GET` to the public GitHub Releases API with zero telemetry, cookies, or device identifiers. Interval defaults to **7 days** (configurable **7–30 days**, manual check, or completely off). Completely absent in `offline`.

> **Optional unified hub & verified updates:** you can install and update this app alongside the rest of the suite through **[PharosSuite](https://github.com/team-ph4r0s/PharosSuite)** ([download APK](https://github.com/team-ph4r0s/PharosSuite/releases/latest/download/app-suite-standard-release.apk)) — **even the `offline` edition (zero `INTERNET` permission) can be updated through `PharosSuite`** with SHA-256 and signing-certificate verification. Direct standalone downloads from this repository remain fully supported.

### Build and Test

Requirements: JDK 17+, Android SDK (`compileSdk 36`, `targetSdk 36`, `minSdk 26`), Gradle Wrapper.

```bash
./gradlew :app-files:testStandardDebugUnitTest :app-files:testOfflineDebugUnitTest :app-files:assembleOfflineRelease
```

Additional tasks:

```bash
./gradlew :app-files:assembleStandardRelease
./gradlew :app-files:lintStandardDebug
```

Release signing credentials are supplied exclusively via environment variables (`SIGNING_KEYSTORE_PATH`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`). Keystores and passwords must never be committed.

### Checksum and Signing Verification

```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --print-certs <apk>
```

Expected public release signing certificate SHA-256 fingerprint:

```text
C7:10:1F:23:D6:23:75:F7:3F:DB:CC:E8:18:C8:D0:6B:0E:DC:7C:B7:73:CB:58:A3:B1:DC:B4:E7:3C:92:3A:ED
```

### Continuous Integration (CI)

Primary runner: dedicated `[self-hosted, windows, x64, oneplus8pro]` with automatic failover to `ubuntu-latest` when unavailable. All `pull_request` jobs run strictly on `ubuntu-latest`.

### License, Attribution (GPL-3.0 §7(b)), and Support

This project is licensed under **GPL-3.0-or-later with Section 7(b) Additional Terms** — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

- Original monorepo: [https://github.com/team-ph4r0s/PharosSuite](https://github.com/team-ph4r0s/PharosSuite)
- Organization accounts (2): @team-ph4r0s, @ph4r0s-team
- Developers (3): @Johnny-Wickky, @bezpaniki-arch, @ghostoftheeleven
- Forks, mirrors, and derivative works must preserve the copyright notice, the GPL-3.0-or-later license text, the original repository URL, and attribution to the listed accounts and developers.
- Voluntary support (Lava.top): [https://app.lava.top/pharosteam](https://app.lava.top/pharosteam)
