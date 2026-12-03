# Дополнения

Модули для Magisk / KernelSU: Zygisk, мета-модули и монтирование, скрытие рута и Play Integrity, SUSFS, защита от бутлупа, Xposed-фреймворки.

## Zygisk

- **[Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext)** — Самостоятельная реализация Zygisk для root-менеджеров с WebUI.
- **[NeoZygisk](https://github.com/JingMatrix/NeoZygisk)** — Загружает Zygisk-модули через ptrace-инъекцию, с изоляцией монтирований по приложениям и очисткой трасс.
- **[ReZygisk](https://github.com/PerformanC/ReZygisk)** — Прозрачная самостоятельная реализация Zygisk с собственными линкерами и WebUI статуса.
- **[VexZygisk](https://github.com/LxyaoX/VexZygisk)** — Самостоятельная реализация Zygisk для KernelSU и APatch.
- **[OnyxZygisk](https://github.com/OnyxZygisk/OnyxZygisk)** — Загружает Zygisk-модули через ptrace; WebUI, горячая замена FN-модулей, denylist.
- **[YukiZygisk](https://github.com/Rouyashiki/YukiZygisk)** — Zygisk и нативные ZN-модули на основе ядра; WebUI статуса и настроек.
- **[ZNNext](https://github.com/VeryBaaad/ZNNext)** — Загружает модули Zygisk Next API на Android 5+ через Magisk, KernelSU или APatch (сам Zygisk не реализует).

## Метамодули и монтирование

- **[NoMount](https://github.com/maxsteeel/nomount)** — Инъекция модулей без монтирования: перенаправление путей на уровне VFS ядра с изоляцией по UID и WebUI.
- **[ZeroMount](https://github.com/Enginex0/zeromount)** — Загрузка модулей без монтирования: перенаправление путей на уровне ядра, интеграция с SUSFS, WebUI, защита от бутлупа.
- **[NoMount Suite](https://github.com/Bouteillepleine/NoMount-Suite)** — Загрузка модулей без монтирования на движке Prism VFS, включая RRO-оверлеи тем.
- **[Magic Mount Metamodule](https://github.com/Tools-cx-app/meta-magic_mount-rs)** — Монтирует root-модули через реализацию Magic Mount на базе MKSU.
- **[Meta-hybrid_mount](https://github.com/Hybrid-Mount/meta-hybrid_mount)** — Оркестрация трёх движков монтирования (OverlayFS + Magic Mount + Kasumi LKM) с монитором конфликтов и WebUI.
- **[OverlayFS Enhanced](https://github.com/RipperHybrid/meta-overlayfsx)** — Управляет модулями на overlay-образе ext4 с WebUI, инспектором монтирований и детекцией конфликтов.
- **[Magical Overlayfs](https://github.com/Magisk-Modules-Alt-Repo/magisk_overlayfs)** — Делает системные разделы доступными для записи через OverlayFS (ядро должно поддерживать OverlayFS).
- **[Compatible Magisk-mirroring](https://github.com/Magisk-Modules-Alt-Repo/compatible-magisk-mirroring)** — Обеспечивает совместимое зеркалирование Magisk для установки чистых Magisk-модулей на несовместимые менеджеры.
- **[KPatch Next Module](https://github.com/KernelSU-Next/KPatch-Next-Module)** — Самостоятельная реализация поддержки KPM (KernelSU Patch Module) для Magisk/KernelSU с WebUI.

## Скрытие рута и Play Integrity

- **[Shamiko](https://github.com/LSPosed/LSPosed.github.io)** — Скрывает root Magisk от обнаружения (Zygisk-модуль).
- **[Play Integrity Fix (inject)](https://github.com/KOWX712/PlayIntegrityFix)** — Активно поддерживаемый форк PIF с инъекцией подмены GMS/Play Store и WebUI.
- **[Play Integrity Fork (PIF)](https://github.com/osm0sis/PlayIntegrityFork)** — Подменяет свойства устройства для получения вердикта Play Integrity device (результат зависит от Google и fingerprint).
- **[TrickyStore](https://github.com/5ec1cff/TrickyStore)** — Изменяет цепочку сертификатов аттестации ключей Android (на основе keybox). Оригинальный модуль.
- **[TrickyStore OSS](https://github.com/beakthoven/TrickyStoreOSS)** — Изменяет аттестацию ключей Android с опциональным keybox и настраиваемым списком приложений.
- **[Tricky Addon – Update Target List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List)** — WebUI для настройки target.txt в TrickyStore.
- **[TEESimulator](https://github.com/JingMatrix/TEESimulator)** — Программный KeyMint для выбранных приложений и подпись аттестации пользовательским keybox.
- **[TEESimulator-RS](https://github.com/Enginex0/TEESimulator-RS)** — Форк TEESimulator с генерацией сертификатов на Rust, сохранением ключей и поведением аттестации по AOSP.
- **[TEESimulator-MapleSU](https://github.com/FengQiuFQ/TEESimulator-MapleSU)** — Самостоятельный слой совместимости аттестации ключей и Soter для rooted Android.
- **[OhMyKeymint](https://github.com/qwq233/OhMyKeymint)** — Собственная реализация хранилища ключей для Android Keystore Spoofer.
- **[Integrity-Box](https://github.com/MeowDump/Integrity-Box)** — Объединяет фиксы Play Integrity, управление keybox и target, подмену свойств и очистку окружения в одном модуле с WebUI.
- **[Specter](https://github.com/dpejoh/specter)** — Единый стек Play Integrity и скрытия рута для Android (преемник Yurikey).
- **[YuriKey](https://github.com/dpejoh/yurikey)** — Настраивает аттестацию на основе keybox через Tricky Store или TEESimulator для Play Integrity.
- **[Duck ToolBox](https://github.com/eltavine/Duck-ToolBox)** — WebUI для настройки Tricky Store, TEESimulator и OhMyKeymint, создания и проверки CSR для RKP.
- **[RKP Manufacturer Auto-Match](https://github.com/Najip/RKP-Mfr-Auto-Match)** — Подбирает свойства производителя под активный RKP keybox при загрузке для поддерживаемых модулей хранилища ключей.
- **[Always Strong](https://gitlab.com/Evokerr/AlwaysStrong)** — Сильный Play Integrity в одном модуле: TEESimulator-RS + PlayIntegrityFork.
- **[Komodo Build Props](https://github.com/Elcapitanoe/Komodo-Build-Prop)** — Подменяет устройство на Pixel 9 Pro XL (komodo).
- **[COPG-VD](https://github.com/VD171/COPG-VD)** — Глобальная подмена отпечатка устройства для Play Integrity, включая системные приложения, с настройкой по приложениям и WebUI.
- **[Sensitive Props](https://github.com/Pixel-Props/sensitive-props)** — Изменяет системные свойства и применяет устройство-специфичные фиксы для обхода SafetyNet/Play Integrity.
- **[PlaycurlNEXT](https://github.com/daboynb/playcurlNEXT)** — Скачивает и обновляет отпечатки (fingerprints) для поддерживаемого модуля Play Integrity Fix.
- **[Zygisk-Assistant](https://github.com/snake-4/Zygisk-Assistant)** — Скрывает root на KernelSU, Magisk и APatch с помощью Zygisk.
- **[ReZygisk's Treat Wheel](https://github.com/PerformanC/Treat-Wheel-Zygisk)** — Скрывает следы Magisk и root для ReZygisk.
- **[AuditPatch](https://github.com/silvzr/AuditPatch)** — Подменяет чувствительные контексты SELinux в журнале аудита, устраняя утечку через AVC-логи без SUSFS и ZygiskNext.
- **[DirtySepolicy Bypass](https://github.com/flipphoneguy/DirtySepolicy_Bypass)** — Обходит новый DirtySepolicy на rooted-устройствах, чтобы приложения продолжали работать.
- **[KernelNoSu](https://github.com/fatalcoder524/kernelnosu)** — Заменяет kprobe-совместимость su в KernelSU на скрытый su-бинарник; нужно ядро с патчем KernelNoSU.

### Устаревшие, но известные

- **[MagiskHide Props Config](https://github.com/Magisk-Modules-Repo/MagiskHidePropsConf)** — Изменение отпечатка устройства для прохождения проверки CTS Profile в SafetyNet (устарел, заменён на PIF).
- **[Universal SafetyNet Fix](https://github.com/kdrag0n/safetynet-fix)** — Обходные решения для аттестации SafetyNet на Magisk (устарел, заменён на Play Integrity Fix).

## SUSFS

- **[SUSFS for KernelSU](https://github.com/sidex15/susfs4ksu-module)** — Userspace-управление и скрытие рута для ядер KernelSU с патчем SUSFS.
- **[BRENE](https://github.com/rrr333nnn333/BRENE)** — Скрытие рута и подмена с помощью SUSFS на пропатченных ядрах KernelSU.
- **[ReSuSFS](https://github.com/ahmed-alnassif/ReSuSFS)** — SuSFS для KernelSU (встроенный и LKM) с сильным скрытием по умолчанию и менеджером скриптов.
- **[NextSUSFS](https://github.com/ifoknr/NextSUSFS)** — Скрытие рута на уровне ядра через SuSFS для стека NEXT (NextWheel + NextZygisk); WebUI.
- **[susfs4ksu-lkm](https://github.com/inforcqb/susfs4ksu-for-lkm)** — SUSFS, портированный в загружаемый модуль ядра (LKM) для устройств GKI/CFI.
- **[SUSFS LKM Loader](https://github.com/matsuzaka-yuki/susfs-lkm-module)** — ZIP-обёртка KernelSU для выбора подходящего arm64-бинарника SUSFS LKM.
- **[SusDock](https://github.com/Nixie24/susdock)** — Подбирает и устанавливает готовый LKM SUSFS под устройство; WebUI статуса, обновлений и логов.
- **[SUSFS Studio](https://github.com/LyraVoid/SUSFS-Studio)** — Независимый WebUI для SUSFS-устройств: диагностика возможностей, архивы правил, отчёты.

## Защита от бутлупа

- **[AshReXcue — Bootloop Protector](https://github.com/RipperHybrid/AshLooper)** — Предотвращает бутлупы, вызванные проблемными root-модулями.
- **[YetAnotherBootloopProtector](https://github.com/Magisk-Modules-Alt-Repo/YetAnotherBootloopProtector)** — Отслеживает бутлупы и сбои SystemUI и пытается восстановить систему.
- **[Anti bootloop](https://github.com/Magisk-Modules-Alt-Repo/abootloop)** — Защита от бутлупа.
- **[Simple Bootloop Saver](https://github.com/Magisk-Modules-Alt-Repo/Simple_BootloopSaver)** — Защищает от бутлупа из-за модулей, отключая все модули и перезагружая систему.
- **[Brick Guardian](https://github.com/kirklin/magisk-brick-guardian)** — Автоматически определяет и предотвращает невозможность загрузки из-за модулей; белый список, защита при OTA.

## Xposed-фреймворки

- **[Vector](https://github.com/JingMatrix/Vector)** — Современный Xposed-фреймворк (продолжение LSPosed) с динамической загрузкой модулей; Android 8.1–17.
- **[Vector-SR](https://github.com/byemaxx/Vector-SR)** — Улучшает восстановление после мягкого перезапуска для Vector (Magisk/KernelSU + Zygisk), Android 8.1–17.
- **[LSPosed](https://github.com/LSPosed/LSPosed)** — Оригинальный LSPosed Framework; последний публичный релиз на GitHub — 1.9.2 (2023).
- **[Riru](https://github.com/Magisk-Modules-Repo/riru-core)** — Инъекция в zygote и запуск кода Riru-модулей в приложениях или system server (устарело).
- **[Riru — EdXposed](https://github.com/Magisk-Modules-Repo/riru_edxposed)** — Реализация Xposed Framework на базе Riru (устарело).
- **[EdXposed](https://github.com/ElderDrivers/EdXposed)** — Xposed-фреймворк для Android 8–11 (устарело).
- **[Xposed Framework](https://github.com/Magisk-Modules-Repo/xposed)** — Официальный Xposed Framework, упакованный для Magisk (устарело).
- **[Dreamland](https://github.com/canyie/Dreamland)** — Сторонняя реализация Xposed Framework для Android 5.0–14.

## Прочее

- **[Zygisk Sui](https://github.com/XiaoTong6666/Sui)** — Предоставляет привилегированные API и сервисы, совместимые с Shizuku, через Zygisk.
- **[Magisk Manager for Recovery Mode](https://github.com/Rikj000/Magisk-Manager-for-Recovery-Mode)** — Управление модулями Magisk из терминала кастомного recovery.
