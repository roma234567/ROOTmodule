# Инструменты

Модули для Magisk / KernelSU: ADB и отладка, Frida и реверс-инжиниринг, терминал и shell, Linux-окружения, автоматизация.

## ADB и отладка

- **[altdb](https://github.com/Dr-TSNG/altdb)** — Запускает отдельный сервер беспроводного ADB в локальной сети с TLS-спариванием по шестизначному коду и WebUI.
- **[Wireless ADB Controller](https://github.com/Magisk-Modules-Alt-Repo/wadbd)** — Включает, отключает и управляет демоном беспроводного ADB на сессию или при загрузке.
- **[ADB Root](https://github.com/evdenis/adb_root)** — Запускает adbd от root и пропускает USB-аутентификацию.
- **[Enable MIUI ADB](https://github.com/Ylarod/enable-miui-adb)** — Включает adb install на MIUI/HyperOS без входа в аккаунт Xiaomi и проверки SIM.
- **[Silent Debugging](https://github.com/Magisk-Modules-Alt-Repo/silent-debugging)** — Включает USB и беспроводную отладку с обходом большинства проверок.
- **[Debug Assistant](https://github.com/ThePedroo/DebugAssistant)** — Записывает логи logcat за три загрузки.
- **[Log Catcher](https://github.com/hxreborn/Log-Catcher)** — Записывает logcat и сообщения ядра при запуске и архивирует их в tar-архивы после разблокировки.
- **[ADB & Fastboot for Android NDK](https://github.com/Magisk-Modules-Repo/adb-ndk)** — Статические бинарники adb и fastboot для Android (arm/arm64).

## Frida и реверс-инжиниринг

- **[MagiskFrida](https://github.com/ViRb3/magisk-frida)** — Запускает frida-server при загрузке; всегда актуальная версия.
- **[Undetected Frida](https://github.com/zer0def/undetected-frida)** — Сборки Frida с патчами против обнаружения, также в виде модулей Magisk/KernelSU.
- **[MagiskHluda](https://github.com/Exo1i/MagiskHluda)** — Запускает менее обнаруживаемый frida-server (Florida) при загрузке; WebUI для управления.
- **[florida-zygisk](https://github.com/thelok1s/florida-zygisk)** — Автоматически запускает anti-detection сборку frida-server при загрузке.

## Терминал и shell

- **[Busybox for Android NDK](https://github.com/Magisk-Modules-Repo/busybox-ndk)** — Статический busybox для всех архитектур Android, собранный с NDK.
- **[Magisk built-in BusyBox](https://github.com/Magisk-Modules-Alt-Repo/BuiltIn-BusyBox)** — Системный BusyBox, симлинки на встроенный бинарник busybox Magisk.
- **[ToyBox (Ext)](https://github.com/Magisk-Modules-Alt-Repo/ToyBox-Ext)** — Дополнительные апплеты toybox (ARMv7+).
- **[Systemless Mkshrc](https://github.com/Magisk-Modules-Alt-Repo/mkshrc)** — Системная реализация mkshrc для удобной работы в терминале.
- **[ZSH for Arm](https://github.com/Magisk-Modules-Repo/zsh_arm64)** — Оболочка Zsh для arm64.
- **[Nano for Android NDK](https://github.com/Magisk-Modules-Repo/nano-ndk)** — Текстовый редактор nano для Android.
- **[TermuxRootMods](https://github.com/rompelhd/TermuxRootMods)** — Интегрирует root-доступ и пользовательский запуск shell в Termux.
- **[Py2Droid](https://github.com/Mrakorez/py2droid)** — Устанавливает Python 3 со стандартной библиотекой на Android.
- **[Systemless Node.js](https://github.com/Magisk-Modules-Alt-Repo/node)** — Запуск Node.js на Android-устройстве.
- **[tree](https://github.com/Magisk-Modules-Alt-Repo/tree)** — Скрипт, имитирующий Linux-утилиту tree.
- **[xh for Android](https://github.com/Magisk-Modules-Alt-Repo/xhhttp)** — Быстрый инструмент отправки HTTP-запросов.
- **[Aapt Multiarch](https://github.com/DEMONNICA/Aapt-for-Plugin)** — Бинарники AAPT и AAPT2 для разных архитектур.
- **[Zip & ZipSigner for Android NDK](https://github.com/Magisk-Modules-Repo/zipsigner)** — zipsigner.jar и статические zip/zipalign для Android.
- **[mtd-utils for Android NDK](https://github.com/Magisk-Modules-Repo/mtd-ndk)** — Статические mtd-utils (flash_erase, nanddump и др.) для Android.
- **[UPX For Android NDK](https://github.com/Magisk-Modules-Alt-Repo/upx-ndk)** — UPX (упаковщик исполняемых файлов) для Android.
- **[QDL For Android NDK](https://github.com/Magisk-Modules-Alt-Repo/qdl-ndk)** — Инструмент прошивки Qualcomm (протоколы Sahara и Firehose).
- **[Heimdall For Android NDK](https://github.com/Magisk-Modules-Alt-Repo/heimdall-ndk)** — Инструмент прошивки устройств Samsung Galaxy по USB.
- **[Static AARCH64 tcpdump](https://github.com/Magisk-Modules-Repo/tcpdump_static_aarch64)** — Статический tcpdump для захвата сетевых пакетов.
- **[Benchkit](https://github.com/Magisk-Modules-Repo/benchkit)** — Набор инструментов для профилирования и бенчмарков.

## Linux-окружения

- **[Chroot Distro](https://github.com/Magisk-Modules-Alt-Repo/chroot-distro)** — Устанавливает дистрибутивы GNU/Linux в chroot на Android.
- **[Ubuntu Chroot](https://github.com/ravindu644/Ubuntu-Chroot)** — Запускает Ubuntu 24.04 в chroot на Android (архивный).
- **[Linux Chroot Installer](https://github.com/Magisk-Modules-Alt-Repo/lhroot)** — Системная установка Linux chroot и скрипт загрузки.
- **[Android Subsystem for GNU/Linux](https://github.com/RuriOSS/asl)** — Подсистема GNU/Linux для Android на базе ruri.
- **[ChArch](https://github.com/Magisk-Modules-Alt-Repo/charch)** — Реализация ChArch в виде модуля Magisk.
- **[NetHunter for KernelSU](https://github.com/SherlockChiang/Nethunter_for_KernelSU)** — Упаковывает приложения Kali NetHunter, arm64 rootfs Kali и вспомогательные бинарники в модуль KernelSU.
- **[KaliNethunter](https://github.com/Magisk-Modules-Repo/KaliNethunter)** — Устанавливает облегчённую версию Kali NetHunter на любой телефон.
- **[Wireless Firmware for Nethunter](https://github.com/Magisk-Modules-Repo/wirelessFirmware)** — Добавляет прошивки для внешних беспроводных адаптеров для NetHunter.
- **[Android 16 Linux Terminal VM Persistence](https://github.com/DigijEth/VM_Magisk_Module)** — Поддерживает работу Linux-терминала Android в фоне.

## Автоматизация

- **[crond4Android](https://github.com/powerAn2020/crond4android)** — Демон cron для планирования задач на KernelSU, APatch и Magisk.
- **[Daily Job Scheduler (DJS)](https://github.com/VR-25/djs)** — Запускает команды и скрипты при загрузке и по расписанию.

## Оборудование

- **[HID Gadget Module](https://github.com/kelexine/hid-gadget-module)** — Включает эмуляцию USB HID-устройства (клавиатура/мышь).
