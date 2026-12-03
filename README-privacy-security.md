# Приватность и безопасность

Модули для Magisk / KernelSU: сертификаты и доверие, скриншоты и FLAG_SECURE, приватность и подмена идентификаторов, сетевая безопасность.

## Сертификаты и доверие

- **[Always Trust User Certificates](https://github.com/NVISOsecurity/AlwaysTrustUserCerts)** — Копирует пользовательские CA-сертификаты в системное хранилище, чтобы им доверяли все приложения (Android 7–16).
- **[Move Certificate](https://github.com/ys1231/MoveCertificate)** — Переносит пользовательские сертификаты в системное хранилище на Android 7–16.
- **[Custom Certificate Authorities](https://github.com/Magisk-Modules-Alt-Repo/custom-certificate-authorities)** — Переносит установленные пользователем CA в системное хранилище.
- **[Custom Certificates](https://github.com/YujiaCheng1996/custom-certificates)** — Добавляет пользовательские сертификаты в системное хранилище.
- **[CertBridge](https://github.com/Eikeitsu/CertBridge)** — Объединяет сертификаты Reqable, ProxyPin и свои PEM в системное хранилище без перезаписи системного раздела; WebUI.
- **[TrustAnyCert](https://github.com/gorkemgun/TrustAnyCert)** — Устанавливает CA-сертификаты в системное хранилище из WebUI, включая обход APEX на Android 14+.
- **[Cert-Fixer](https://github.com/pwnlogs/cert-fixer)** — Устанавливает пользовательские CA в системное хранилище сертификатов Android.
- **[Zygisk Cacerts](https://github.com/vvb2060/zygisk_cacerts)** — Заменяет локальное хранилище корневых сертификатов списком CA из AOSP.
- **[adguardcert](https://github.com/AdguardTeam/adguardcert)** — Позволяет использовать HTTPS-фильтрацию AdGuard для всех приложений.

## Скриншоты и FLAG_SECURE

- **[Android-FlagSecure-Disabler](https://github.com/BlassGO/Android-FlagSecure-Disabler)** — Отключает ограничения secure-window и наблюдателей скриншотов, с обходным решением для DRM.
- **[NoShot Zygisk](https://github.com/LyraVoid/NoShot)** — Снимает ограничения FLAG_SECURE на скриншоты для выбранных приложений (Zygisk).
- **[ih8SecureLock](https://github.com/j-hc/ih8SecureLock)** — Не даёт приложениям блокировать или обнаруживать скриншоты (Zygisk).
- **[Flag Secure Patcher](https://github.com/j-hc/FlagSecurePatcher)** — Патчит services.jar на устройстве, отключая ограничения на скриншоты и слушатели (архивный).
- **[Simple Flag Secure](https://github.com/ShivamXD6/Simple-Flag-Secure)** — Обходит ограничения на скриншоты и скрывает их обнаружение.
- **[Smali Patcher Reborn](https://github.com/saadnahid7/SmaliPatcherReborn)** — Патчит services.jar: скрывает флаг mock-location, разрешает скриншоты в защищённых окнах и др. (Android 10–17).

## Приватность и идентификаторы

- **[DoppId](https://github.com/andrielc/doppid)** — Даёт выбранным приложениям собственные рекламный ID, app set ID и Widevine device ID, остальные видят настоящие.
- **[Device Faker](https://github.com/Seyud/device_faker)** — Подменяет модель устройства отдельно для разных приложений (Zygisk).
- **[DeviceID/SSAID Changer](https://github.com/sidex15/deviceidchanger)** — Меняет SSAID и device ID через WebUI.
- **[DeviceSpoofLab](https://github.com/yubunus/DeviceSpoofLab-Magisk)** — Подменяет идентификаторы устройства и Android ID по приложениям через настраиваемый профиль; WebUI.
- **[Turn Off Sensors](https://github.com/KatelynTheStargazer/TurnOffSensors-Magisk)** — Отключает датчики устройства при запуске через сервис sensor_privacy.
- **[DuckMock](https://github.com/Bouteillepleine/DuckMock)** — Скрывает фиктивное местоположение (mock location) от всех приложений (Zygisk).
- **[Anti SafetyCore](https://github.com/Astoritin/AntiSafetyCore)** — Блокирует тихую установку Google Android System SafetyCore и Key Verifier, занимая имена пакетов.
- **[VPN Hide](https://github.com/okhsunrog/vpnhide)** — Скрывает VPN-подключения от выбранных приложений (LSPosed + ядро или Zygisk).
- **[microG Installer Revived Again](https://github.com/spacealtctrl/microg_installer_revived_again)** — Устанавливает компоненты microG и MapsV1 как привилегированные системные приложения.
- **[microg-play-store-workarounds](https://github.com/D3SOX/microg-play-store-workarounds)** — Инструменты Play Integrity, настоящего Play Store, приватности и происхождения установок для rooted-ROM на microG.

## Сетевая безопасность

- **[Net Switch](https://github.com/Rem01Gaming/net-switch)** — Блокирует доступ выбранных приложений в интернет.
- **[AFWall Boot AntiLeak](https://github.com/Magisk-Modules-Alt-Repo/AFWall-Boot-AntiLeak)** — Предотвращает доступ в интернет при загрузке до запуска и применения правил AFWall.
- **[SELinux Permissive](https://github.com/evdenis/selinux_permissive)** — Переключает SELinux в разрешающий режим.
- **[VTS Check Bypass](https://github.com/Magisk-Modules-Alt-Repo/vintf-bypass)** — Отключает проверки HAL и конфигурации ядра при загрузке.
