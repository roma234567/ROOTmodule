# Оптимизация

Модули для Magisk / KernelSU: производительность и ядро, батарея и зарядка, память и swap, игры, очистка и обслуживание.

## Производительность и ядро

- **[MAGNETAR](https://github.com/Kyliekyler/MAGNETAR)** — Оптимизатор производительности устройства для разных сценариев использования.
- **[Lynx Universal](https://github.com/Zy0x/Lynx)** — Адаптивный движок оптимизации ядра: баланс игровой производительности и энергоэффективности.
- **[AZenith](https://github.com/Liliya2727/AZenith)** — Применяет выбираемые профили производительности и отслеживает время кадра в играх с оверлеем.
- **[MaxManager](https://github.com/nader295/MaxManager)** — Мониторит и настраивает CPU, GPU, RAM, zRAM и температурные параметры.
- **[IA Optimizer](https://github.com/TeyZen18/IA_Optimizer)** — Адаптивный оптимизатор производительности и батареи: профили Eco/Balanced/Performance, телеметрия.
- **[Stellar Tweaks](https://github.com/kanaodnd/Stellar-Tweaks)** — Настраивает планировщик для баланса производительности и энергоэффективности.
- **[Aether OptExt](https://github.com/NetizenNemo/Aether_OptExt)** — Привязывает потоки приложений и игр к выбранным ядрам CPU по правилам (пакет/имя потока), с eBPF-ускорением.
- **[Soc-Freqcap](https://github.com/Mess1on/Soc-Freqcap)** — Ограничивает частоты кластеров CPU и GPU в процентах; в играх автоматически отпускает ограничения. WebUI.
- **[Dynamic System Tweaks](https://github.com/PS2ClassicsVault/Dynamic-System-Tweaks-Magisk-Module)** — Применяет системные твики производительности на ARM-устройствах с Android 10+.
- **[Android Performance Optimizer](https://github.com/DEMONNICA/Android-Performance-Optimizer)** — Повышает скорость и плавность работы Android.
- **[Hydrostellaire](https://github.com/AestasBritannia/Hydro-Br-leur)** — Модуль для устройств на флагманских платформах Dimensity (OnePlus, Realme).
- **[PerfMTK](https://github.com/JUANIMAN/PerfMTK)** — Оптимизация производительности и энергоэффективности на MediaTek с GPU Mali.
- **[Pixel 9 Series Supercharger](https://github.com/Drizzy07x/Supercharger_Pixel_9_Series)** — Системный модуль производительности, температуры и обслуживания для Pixel 9 (Tensor G4).
- **[Kernel Enhancer](https://github.com/RAAJK20Pro/KernelEnhancer)** — Настраивает параметры ядра для производительности и управления памятью.
- **[KernelSU Tuner](https://github.com/ylh440104/KernelSU-Tuner)** — Настраивает параметры ядра на rooted Android и отслеживает внесённые изменения.
- **[Yet Another Kernel Tweaker](https://github.com/NotZeetaa/YAKT)** — Модуль для твика параметров ядра.
- **[Input Power Control](https://github.com/Magisk-Modules-Repo/IPControl)** — Нативный инструмент управления входной мощностью, написанный на C++.
- **[RaidenTweaks](https://github.com/Magisk-Modules-Alt-Repo/RTKS)** — Модуль с несколькими профилями для улучшения пользовательского опыта.
- **[DalvikHyperthreading](https://github.com/LeanxModulostk/DalvikHyperthreading)** — Помогает многопоточным задачам выполняться быстрее без перегрева.
- **[Entropy Performance](https://github.com/LeanxModulostk/Entropy-Performance)** — Увеличивает доступную энтропию до 100% для большей производительности.
- **[Lean Perf Fixed](https://github.com/LeanxModulostk/PerfFixed)** — Не даёт устройству снижать производительность (полезно для игр и требовательных приложений).
- **[Kill Needless Thermal Limits](https://github.com/DEMONNICA/Kill-Needless-Thermal-Limits)** — Убирает ограничивающий троттлинг на Snapdragon, MediaTek и других чипах.
- **[Limit Avoidance Handler](https://github.com/DEMONNICA/Limit-Avoidance-Handler)** — Отключает температурный троттлинг и блокирует его повторное включение системой.
- **[SpeedCool](https://github.com/Llucs/SpeedCool-Magisk-Module)** — Настраивает параметры производительности и температуры (архивный).
- **[Performance limit for Xiaomi 12](https://github.com/Magisk-Modules-Alt-Repo/perf-limit-xiaomi-12)** — Ограничивает производительность CPU и GPU до нужного уровня на Xiaomi 12 (Snapdragon Gen 1).
- **[MiThermalScheduler](https://github.com/MiChongs/MiThermalScheduler)** — Планировщик теплового режима для Xiaomi/Redmi: несколько схем, автопереключение по приложениям, защита от перегрева, WebUI.
- **[HyperCool](https://github.com/yudharn/HyperCool)** — Настраивает температурные и ядерные параметры на Qualcomm и MediaTek для снижения нагрева и расхода; WebUI.
- **[COPG](https://github.com/AlirezaParsi/COPG)** — Подмена свойств устройства для выбранных приложений и игр, управление производительностью, WebUI.

## Батарея и зарядка

- **[Advanced Charging Controller (ACC)](https://github.com/VR-25/acc)** — Продлевает срок службы батареи, управляя током, температурой и напряжением зарядки.
- **[ACC with WebUI](https://github.com/Infiniti151/acc-with-webui)** — Добавляет WebUI к Advanced Charging Controller: ограничение тока, напряжения, температуры и уровня заряда.
- **[FastCharge Next](https://github.com/Dev97633/Fastcharge-next)** — Настраивает параметры зарядного тока ядра и системы на поддерживаемых устройствах.
- **[ChargingRecord Evolution](https://github.com/f1owkang/CRecordEvolution)** — Записывает здоровье батареи, ёмкость, циклы и данные зарядки в описание модуля; WebUI с историей и графиками.
- **[FROSTY](https://github.com/Drsexo/Frosty)** — Замораживает выбранные компоненты Google Mobile Services и настраивает Doze для снижения расхода батареи.
- **[Universal GMS Doze Fork](https://github.com/MarsPatrick/universal-gms-doze)** — Включает оптимизацию батареи для Google Play services (форк; в описании есть предупреждение об установщике).
- **[GMS Doze](https://github.com/Magisk-Modules-Alt-Repo/GMSDoze)** — Применяет Doze к Google Play Services для экономии батареи.
- **[GMS Doze (Block FindMyDevice)](https://github.com/Magisk-Modules-Alt-Repo/GMS-Doze_Block_FindMyDevice)** — GMS Doze с блокировкой Find My Device.
- **[GhostGMS](https://github.com/kaushikieeee/GhostGMS)** — Ограничивает отслеживание, отчёты и фоновую активность Google Play Services.
- **[Hyper Optimize](https://github.com/TatshSiow/HyperOptimize)** — Настраивает системные и ядерные параметры HyperOS для снижения энергопотребления.
- **[Doze Disabler](https://github.com/draumaz/dozedisabler)** — Отключает оптимизацию батареи Doze при загрузке.
- **[Xtreme Battery Saver](https://github.com/Magisk-Modules-Alt-Repo/Xtreme-Battery-Saver)** — Экстремальный режим энергосбережения для максимального продления времени работы.
- **[Greenify4Magisk/KSU Reborn](https://github.com/Drsexo/Greenify4Magisk-KSU-Reborn)** — Устанавливает Greenify как привилегированное системное приложение для режима Boost.
- **[Stop Services](https://github.com/LeanxModulostk/Stop_Service)** — Останавливает при загрузке заданный список сервисов логирования и телеметрии (по умолчанию и тепловые).
- **[op13-battery-unlock](https://github.com/aapplle/op13-battery-unlock)** — OnePlus 13: снижает напряжение отключения 3250→2800 мВ и пересчитывает уровень заряда (ColorOS 15–17).

## Память и swap

- **[ZRAM Module](https://github.com/FurLC/ZRAM-Module)** — Добавляет поддержку алгоритмов сжатия ZRAM.
- **[zRAM Swap Manager](https://github.com/VR-25/zram-swap-manager)** — Менеджер zRAM-подкачки с динамическим swappiness и демоном виртуальной памяти.
- **[SwapBoost Pro](https://github.com/yadavnikhil03/SwapBoost-Pro)** — Настраивает zRAM, swap-файлы и параметры виртуальной памяти.
- **[Magisk Swapspace](https://github.com/chkndrp/magisk-swapspace)** — Создаёт постоянное пространство подкачки (swap) на Android.
- **[lin_os_swap_mod](https://github.com/janithcooray/lin_os_swap_mod)** — Увеличивает SWAP на 4 или 8 ГБ (Android 7+).
- **[Swap Disabler](https://github.com/rompelhd/Swap-Disabler)** — Отключает swap при запуске системы.
- **[SkyScene Add-on](https://github.com/WeirdMidas/SkySceneAddon)** — Оптимизация подсистем управления памятью и «расширение памяти», как у OEM.
- **[Swappines Fix](https://github.com/LeanxModulostk/Swappines-Fix)** — Повышает приоритет процессов, уменьшая swappiness, чтобы они дольше оставались в RAM.
- **[IORap Disabled (Ram Fix)](https://github.com/LeanxModulostk/IORap-Disabled)** — Снижает нагрузку на RAM и CPU, отключая предзагрузку приложений IORap.
- **[Low Ram Processes](https://github.com/LeanxModulostk/LowRamProcesses)** — Уменьшает максимум кэшируемых (10) и пустых (5) процессов.

## Игры

- **[Encore Tweaks](https://github.com/Rem01Gaming/encore)** — Применяет настройки производительности для игр и повседневного использования.
- **[Uperf-Game-Turbo](https://github.com/yinwanxi/Uperf-Game-Turbo)** — Userspace-контроллер производительности для Android (игровой турбо-режим).
- **[GAMING Mode](https://github.com/Magisk-Modules-Alt-Repo/gaming)** — Игровой режим, автоматически применяемый при запуске игры.
- **[AsoulOpt](https://github.com/nakixii/Magisk_AsoulOpt)** — Настраивает потоки игр для поддерживаемых игр.
- **[UnityFix](https://github.com/LeanxModulostk/UnityFix)** — Улучшает производительность Call of Duty Mobile, Genshin Impact и других игр на движке Unity.
- **[FPS Unlocker](https://github.com/yadavnikhil03/GameUnlocker)** — Подменяет идентификатор устройства, чтобы разблокировать более высокую частоту кадров в поддерживаемых играх.
- **[iUnlocker GLTool](https://github.com/i-Taylo/iUnlockerGL)** — Подменяет информацию о GPU для разблокировки графических настроек в играх и тестирования.
- **[Render Switcher](https://github.com/EXLOUD/Render-Switcher)** — Переключение рендерера HWUI (Vulkan/OpenGL) для отдельных приложений.
- **[Mesa Turnip Builder](https://github.com/v3kt0r-87/Mesa-Turnip-Builder)** — Сборка Vulkan-драйвера Freedreno Turnip в виде модуля для Magisk/KernelSU/APatch.
- **[Adreno GPU Developer Preview Drivers](https://github.com/Magisk-Modules-Repo/adreno-dev)** — Заменяет драйверы Adreno GPU в ROM на версии для разработчиков от Qualcomm (архивный).

## Очистка и обслуживание

- **[ClearBox](https://github.com/FLYCOM-E/ClearBox)** — Очистка кэшей и файлов по настраиваемым правилам, включая очистку по расписанию.
- **[CZero](https://github.com/Xocio/CZero)** — Очищает кэш часто используемых приложений, подавляет фоновую активность, удаляет пустые папки, собирает мусор F2FS.
- **[Clear Optimization](https://github.com/DEMONNICA/Clear-Optimization)** — Оптимизирует систему, удаляя ненужные файлы и улучшая управление ресурсами.
- **[SQLite3 for Android](https://github.com/DEMONNICA/SQLite3-for-Android)** — Заменяет системный SQLite3 оптимизированной сборкой и автооптимизирует все системные базы данных.
- **[Libsqlite for SD Maid](https://github.com/DEMONNICA/Libsqlite-for-SDmaid)** — Заменяет встроенную библиотеку SQLite в SD Maid на последнюю официальную сборку.
- **[Sortify](https://github.com/xCaptaiN09/Sortify)** — Автоматически сортирует файлы в папке Download.

## Связанные приложения (не модули)

- **[FDE.AI](https://github.com/feravolt/FDE.AI-docs)** — Универсальный оптимизатор Android: индивидуальная настройка параметров системы и ядра под устройство; работает с root или Shizuku.
