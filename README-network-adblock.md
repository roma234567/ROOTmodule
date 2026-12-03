# Сеть и блокировка рекламы

Модули для Magisk / KernelSU: блокировка рекламы и трекеров, DNS, прокси и VPN, обход блокировок, сетевые твики, SSH.

## Блокировка рекламы и трекеров

- **[Bindhosts](https://github.com/bindhosts/bindhosts)** — Самообновляемый системный hosts-файл для блокировки рекламы.
- **[Systemless Hosts — Unified](https://github.com/gloeyisk/systemless-hosts)** — Эффективный блокировщик рекламы без интерфейса (systemless hosts).
- **[Systemless Hosts for KernelSU](https://github.com/symbuzzer/systemless-hosts-KernelSU-module)** — Системный hosts-файл, необходимый AdAway и подобным блокировщикам на KernelSU и APatch.
- **[AdAway Helper](https://github.com/DEMONNICA/AdAway-Helper)** — Монтирует hosts-файл, чтобы AdAway работал на KernelSU и его вариантах.
- **[StevenBlock](https://github.com/mikropsoft/StevenBlock)** — Блокирует рекламу, трекеры и вредоносное ПО через системный hosts и настраиваемые списки.
- **[Re-Malwack](https://github.com/ZG089/Re-Malwack)** — Блокирует рекламу, вредоносное ПО и трекеры через настраиваемый hosts-файл.
- **[Malwack](https://github.com/Magisk-Modules-Alt-Repo/Malwack)** — Антивирусный и рекламный блокировщик на основе hosts.
- **[BlockAds Module](https://github.com/pantsufan/BlockAds)** — Блокирует рекламу в приложениях Android с помощью hosts-файлов.
- **[Magisk Ad Blocking Module](https://github.com/pantsufan/Magisk-Ad-Blocking-Module)** — Блокирует рекламу через системный hosts-файл.
- **[Cubic-AdBlock](https://github.com/Vaz15k/Cubic-AdBlock)** — Блокирует рекламу с помощью hosts-файла.
- **[Magical Protection](https://github.com/programminghoch10/MagicalProtection)** — Блокирует рекламу через системный hosts-файл.
- **[Systemless Adblocker](https://github.com/Magisk-Modules-Alt-Repo/systemless-adblocker)** — Эффективный блокировщик на базе systemless-hosts без интерфейса.
- **[Energized Protection](https://github.com/Magisk-Modules-Repo/energizedprotection)** — Блокировка рекламы и трекеров на основе списков Energized Protection.
- **[Turkish Ad Hosts](https://github.com/symbuzzer/Turkish-Ad-Hosts)** — Hosts-список для блокировки турецкой рекламы.

## DNS

- **[AdGuardHome for Root](https://github.com/twoone-3/AdGuardHomeForRoot)** — Запускает AdGuard Home как локальный DNS-сервер для фильтрации рекламы, трекеров и вредоносного ПО.
- **[SAM](https://github.com/5MayRain/SAM)** — Объединяет SmartDNS, AdGuardHome и mihomo в одном модуле.
- **[CloudflareDNS4Magisk](https://github.com/Magisk-Modules-Repo/CloudflareDNS4Magisk)** — Системно использует DNS Cloudflare (1.1.1.1).
- **[AdGuardDNS4Magisk](https://github.com/Magisk-Modules-Alt-Repo/AdGuardDNS4Magisk)** — Системно использует DNS AdGuard для блокировки рекламы и трекеров.
- **[GoogleDNS4Magisk](https://github.com/Magisk-Modules-Alt-Repo/GoogleDNS4Magisk)** — Системно использует DNS Google (8.8.8.8).
- **[ForceDNS Cloudflare](https://github.com/LuferOS/forcedns_Magisk-kernelsu)** — Принудительно направляет весь DNS-трафик (порт 53) на 1.1.1.1 через iptables.

## Прокси и VPN

- **[Box4Magisk / KernelSU / APatch](https://github.com/CHIZI-0618/box4magisk)** — Разворачивает прокси-ядра: Clash, Mihomo, sing-box, V2Ray, Xray, Hysteria.
- **[Surfing](https://github.com/GitMetaio/Surfing)** — Запускает прокси-сервисы Clash/Mihomo, sing-box, V2Ray, Xray или Hysteria.
- **[Box for Root](https://github.com/taamarin/box_for_magisk)** — Настраивает прозрачный прокси на rooted Android (Clash, sing-box, V2Ray, Hysteria, Xray).
- **[NetProxy-Magisk](https://github.com/Fanju6/NetProxy-Magisk)** — Прозрачный прокси на базе Xray с запуском и остановкой.
- **[Aurora](https://github.com/Tkocean/Aurora)** — Разворачивает прокси-сервисы sing-box и Mihomo.
- **[ZDT-D Root Module](https://github.com/GAME-OVER-op/ZDT-D)** — Маршрутизация трафика, обход DPI, цепочки прокси, управление DNS и сетью по приложениям.
- **[Clash for Magisk](https://github.com/Magisk-Modules-Alt-Repo/Clash4Magisk)** — Ядро Clash Meta со скриптами сервиса для Android.
- **[V2ray for Android](https://github.com/Magisk-Modules-Repo/v2ray)** — Ядро V2Ray со скриптами сервиса для Android.
- **[Magisk Tailscaled](https://github.com/anasfanani/magisk-tailscaled)** — Запускает демон Tailscale в userspace (сосуществует с другим VPN; MagicDNS не работает).
- **[Shellscaled](https://github.com/KyuubiRan/Shellscaled)** — Нативно запускает демон tailscaled на rooted Android.
- **[ZeroTier for KernelSU](https://github.com/powerAn2020/ZeroTierForKSU)** — Запускает клиент ZeroTier из WebUI модуля с управлением сетью и пирами.
- **[ZeroTier for magisk](https://github.com/eventlOwOp/zerotier-magisk)** — ZeroTier для Magisk с приложением-контроллером.
- **[VPN Tethering Ultra](https://github.com/JagKubarev/vpn-tethering-ultra)** — Раздача Wi-Fi и USB через VPN или напрямую: kill-switch, DoH через dnsproxy, обход DPI.
- **[MagicNet](https://github.com/LIghtJUNction/MagicNet)** — Применяет сетевые правила на устройстве ниже уровня приложений.

## Обход блокировок

- **[zapret for Magisk](https://github.com/sevcator/zapret-magisk)** — Обход DPI на Android с дополнительными возможностями.
- **[zapret-pocket](https://github.com/sevcator/zapret-pocket)** — Обход цензуры через zapret на rooted Android.
- **[zaprett](https://github.com/egor-white/zaprett)** — Средство обхода замедлений и блокировок (zapret для Android).
- **[nzapret](https://github.com/nikitos4683/nzapret)** — Утилита обхода DPI на базе nfqws2 и iptables с CLI и WebUI.
- **[Github-direct](https://github.com/FxxkLocation/Github-direct)** — Сетевой модуль для доступа к GitHub: устойчивый к загрязнению DNS, маршрутизация TCP/TLS (LSPosed-модуль).

## Сетевые твики

- **[TCP Optimiser Module](https://github.com/fatalcoder524/TCP_Optimiser_Module)** — Меняет алгоритмы контроля перегрузки TCP в зависимости от активного соединения.
- **[Android TCP Optimization](https://github.com/LeanxModulostk/Android-TCP-Optimization)** — Настройка initcwnd и initrwnd для улучшения производительности TCP.
- **[WiFi Bonding (Qcom)](https://github.com/Magisk-Modules-Repo/wifi-bonding)** — Удваивает пропускную способность Wi-Fi, изменяя WCNSS_qcom_cfg.ini (Qualcomm).
- **[Wi-Fi Bonding NoLog (Qcom)](https://github.com/Magisk-Modules-Alt-Repo/wifi-bonding-nolog)** — Удваивает полосу пропускания, отключает логи и другие твики (Qualcomm).
- **[WiFi Force Country Code](https://github.com/burakgon/KernelSU-WiFi-Country-Code)** — Принудительно задаёт код страны Wi-Fi, открывая ограниченные каналы 5/6 ГГц и DFS; WebUI.
- **[MTK Extreme Bandwidth Mod](https://github.com/Elvandito/mtk-bwmod)** — Сетевая оптимизация для всех MediaTek: Wi-Fi, LTE, 5G, TCP/BBR, VoLTE, три профиля.
- **[Nfqttl](https://github.com/cyborg-one/nfqttl)** — Модуль для изменения TTL в заголовках пакетов.
- **[A-GPS SUPL replacer](https://github.com/Magisk-Modules-Alt-Repo/supl-replacer)** — Заменяет провайдера SUPL в gps.conf Android.
- **[Pixel 5G-IMS](https://github.com/WZL203/Pixel-turn-on-5G-Volte-and-automatically-register-with-IMS)** — Включает VoLTE и автоматическую регистрацию IMS (5G) на Pixel.
- **[Volte and Wifi Calling Enabler](https://github.com/symbuzzer/Volte-Wifi-Calling-Enabler)** — Включает функции VoLTE и Wi-Fi Calling.
- **[OP Band Control](https://github.com/nhCoder/OP-Band-Control)** — Мониторинг LTE/5G NR и защищённый выбор диапазонов по SIM с автооткатом.

## SSH и удалённый доступ

- **[ssh-ksu](https://github.com/jtnqr/ssh-ksu)** — Статически скомпилированные OpenSSH, Bash, rsync, tmux, htop и nano для KernelSU и Magisk; SSH-демон работает в изолированном пространстве имён.
- **[SSH for Magisk](https://github.com/Magisk-Modules-Repo/ssh)** — OpenSSH и Rsync с простыми скриптами запуска для Android с Magisk.
- **[PatchedMagiskSSH](https://github.com/powerAn2020/PatchedMagiskSSH)** — Пропатченный MagiskSSH с UI и журналированием для KernelSU, APatch и Magisk.
- **[VD-dropbear](https://github.com/VD171/VD-dropbear)** — Автономный настраиваемый SSH-сервер (Dropbear) с WebUI, sftp-server, scp и rsync.
