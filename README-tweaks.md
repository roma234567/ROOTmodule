# Твики

Модули для Magisk / KernelSU: системные твики, управление приложениями и пакетами, деблоат, модификации приложений и твики для конкретных производителей.

## Системные твики

- **[VBMeta Disguiser](https://github.com/Astoritin/VBMetaDisguiser)** — Подменяет свойства verified boot, не меняя результаты аппаратной аттестации.
- **[CarOS Profile Switcher](https://github.com/Doezer/CarOS-Profile-Switcher)** — Переключает Wi-Fi, Bluetooth, мобильные данные, лимит CPU и энергосбережение между профилями Android Auto, с режимом парковки.
- **[Multi Userui Enabler](https://github.com/InsertX2k/multiuseruienabler)** — Пытается включить интерфейс многопользовательского режима.
- **[Disable Low Ram Flag](https://github.com/Magisk-Modules-Alt-Repo/disable-low-ram)** — Отключает флаг Low-RAM на устройствах Android Go.
- **[Hide UserDebug, Test-Keys and LineageOS](https://github.com/Magisk-Modules-Alt-Repo/ezme-nodebug)** — Меняет некоторые свойства и скрывает свойства LineageOS.
- **[Space saving Ahead-of-Time](https://github.com/Magisk-Modules-Alt-Repo/ezme-dex-space)** — Меняет параметры компиляции dex2oat для экономии места, а не скорости.
- **[Off Tombstoned](https://github.com/LeanxModulostk/Off-Tombstoned)** — Отключает процесс tombstoned, создающий отчёты о сбоях в фоне.
- **[Silent Logs](https://github.com/LeanxModulostk/SilentLogs)** — Отключает все системные логи.
- **[Small Battery](https://github.com/LeanxModulostk/SmallBattery)** — Заставляет систему считать, что батарея меньше, чтобы точнее калибровать уровень заряда.
- **[NoStorageRestrict](https://github.com/Magisk-Modules-Alt-Repo/NoStorageRestrict)** — Снимает ограничение на выбор некоторых папок (например, Downloads) в системном выборе файлов.
- **[Remove /proc/stat restriction](https://github.com/Young-Lord/NoProcStatRestriction)** — Снимает ограничение на чтение /proc/stat на Android 8+.
- **[AppDataIsolation Legacy Support](https://github.com/Magisk-Modules-Alt-Repo/data_isolation_support)** — Включает изоляцию /data/data на старых версиях Android (до Android 10).
- **[Process Monitor Tool](https://github.com/Magisk-Modules-Alt-Repo/magisk_proc_monitor)** — Позволяет модулям запускать скрипты при старте процесса приложения.
- **[Frozen Magisk app](https://github.com/Magisk-Modules-Alt-Repo/frozen_magisk_app)** — Динамически замораживает приложение Magisk (нужен Process Monitor Tool).
- **[Vendor prop updater](https://github.com/Magisk-Modules-Alt-Repo/vendor-prop)** — Синхронизирует дату патча vendor prop с датой патча системы.
- **[Overlay Mount Fix](https://github.com/Magisk-Modules-Repo/overlayfix)** — Исправляет проблемы монтирования overlay, конфликтующие с Magisk (часто с /product).
- **[Systemless TZData](https://github.com/Magisk-Modules-Repo/Systemless_TZData)** — Системно обновляет файл часовых поясов (tzdata) ROM.
- **[Magisk Autoboot](https://github.com/anasfanani/magisk-autoboot)** — Включает автоматическую загрузку устройства при подключении USB/зарядного устройства.
- **[Magisk Captive Control](https://github.com/Magisk-Modules-Alt-Repo/Magisk-Captive-Control)** — Управление (изменение/отключение) обнаружением captive-порталов в Android.
- **[MacRandomizationEnabler](https://github.com/Magisk-Modules-Alt-Repo/MacRandomizationEnabler)** — Включает рандомизацию MAC-адреса, если она отключена на устройстве.
- **[NFC Screen Off](https://github.com/Magisk-Modules-Repo/NfcScreenOff)** — Чтение NFC-меток при выключенном экране; отключает звук обнаружения метки.
- **[Miracast Enabler](https://github.com/Magisk-Modules-Repo/miracast-enabler)** — Включает Miracast на Android 9 (проверено на Pixel).
- **[PS4 Remote Play Enabler](https://github.com/Magisk-Modules-Repo/PS4RE)** — Включает PS4 Remote Play из Play Store на не-Sony устройствах.
- **[Disable screenshot and camera sounds](https://github.com/Magisk-Modules-Repo/disable-screenshot-camera-sounds)** — Системно отключает звуки скриншота и камеры.
- **[Writable MicroSD](https://github.com/Magisk-Modules-Alt-Repo/kaina)** — Разрешает приложениям с WRITE_EXTERNAL_STORAGE читать и писать на MicroSD-карту.
- **[Vold — exFAT/NTFS/EXT4/F2FS Support](https://github.com/Magisk-Modules-Repo/vold-posix)** — Добавляет поддержку exFAT/NTFS/EXT4/F2FS для внешней SD-карты на AOSP-подобных системах.
- **[Block OTA Update](https://github.com/manhgdev/Block-OTA-Update)** — Блокирует запросы системных обновлений и фоновую загрузку OTA на Pixel.
- **[TWRP A/B Retention Script](https://github.com/Magisk-Modules-Repo/twrp-keep)** — Сохраняет TWRP после OTA-обновления на устройствах A/B.
- **[OxygenOS 16 OTA Blocker](https://github.com/Magisk-Modules-Alt-Repo/oxygenos16-ota-blocker)** — Отключаемый блокировщик OTA-обновлений для OxygenOS 16.
- **[OxygenOS 16 OTA Remover](https://github.com/crankshift/oxygenos-ota-remover)** — Удаляет компоненты OTA-обновлений из OxygenOS 16.
- **[Disable GPSU APEX Updates](https://github.com/dyrok/disable-gpsu-bootloops)** — Предотвращает бутлупы из-за обновлений APEX Google Play System Update на старых Exynos-устройствах (S9/Note 9).
- **[G-News Control](https://github.com/mango0oo/G-News-Control)** — Управление лентой Google News на главном экране.
- **[liboemcrypto Disabler](https://github.com/Anonym0usWork1221/liboemcrypto-disabler)** — Отключает OEM-библиотеку Widevine (liboemcrypto.so), устраняя детекцию рута по Widevine и чиня DRM-приложения (Crunchyroll, HBO Max).
- **[Magisk DRM Disabler](https://github.com/Magisk-Modules-Alt-Repo/Magisk-DRM-Disabler)** — Системно устраняет DRM в Android (зеркало с GitLab).
- **[Android Auto Systemizer](https://github.com/antoniomalheirs/AndroidAuto_Systemizer)** — Системно устанавливает Android Auto как привилегированное приложение (priv-app) через overlay.

## Управление приложениями и пакетами

- **[Zygisk Detach](https://github.com/j-hc/zygisk-detach)** — Отключает обновление выбранных приложений из Play Store (хуки Binder).
- **[play-detach](https://github.com/nikakvo/play-detach)** — Zygisk-модуль, запрещающий Play Store обновлять выбранные приложения; WebUI с иконками, без перезагрузки.
- **[Detach](https://github.com/Magisk-Modules-Repo/Detach)** — Отключает ссылки на магазин для приложений, готовых к темам (порт модуля hinxnz).
- **[AlterInstaller](https://github.com/chenxiaolong/AlterInstaller)** — Подменяет поля установщика пакетного менеджера, обходя ограничения установки.
- **[VD-Installer](https://github.com/VD171/VD-Installer)** — Устанавливает одиночные, пакетные и split APK (xapk/apkm/apks) из WebUI, с переключателем проверки Play Protect и подменой источника установки.
- **[pm-install-from-anywhere](https://github.com/1ndevelopment/pm-install-from-anywhere)** — Позволяет утилите pm устанавливать APK из любого пути файловой системы, ослабляя правила SELinux.
- **[Auto Uninstaller](https://github.com/meerazi/auto-uninstaller)** — Автоматически удаляет приложения из чёрного списка.
- **[App Systemizer (Terminal Emulator)](https://github.com/Magisk-Modules-Repo/terminal_systemizer)** — Превращает пользовательские приложения в системные системно, через терминал.
- **[xmlpak-RE](https://github.com/rushiranpise/xmlpak-RE)** — Позволяет скачивать и устанавливать вендорские приложения из Google Play.
- **[F-Droid Privileged Extension](https://github.com/Magisk-Modules-Repo/Fdroid-Priv)** — Системно устанавливает привилегированное расширение F-Droid.
- **[Dialer Framework for Google Phone](https://github.com/Magisk-Modules-Repo/GoogleDialerFramework)** — Фреймворк для установки Google Dialer (Google Телефон) на Android.
- **[ARCore/Playground Patcher](https://github.com/Magisk-Modules-Repo/ARCore_enabler)** — Включает поддержку ARCore на неподдерживаемых устройствах и позволяет устанавливать пакеты Playground.

## Деблоат

- **[System App Nuker](https://github.com/ChiseWaguri/systemapp_nuker)** — Удаляет системные приложения через WebUI.
- **[Scalpel](https://github.com/Enginex0/Scalpel)** — Удаляет системные приложения и переводит пользовательские в системные через WebUI.
- **[Systemless Debloater](https://github.com/zgfg/SystemlessDebloater)** — Выбор и системное удаление предустановленных системных приложений (SAR, dynamic partitions, до Android 13).
- **[Debloater (Terminal Emulator)](https://github.com/Magisk-Modules-Repo/terminal_debloater)** — Системный деблоат через терминал с выбором приложений для каждого устройства.

## Модификации приложений

- **[ReVanced Extended](https://github.com/NoName-exe/revanced-extended)** — Сборка пропатченных YouTube и YouTube Music для root и non-root.
- **[ReVanced Magisk Module by j-hc](https://github.com/j-hc/revanced-magisk-module)** — Сборщик пропатченных приложений в виде модулей и APK (ReVanced и совместимые патчи).
- **[revancex](https://github.com/thunderkex/revancex)** — Быстрый патчер и оркестратор для ReVanced/Morphe: модули Magisk и KernelSU с WebUI.
- **[GPhotosUnlimited](https://github.com/Rev4N1/GPhotosUnlimited)** — Подменяет идентификатор устройства на Pixel в Google Фото, меняя условия резервного копирования.
- **[FingerprintPay](https://github.com/eritpchy/FingerprintPay)** — Включает оплату по отпечатку в WeChat, Alipay, Taobao, QQ и UnionPay (Magisk + LSPosed).

## Xiaomi (MIUI / HyperOS)

- **[Hyper Unlocked](https://github.com/ukriu/HyperUnlocked)** — Включает выбранные функции камеры, дисплея и интерфейса на MIUI и HyperOS.
- **[HyperOS Accessibility Fix](https://github.com/chkndrp/hyperos-accessibility-fix)** — Не даёт HyperOS случайно отключать службы доступности.
- **[XApps](https://github.com/Leekin2/XApps)** — Объединяет твики Google, безопасности и уведомлений для HyperOS China ROM в одном модуле и LSPosed-приложении (Android 15+).
- **[XGoogle](https://github.com/Leekin2/XGoogle)** — Привносит вызов Google Assistant/Gemini кнопкой питания, Circle to Search, Hey Google, Google Lens и Android Auto.
- **[MI Screen HDR Enhanced](https://github.com/TIMENEXSakura/MI-Screen-HDR-Enhanced)** — Сохраняет данные яркости HDR на скриншотах Xiaomi после предпросмотра, обрезки и экспорта.
- **[DisableMiFontOverlay](https://github.com/YuKongA/DisableMiFontOverlay)** — Отключает наложение шрифтов Xiaomi (Zygisk-модуль).
- **[XiaomiPlayStoreFix](https://github.com/leapdragon/XiaomiPlayStoreFix)** — Исправляет сбои, зависания загрузок и высокую нагрузку CPU в Google Play на Xiaomi/Redmi/POCO (HyperOS/MIUI).
- **[ANXCameraT](https://github.com/h1toru/ANXCameraT)** — Порт камеры MIUI (ANXCamera) для AOSP на Android 12–14.

## Samsung (One UI)

- **[Samsung DeX Standalone Mode](https://github.com/supermarsx/magisk-samsung-dex-standalone-mode)** — Системно включает автономный режим Samsung DeX.
- **[Bluetooth Library Patcher](https://github.com/Magisk-Modules-Repo/BluetoothLibraryPatcher)** — Предотвращает потерю сопряжений Bluetooth после перезагрузки или режима полёта на rooted-устройствах Samsung (архивный).
- **[libsecure_storage companion](https://github.com/Magisk-Modules-Repo/libsecure_storage)** — Модифицированные системные библиотеки для сохранения сопряжений Bluetooth на rooted-устройствах Samsung.

## OnePlus / OPPO / Realme

- **[OnePlus 8 Series & 9R Camera Unlocker](https://github.com/Magisk-Modules-Alt-Repo/oneplus-8series-9r-camera-unlocker)** — Разблокирует 48MP RAW10, вспомогательные объективы (в кастомных ROM), Zero Shutter Lag и другие функции камеры.
- **[OnePlus 5/5T DotFix](https://github.com/Magisk-Modules-Alt-Repo/oneplusdotfix)** — Заменяет библиотеки камеры модифицированными, исправляя проблемы с Google Camera на OnePlus 5/5T.

## Google Pixel

- **[mosey-extended](https://github.com/thelok1s/mosey-extended)** — Включает транспорт AirDrop (mosey) в Quick Share на Pixel 8 Pro и других устройствах не-Pixel 10.
- **[Unlock Felica for non-Japanese Pixel devices](https://github.com/jjyao88/unlock-felica-pixel)** — Разблокирует Felica на не-японских Pixel для использования карт Felica в Японии.

## Nothing

- **[Nothing EUICC Force Enabler](https://github.com/reindex-ot/nothing-euicc)** — Принудительно включает eSIM на устройствах Nothing без официальной поддержки.
