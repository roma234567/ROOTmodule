# HyperOS 3

Модули для Xiaomi HyperOS 3 (Android 16).

- В первых разделах собраны модули, у которых HyperOS 3 (или Android 16) упомянут в описании, темах, `module.prop` или README репозитория. Записи с пометкой «HyperOS 3/4» (или «HyperOS 2/3/4») продублированы в файле [`hyper-os-4.md`](hyper-os-4.md).
- В последнем разделе — модули для HyperOS и MIUI **без указания версии**. Поддержка HyperOS 3 для них не гарантируется: перед установкой проверяйте описание и README репозитория.
- В скобках указан тип модуля: **LSPosed** — Xposed-модуль (нужен LSPosed или Vector), **Magisk/KernelSU** — прошиваемый root-модуль, **Zygisk** — модуль Zygisk.
- Списки собраны по открытым репозиториям GitHub и не проверялись установкой на устройство.

## Системный интерфейс и статус-бар

- **[HyperCeiler](https://github.com/rechronorain/hyperceiler)** — Большой модуль улучшений HyperOS: статус-бар, уведомления, центр управления, лаунчер, жесты и системные приложения. HyperOS 2/3. (LSPosed)
- **[HyperSpring](https://github.com/olilio3/hyperspring)** — Анимации: «гений» при открытии и закрытии, изгиб недавних приложений, пружинящие папки, «жидкое стекло» в центре управления. (LSPosed)
- **[StatColor](https://github.com/hdy08/statcolor)** — Изменение цвета текста и значков статус-бара. (LSPosed)
- **[SignalNumbers](https://github.com/douxian-xzh/signalnumbers)** — Цифры уровня сигнала в статус-баре. (LSPosed)
- **[DouStatusBar](https://github.com/kvmy666/duostatusbar)** — Двухстрочный статус-бар; в таблице поддержки указан HyperOS 3. (LSPosed)
- **[StatusRing (myron)](https://github.com/lqb9/statusring-myron)** — Индикатор двух SIM-карт, Wi-Fi и батареи в статус-баре. (LSPosed)
- **[HyperOS UI Skipper](https://github.com/hengen42/hyperos-ui-skipper)** — Убирает 10-секундный отсчёт на предупреждениях центра безопасности. (LSPosed)
- **[HyperOS Old Control Center](https://github.com/gignorie/hyperos-old-control-center)** — Возвращает старый центр управления на HyperOS 3 и новее. (Magisk/KernelSU/APatch)
- **[Lite Blur HyperOS 3.0](https://github.com/fakerieh/lite-blur-control-center-for-hyperos)** — Облегчённое размытие в центре управления. (Magisk/KernelSU)
- **[HyperTweaks](https://github.com/togls/hypertweaks)** — Личные твики поведения системы (переключение клавиатуры и др.). (LSPosed)
- **[HyperHand](https://github.com/zpan2327/hyperhand)** — Переназначение клавиш громкости на медиа и другие действия. (LSPosed)
- **[FuckScrollTop](https://github.com/xiaoyvyv/fuck-hyperos-scroll-top)** — Отключает прокрутку к началу при нажатии на статус-бар. (LSPosed)
- **[BubbleFix](https://github.com/h3n1x0s/bubblefix)** — Убирает белый фон у аватаров в чат-пузырях. (LSPosed)
- **[FaceNotify](https://github.com/poweran2020/facenotify)** — После распознавания лица раскрывает уведомления и оставляет экран блокировки. (LSPosed)
- **[QuietNotify](https://github.com/cattaildragon/quietnotify)** — Окно тишины: меньше повторных уведомлений от одного приложения. (LSPosed)
- **[HyperOS DndWhitelist](https://github.com/de0921188/hyperosdndwhitelist)** — Белый список «Не беспокоить» с настройкой уведомлений и режима экрана по приложениям. (LSPosed)
- **[HyperOS Workbench Blur Fix](https://github.com/mar08meow/hyperos-workbench-blur-fix)** — Исправляет фон списка приложений в режиме рабочей станции на планшетах. (LSPosed)
- **[HyperPGuard](https://github.com/vivibibi30/hyperpguard)** — Переключатели сбора данных, локального хранения, внешних интерфейсов и сетевых выходов по приложениям. (LSPosed)
- **[Remove HyperOS Haptic Whitelist](https://github.com/alexliudev233/remove_hyperos_haptic_whitelist)** — Позволяет настраивать белый список Audio to Haptic на устройствах Qualcomm. (Zygisk Next)
- **[HyperOS3 EU Localization](https://github.com/lshfgj/hyperos3eulocalization)** — Возвращает китайские компоненты (галерея, MiPush, голосовой помощник и др.) на прошивку xiaomi.eu HyperOS 3. (Magisk/KernelSU/APatch)
- **[HyperOS 3 EU Localization (nezha)](https://github.com/rhe91709-netizen/HyperOS3EULocalization)** — Альтернативная локализация для Xiaomi 17 Ultra (nezha) на прошивке xiaomi.eu HyperOS 3: китайские приложения, галерея, MiPush, голосовой помощник. (Magisk/KernelSU + LSPosed)
- **[HyperOS CN Bridge](https://github.com/android-modules/hyperos-cn-bridge)** — Восстанавливает китайские приложения и сервисы (кошелёк, XiaoAi, облако, темы, галерея) на международной HyperOS 3; 19 переключателей, WebUI. (KernelSU)
- **[OS4 Apps Runtime Backport](https://github.com/jerryzeng20142/os4_apps_runtime_backport)** — Добавляет Rust-рантайм и библиотеки, нужные приложениям HyperOS 4, на HyperOS 3. (Magisk/KernelSU)
- **[HyperSide](https://github.com/fdmdf/hyperside)** — Боковая панель: потяните за край экрана и отпустите, чтобы открыть приложение в маленьком окне. (LSPosed)
- **[Island Middle](https://github.com/yuelingyl/island-middle)** — Заставляет динамический остров планшета использовать телефонный сценарий. (LSPosed)
- **[HyperOSMod](https://github.com/pekingjam/hyperosmod)** — Восстанавливает синхронизацию режима «Не беспокоить» между браслетом и телефоном в Mi Fitness. (LSPosed)
- **[HyperBackground](https://github.com/solomonstery/hyperbackground)** — Настройка системного фона и оформления. HyperOS 3/4. (LSPosed)
- **[iLayoutSettings](https://github.com/remoparrot/ilayoutsettings)** — Главный экран «Настроек» в стиле iOS: перестановка пунктов, карточки, нижняя строка поиска. HyperOS 3/4. (LSPosed)
- **[Hyper-Eternity](https://github.com/gemugi/hyper-eternity)** — Переделка уведомлений, всплывающих окон, экрана блокировки и медиаплеера в стиле iOS/OriginOS. HyperOS 3/4. (LSPosed)
- **[HyperCapsule](https://github.com/aut520/hypercapsule)** — Двойные капсулы в статус-баре для HyperOS 1–4. (LSPosed)
- **[MiuiBackGestureHook](https://github.com/wxxsfxyzm/miuibackgesturehook)** — Возвращает жесты AOSP и предиктивное возвращение на Xiaomi с Android 16/17. (LSPosed)
- **[AppVolumeBarHook](https://github.com/leaf-lsgtky/appvolumebarhook)** — Настройка ползунка громкости приложений, включая стеклянные материалы. HyperOS 3/4. (LSPosed)

## Уведомления и супер-остров

- **[HyperIsland](https://github.com/1812z/hyperisland)** — Расширенные уведомления в супер-острове. HyperOS 3/4. (LSPosed)
- **[DSHA Island](https://github.com/ralsei1337/dsha-island)** — Адаптация супер-острова HyperOS 4 для DSHA: root-модуль и облегчённая версия без root. HyperOS 3/4. (LSPosed)
- **[HyperIsland Custom](https://github.com/kangqiovo/hyperislandcustom)** — Настройка содержимого, цветов и анимаций супер-острова. (LSPosed)
- **[SignalDock](https://github.com/jizizr/signaldock)** — Код получения заказа в супер-острове. (LSPosed)
- **[HyperLyricsMM](https://github.com/parongus/hyperlyricsmm)** — Синхронный текст песни в супер-острове для YouTube Music, Spotify, Deezer, Apple Music и др.; HyperOS 2/3. (LSPosed)
- **[FocusRestore](https://github.com/imkani/focusrestore)** — Возвращает отображение фокусных уведомлений в статус-баре, как было на HyperOS 2. HyperOS 3/4. (LSPosed)
- **[Focus Unlock Module](https://github.com/yizhou147/focus-unlock-module)** — Снимает белый список фокусных уведомлений. HyperOS 2/3. (LSPosed)
- **[AutoExpandNotifications](https://github.com/kvmy666/-autoexpandnotifications)** — Автоматически раскрывает уведомления; в таблице поддержки есть HyperOS 2/3/4. (LSPosed)
- **[MNBlocker](https://github.com/lm060719/io.mo.mnblocker)** — Блокировка рекламных и маркетинговых push-уведомлений по регулярным выражениям и каналам. (LSPosed)

## Экран блокировки, AOD и обои

- **[HyperMusicCover HyperOS3](https://github.com/biancaurendell/hypermusiccover-hyperos3)** — Музыкальный экран блокировки, матовое стекло плеера и супер-остров. (LSPosed)
- **[HyperOS Full AOD Bridge](https://github.com/silverpoetry/hyperos-full-aod-bridge)** — Восстанавливает полноэкранную яркость AOD на совместимых устройствах. (LSPosed)
- **[HyperWallpaper4](https://github.com/0xav10086/hyperwallpaper4)** — Четыре независимых статичных обоев для внутреннего и внешнего экранов, экрана блокировки и рабочего стола MIX Fold 3. (LSPosed)
- **[HyperOS 3/4 Scroll Setter](https://github.com/blizzardan225/hyperos3scrollsetter)** — Делает обои прокручиваемыми вместе с экраном. HyperOS 3/4. (LSPosed)
- **[FodQuickAction](https://github.com/zj1123581321/fodquickaction)** — Настройка быстрых действий по отпечатку пальца. (LSPosed)

## Лаунчер, рабочий стол и значки

- **[HyperIconPack](https://github.com/yungui314/hypericonpack)** — Конвертер иконпаков для HyperOS 3 с интерфейсом Miuix. (LSPosed + root)
- **[IconsCustomizer](https://github.com/ukmcoder/iconscustomizer)** — Выбор сторонних иконпаков в лаунчере HyperOS. (LSPosed)
- **[HyperLauncher](https://github.com/drake-lol/hyperlauncher)** — Полноэкранные жесты и штатные анимации HyperOS со сторонним лаунчером. (LSPosed)
- **[HyperOS Home Fix](https://github.com/adiker/hyperos-home-fix)** — Исправление поведения кнопки «Домой» в стоковом лаунчере POCO. (LSPosed)
- **[Facet](https://github.com/giuiu9527/facet)** — Свои названия и значки приложений в лаунчере, недавних задачах, уведомлениях и настройках. (LSPosed)
- **[HomeGSearch](https://github.com/fc472/xiaomi-hyperos-swipe-google-search)** — Свайп вверх на рабочем столе открывает поиск Google, как в глобальной прошивке. (LSPosed)
- **[HideSearchIME](https://github.com/yizhou147/hidesearchime)** — Отключает автоматическое появление клавиатуры в глобальном поиске планшета. (LSPosed)

## Жесты, окна и многозадачность

- **[Mi Step](https://github.com/jiusis/mistep)** — Многозадачность для HyperOS 2/3/4: настоящие плавающие окна, смена главного и дочернего окна, окна без ограничений. (LSPosed)
- **[MiFreeformUnbounded](https://github.com/nanjimenwai41-oss/mifreeformunbounded)** — Свободные окна, стеклянные часы экрана блокировки и глубина супер-обоев. HyperOS 3/4. (LSPosed)
- **[HyperGeoMem](https://github.com/xihuya/hypergeomem)** — Запоминает размер и положение плавающих окон для каждого приложения. (LSPosed)
- **[FanFreeform](https://github.com/oxohang/fanfreeform)** — Быстрый запуск сотовой связи из плавающего окна. (LSPosed)

## Клавиатура и ввод

- **[HyperOS Keyboard Fix](https://github.com/hmqyhm/hyperoskeyboardfix)** — Передаёт горячие клавиши физической клавиатуры выбранным приложениям, макросы клавиатуры и мыши. HyperOS 3/4. (LSPosed)

## Приложения Xiaomi

- **[Fxxk-MiBrowser](https://github.com/duhmatt/fxxk-mibrowser)** — Перенаправляет ссылки, которые HyperOS принудительно открывает в браузере Xiaomi, в браузер по умолчанию. HyperOS 3/4. (LSPosed)
- **[HookBrowser](https://github.com/Xposed-Modules-Repo/com.fuckxiaomi.hookbrowser)** — Снимает принудительную привязку к браузеру Xiaomi: перехватывает переходы из буфера обмена и «распознавание экрана». (LSPosed)
- **[MiuiMusicHelper](https://github.com/daguduiyuan/miuimusichelper)** — Убирает заставку, рекламу и всплывающие окна в музыке Xiaomi, замедляет анимацию плеера. (LSPosed)
- **[MiFitnessAdAway](https://github.com/hao1196561270/mifitnessadaway)** — Убирает рекламные карточки и всплывающие окна в Mi Fitness. (LSPosed)
- **[FamilyGuardHelper](https://github.com/jcchen1107/familyguardhelper)** — Включает удалённую помощь OPPO Family Guard на HyperOS. (LSPosed)
- **[Xiaomi 13 LSPosed Compat](https://github.com/wangtong10086/xiaomi13-lsposed-compat)** — Набор модулей совместимости для Xiaomi 13 на Android 16 (камера, TSM, OMAPI). (LSPosed)
- **[XApps Android Compatibility](https://github.com/thuanmazda/xapps-android-compatibility)** — Порт XApps для MIUI 13/14 и HyperOS 1/2/3. (LSPosed)

## Камера

- **[Xiaomi Master Camera Combo](https://github.com/bjorndith-cmd/mi_master_camera_combo)** — Набор флагманской камеры для Xiaomi 13 Ultra, 14 Pro/Ultra, 15 и 17 Ultra; HyperOS 1.0–3.0. (Magisk/KernelSU)
- **[CameraStylePad](https://github.com/ziyuw-plank/camera-style-pad)** — Панель фотографических стилей в стиле iPhone для камеры Xiaomi. (LSPosed)
- **[Phoenix Camera](https://github.com/benbaobaoshigemi/prometheus-camera)** — Улучшения камеры Xiaomi 14 Ultra; заявлена поддержка HyperOS 3 и 4. (LSPosed)

## Мультимедиа, звук и наушники

- **[HyperLyric](https://github.com/limczhh/hyperlyric)** — Системный текст песни в супер-острове и статус-баре, разные раскладки медиа-карточки. HyperOS 3/4. (LSPosed)
- **[HyperLyrics Enhanced](https://github.com/juren233/hyperlyrics-enhanced)** — Текст песни в супер-острове и на AOD, оптимизация интерфейса Apple Music. (LSPosed)
- **[HyperGlow CN+](https://github.com/aodianjun/com.aodianjun.hyperglow.cnplus)** — Анимированный текст песни на экране блокировки и AOD с караоке-подсветкой и спектром. HyperOS 3/4. (LSPosed)
- **[LyricsIsland](https://github.com/gnawlrak/lyricsisland-lsposed-for-smartisanmusic-revived)** — Текст песни из музыки Smartisan в супер-острове с подсветкой по словам. (LSPosed)
- **[SoundMan](https://github.com/killerprojecte/SoundMan)** — Управление несколькими уровнями громкости и устройствами вывода звука в HyperOS. (LSPosed)
- **[Chengyin](https://github.com/lbao39913-png/chengyin)** — Глобальное улучшение звука: эквалайзер, 3D-окружение, пространственные детали. HyperOS 1/2/3. (LSPosed)
- **[HyperEars](https://github.com/silverpoetry/hyperears)** — Системная интеграция Bluetooth-наушников: карточки, заряд кейса и наушников, шумоподавление. HyperOS 3/4. (LSPosed)
- **[HyperOrig](https://github.com/kirichen-wind/hyperorig)** — Интеграция наушников YuanDao OriG в HyperOS 3/4. (LSPosed)
- **[FIILPods](https://github.com/fnkg9527/fiilpods)** — Системное управление наушниками FIIL. HyperOS 2/3/4. (LSPosed)
- **[AAC-ELD for AirPods](https://github.com/wasdwasd0105/xiaomi-airpods-aac-eld)** — Включает кодек AAC-ELD для AirPods на Xiaomi; проверено на HyperOS 3 и 4. (LSPosed)
- **[HyperPods X](https://github.com/yefeng233/hyperpods-x)** — Интеграция AirPods: всплывающие окна, управление и пространственное аудио с отслеживанием головы. (LSPosed)
- **[HyperPods (MoonPods)](https://github.com/huime180/moonpods)** — Форк Art-Chen/HyperPods: системное управление наушниками OPPO/OnePlus и MOONDROP; супер-остров только на HyperOS 3. (LSPosed)
- **[PuddingPods](https://github.com/lingbai-rong/puddingpods)** — Адаптация наушников MOONDROP PUDDING для HyperOS. (LSPosed)
- **[ClosurePods](https://github.com/nanawwa/closurepods)** — Единое управление наушниками MOONDROP и OPPO. (LSPosed)
- **[Edge2Pods](https://github.com/konakonai/edge2pods)** — Интеграция наушников MOONDROP EDGE 2: шумоподавление, заряд, карточка в центре управления. (LSPosed)

## Сеть и связь

- **[TrafficSIM](https://github.com/l-aros/trafficsim)** — Автоматическое переключение SIM-карты для передачи данных по правилам Wi-Fi. (LSPosed)
- **[Android Hotspot Web](https://github.com/chenchaosuperman-cell/android-hotspot-web)** — Локальная веб-панель управления точкой доступа: расписание, трафик, клиенты, прокси. (KernelSU)
- **[Mirafix](https://github.com/petittux1/mirafix)** — Исправляет ошибку 1008 при трансляции экрана на не-Xiaomi мониторы; описано для HyperOS 3 / Android 16. (KernelSU)
- **[HyperOS FCM & GMS Push Fix](https://github.com/biplobsd/fcm_notification_fix)** — Патчит `services.jar` и `miui-services.jar` на устройстве, устраняя задержки FCM; HyperOS 3+ / Android 16+; WebUI. (KernelSU)
- **[HyperOS FCM Hook](https://github.com/6106757-lab/hyperos-fcm-hook-public)** — Исправляет задержки и пропадание push-уведомлений FCM у зарубежных приложений. (LSPosed)
- **[Fix Netflix L1](https://github.com/xhamon1/fix-netflix-l1)** — Исправляет откат Netflix на Widevine L3 на устройствах с поддержкой L1. (KernelSU/Magisk)
- **[Xiaomi 13T 67W Turbo Charge Fix](https://github.com/nvdorman/xiaomi13t-fastcharge-fix)** — Исправляет ошибку быстрой зарядки 67 Вт на Xiaomi 13T. (KernelSU/Magisk)
- **[MT6639 Wi-Fi 7](https://github.com/hi-jiajun/mt6639-wifi7-dijun)** — Экспериментальный переключатель 6 ГГц и панель состояния для чипа MT6639. HyperOS 3/4. (LSPosed)

## Производительность, батарея и температура

- **[HyperOS Optimizer](https://github.com/tsukiinome/hyperos-optimizer)** — WebUI-инструменты оптимизации: компиляция DEX, очистка, управление памятью. HyperOS 1–3. (KernelSU)
- **[nabu OS3 A16 Toolbox](https://github.com/xinya28/nabu-os3-a16-toolbox)** — Набор для Xiaomi Pad 5: планировщик, батарея, ADB, кнопки стилуса. (KernelSU)
- **[Mi 14 Screen Enhance](https://github.com/bingjiling92/mi14-screen-enhance)** — Повышает базовую яркость экрана Xiaomi 14. (KernelSU)
- **[Xiaomi FanUltra](https://github.com/yunnijian/xiaomi_fanultra)** — Добавляет ультра-режим вентилятора в центр управления. HyperOS 3/4. (LSPosed)
- **[XMillet](https://github.com/univers629/xmillet)** — Управление механизмом «надгробий» Millet в HyperOS 1.0–4.0. (LSPosed)
- **[CoreSurface](https://github.com/mystivara-creator/coresurface)** — Разблокировка флагманских функций Xiaomi: размытие, материалы, плавные углы. HyperOS 3/4. (Magisk/KernelSU)
- **[A2H Hook](https://github.com/bbbomb0/a2hhook)** — Белый список музыкальной тактильной отдачи (Audio to Haptic). HyperOS 2/3/4. (KernelSU + Zygisk)
- **[HyperOS Debloat](https://github.com/wenrouhao/hyperos-debloat)** — Удаление предустановленных приложений: четыре режима, WebUI. HyperOS 3/4. (Magisk/KernelSU)
- **[Hyper Battery Info](https://github.com/hinzdc/hyperbatteryinfo)** — Расширенная телеметрия батареи: здоровье, температура, зарядка; HyperOS 1/2/3/4. (LSPosed)

## Root, приватность и безопасность

- **[Passkey Google Fix](https://github.com/orickmaxx/passkey-google-fix)** — Заставляет Android Credential Manager использовать Google для passkeys вместо Xiaomi. (KernelSU)
- **[HyperOS Google Passkey Router](https://github.com/frame-lix/hypergpm_router_sukisu)** — Направляет passkeys в Google вместо Xiaomi на HyperOS 3/4. (KernelSU)
- **[Bitwarden Passkey Fix](https://github.com/thecountrox/bitwarden-hypros3-fix-module)** — Исправляет работу passkeys в Bitwarden на китайской HyperOS 3. (KernelSU)
- **[MiPay Region Detect Bypass](https://github.com/duolad/mipayregiondetectbypass)** — Снимает проверку региона для запуска Mi Pay двойным нажатием кнопки питания. (LSPosed)
- **[In-Call Volume Fix (AW882xx)](https://github.com/tenirrr/aw882xx-incall-volume-fix)** — Восстанавливает регулировку громкости во время звонка на GSI-прошивках. (Magisk)

## NFC, eSIM и оплата

- **[MiPay4XiaomiEU](https://github.com/reiaccept/mipay4xiaomieu)** — Устанавливает китайские NFC-сервисы (домофонные и транспортные карты, ключи авто) на модифицированные прошивки HyperOS; сборки для HyperOS 3. (KernelSU)
- **[FixMiPay](https://github.com/stevenwin818/magisk-fix-mipay)** — Переносит китайские компоненты Mi Pay и UnionPay на международную прошивку HyperOS 3. (Magisk/KernelSU)

## Планшеты, складные и задний экран

- **[REAREye](https://github.com/killerprojecte/reareye)** — Расширение заднего экрана Xiaomi 17 Pro/Pro Max: белые списки, музыка, текст песни, виджеты и обои. (LSPosed)

## Прочее

- **[HyperModifier StackOnly](https://github.com/cheney34/hypermodifier-stackonly)** — Разрешает складывание виджетов Android в стопку. (LSPosed)
- **[NyaTerm HyperOS Bridge](https://github.com/nyakang/nyaterm-hyperos-bridge)** — Адаптер уведомлений о передаче файлов NyaTerm для HyperOS. (LSPosed)
- **[Lock Screen Widgets](https://github.com/shyam-vadgama/lock-screen-widget-magisk-module)** — Добавляет виджеты на экран блокировки в стиле NothingOS и One UI. (LSPosed + Magisk)
- **[Owly-XOS AirDrop](https://github.com/ha0xin/houji-airdrop)** — Экспериментальная совместимость Xiaomi Share с AirDrop на Xiaomi 14. (LSPosed)
- **[Xiaomi Cloud Port](https://github.com/flben233/micloud-on-anything)** — Перенос облака Xiaomi, галереи и диктофона с Xiaomi 17 на AOSP-устройства. (LSPosed + Magisk/KernelSU)
- **[HyperOS Compatibility Layer](https://github.com/minhtritt1996/hcl-module)** — Слой совместимости для Xiaomi.eu и кастомных прошивок на базе HyperOS; есть профиль для HyperOS 3.0. (Magisk/KernelSU)
- **[LE Audio Props](https://github.com/batten1226/fix-xiaomi13-fuxi--lc3-protocol)** — Включает LE Audio / LC3 и аппаратную разгрузку на Xiaomi 13. (Magisk + LSPosed)
- **[MiTV Beekeeper Tools](https://github.com/packeting1/mitv-beekeeper-tools)** — Оптимизация телевизора Xiaomi Mini LED G Pro 27U (HyperOS 3.0.109): отключение фоновых приложений, лёгкий лаунчер, установка Vector и модулей. (приложение с root-доступом)
- **[FocusPen Pro X](https://github.com/hmqyhm/focuspenprox)** — Жесты, мышь-перо и лазерная кисть для стилуса Xiaomi Focus Pen Pro. HyperOS 3/4. (LSPosed)
- **[FocusPen Pointer](https://github.com/ski-night/focuspenpointer)** — Превращает стилус Focus Pen Pro в воздушный указатель. HyperOS 3–4. (LSPosed)

## Модули для HyperOS без указания версии

Поддержка HyperOS 3 не гарантируется: проверяйте описание и README репозитория.

### Системный интерфейс

- **[XiaomiHelper](https://github.com/howiehchen/xiaomihelper)** — Лёгкий модуль для HyperOS, улучшающий повседневное использование; разрабатывается на Xiaomi 15 Pro. (LSPosed)
- **[MeiWindow](https://github.com/leaf-lsgtky/meiwindow)** — Вызов маленького окна свайпом от нижнего угла экрана, как в Flyme; заявлена поддержка Android 14–16. (LSPosed)
- **[HyperControl](https://github.com/cinexaft/hypercontrol)** — Настройка статус-бара и центра безопасности. (LSPosed)
- **[HyperOS StatusBar Expand](https://github.com/ghostbabylittle/hyperos-statusbar-expand)** — Снимает ограничение на число значков справа в статус-баре. (LSPosed)
- **[HyperCCFit](https://github.com/midori01/hyperccfit)** — Масштабирование и раскладка центра управления. (LSPosed)
- **[HyperClock](https://github.com/lingyanglly/hyperclock)** — Положение и размер часов экрана блокировки и AOD. (LSPosed)
- **[Blur & StatusBar iOS](https://github.com/antoniomalheirs/blur_and_statusbar_ios)** — Заменяет системное размытие и статус-бар на элементы в стиле iOS. (KernelSU/Magisk)
- **[SystemPersist_UIPlugin](https://github.com/antoniomalheirs/systempersist_uiplugin)** — Заменяет панель уведомлений и быстрые настройки. (KernelSU/Magisk)
- **[MIUI/HyperOS Control Center Mod](https://github.com/alex5402/miui-hypros-controlcenter-mod)** — Модифицированный центр управления. (Magisk)
- **[HolePowerRing](https://github.com/little-white3110/powering)** — Кольцо заряда вокруг выреза камеры вместо значка батареи. (LSPosed)
- **[HideNavBar](https://github.com/a709560839/hidenavbar)** — Скрывает полоску навигации. (LSPosed)
- **[HapticFeedback GestureBack](https://github.com/yukonga/hapticfeedback-gestureback)** — Тактильный отклик при отпускании жеста «назад» на устройствах с HapticV2. (LSPosed)
- **[HyperAODZen](https://github.com/buffcow/hyperaodzen)** — Отключает световой эффект уведомлений на AOD в режиме «Не беспокоить». (LSPosed)
- **[UnlockMiMacro](https://github.com/xuanrandev/unlockmimacro)** — Снимает ограничение на автоматические серии нажатий. (LSPosed)
- **[HyperSettingsTileExt](https://github.com/buffcow/hypersettingstileext)** — Расширяет долгое нажатие плитки «Настройки» в центре управления. (LSPosed)
- **[NoWait10s](https://github.com/lidockt/no-wait-10s)** — Убирает 10-секундное ожидание перед нажатием кнопки. (LSPosed)
- **[HyperSelect](https://github.com/yilink1/hyperselect)** — Скрывает «AI-письмо» и «Спросить XiaoAi», управляет меню выделения текста, «Поделиться», «Открыть с помощью» и плитками центра управления. (LSPosed)
- **[BetterMiuiExpress](https://github.com/robotxm/bettermiuiexpress)** — Не показывает детали посылок в сторонних приложениях, подменяя их своим текстом. (LSPosed)
- **[HyperOS AppUpdateUI Hook](https://github.com/blankjun02/hyperos-appupdateui-hook)** — Оформление экрана обновления приложений в стиле Miuix. (LSPosed)
- **[DeviceNameChange](https://github.com/enddream-zm/devicenamechange)** — Снимает ограничение на длину имени устройства в настройках. (LSPosed)
- **[HyperOS ScreenTime Editor](https://github.com/maicy0609/hyperos-screentime-editor)** — Редактор экранного времени в настройках. (LSPosed + root)
- **[Super Island](https://github.com/yunnijian/super-island)** — Расширения фокусных уведомлений и супер-острова. (LSPosed)
- **[PortalStash](https://github.com/iasmndjxjz/portalstash)** — Временное хранилище для «Портала»: длинное нажатие добавляет «отложить», содержимое можно вытащить перетаскиванием. (LSPosed)
- **[HyperPortalContro](https://github.com/idealism101/hyperportalcontro)** — Расширение панели «Портала». (LSPosed)
- **[DisableWallpaperZoom HyperOS](https://github.com/novraincn/disablewallpaperzoom-hyperos)** — Отключает анимацию масштабирования обоев рабочего стола. (LSPosed)
- **[XiaomiCarSickFix](https://github.com/yunyanshaokaojiang/xiaomi-carsickfix)** — Исправляет ошибку, из-за которой оверлей «укачивания» блокирует нажатия в приложениях. (LSPosed)
- **[词岛 (Chidao)](https://github.com/liuxiansheng12369/chidao)** — Текст песни в супер-острове и статус-баре. (LSPosed)
- **[HyperOS SystemUI Lyric](https://github.com/sherlockchiang/hyperos_systemui_lyric)** — Включает системный текст песни в статус-баре. (Magisk/KernelSU)
- **[Blink](https://github.com/shayoo12/blink)** — Напоминание «20-20-20» для глаз с карточкой в супер-острове. (LSPosed)

### Лаунчер, значки и ввод

- **[PigLauncher](https://github.com/dinopig1219/piglauncher)** — Разблокировка и изменение функций лаунчера POCO. (LSPosed)
- **[MIUI Perfect Icons](https://github.com/purainity/miui-perfect-icons)** — Дополняет значки сторонних приложений, собирает MTZ-темы и модули. (LSPosed)
- **[LauncherLayoutBackup](https://github.com/12-yuba/launcherlayoutbackup)** — Резервная копия и восстановление раскладки значков рабочего стола. (LSPosed)
- **[HyperOSLauncherMod](https://github.com/bartuzen/hyperoslaunchermod)** — Изменение размера сетки лаунчера HyperOS (репозиторий архивирован). (LSPosed)
- **[HomeMode4Miui](https://github.com/adaozi/homemode4miui)** — Четвёртый режим лаунчера с интерфейсом GraceLauncher. (LSPosed)
- **[MiSearchBarMod](https://github.com/yuk7/mi_searchbar_mod)** — Модификация строки поиска на рабочем столе. (LSPosed)
- **[Mi Hide Adaptive Icon Stroke](https://github.com/yifeplayte/mi-hide-adaptive-icon-stroke)** — Убирает контур адаптивных значков. (LSPosed)
- **[HyperOpen](https://github.com/qmryqmm/hyperopen)** — Расширение быстрых действий по отпечатку пальца. (LSPosed)
- **[Fingerprint Cataloge](https://github.com/custombeta/fingerprint-cataloge)** — Свои значки и анимации отпечатка пальца: создание, импорт, применение. (LSPosed)
- **[Unlock MIUI IME](https://github.com/rc1844/miui_ime_unlock)** — Снимает ограничение полноэкранной оптимизации для клавиатур. (LSPosed)

### Приложения и ИИ

- **[XiaomiBrowserTuner](https://github.com/hupanxiaozhu/xiaomibrowsertuner)** — Убирает рекламу и лишние элементы в браузере Xiaomi. (LSPosed)
- **[XApps](https://github.com/leekin2/xapps)** — XGoogle, XSecurity и XNotify в одном приложении и одном root-модуле для китайской прошивки HyperOS (Android 15+). (LSPosed + root)
- **[XiaomiPlayStoreFix](https://github.com/leapdragon/xiaomiplaystorefix)** — Исправляет сбои, зависшие загрузки и высокую нагрузку CPU в Google Play из-за встроенного Cronet. (Magisk/Zygisk)
- **[HCUnlock](https://github.com/blade-gen/mi-health-healthconnect-unlock)** — Разблокировка Health Connect в Mi Fitness. (LSPosed)
- **[EmptyAlbumCleaner](https://github.com/cherwing/emptyalbumcleaner)** — Массовое удаление пустых альбомов в галерее. (LSPosed)
- **[DuokanTuner](https://github.com/hupanxiaozhu/duokantuner)** — Упрощение нижней панели и удаление рекламы в читалке Duokan. (LSPosed)
- **[FuckMiuiPasswords](https://github.com/zjw2017/fuckmiuipasswords)** — Разблокирует passkeys в «Управлении паролями» Xiaomi для Telegram, X и других приложений. (LSPosed)
- **[HyperOS Autofill Fix](https://github.com/katiusu/hyperos-autofill-fix)** — Не даёт компоненту безопасности HyperOS сбрасывать сторонние менеджеры паролей. (LSPosed)
- **[HyperosAutoTaskPlus](https://github.com/luanmuc/hyperosautotaskplus)** — Дополнительные условия для «Автоматических задач» (подключение и отключение Wi-Fi). (LSPosed)
- **[MiClawApiBridge](https://github.com/guocheng1378/miclawapibridge)** — Предоставляет Xiaomi Super AI как локальный OpenAI-совместимый HTTP API. (LSPosed)
- **[XiaoAiApiBridge](https://github.com/maoyuna0w0/xiaoaiapibridge)** — Предоставляет XiaoAi как локальный OpenAI-совместимый HTTP API. (LSPosed)
- **[hyperGPT](https://github.com/ziyuw-plank/hypergpt)** — Долгое нажатие кнопки питания вызывает голосовой режим ChatGPT вместо XiaoAi. (LSPosed)
- **[HyperAiNotificationCloud](https://github.com/finall1008/hyperainotificationcloud)** — Сводки уведомлений через облачные языковые модели. (LSPosed)
- **[HyperGemini](https://github.com/cy1499279216-del/hypergemini)** — Быстрый запуск Google Gemini на HyperOS, защита от заморозки и оптимизация памяти. (Magisk/KernelSU)
- **[Gemini Default Assistant Keeper](https://github.com/arimacose/keep_default_assistant_as_gemini)** — Не даёт HyperOS сбрасывать Gemini как помощника по умолчанию. (Magisk/KernelSU/APatch)
- **[Hyper Assistant Persist](https://github.com/onlymykazari/hyper-assistant-persist)** — Сохраняет запуск цифрового помощника долгим нажатием кнопки питания на китайской HyperOS. (KernelSU/Magisk)
- **[MIUI PowerKeeper Hack](https://github.com/ayanamist/miui-powerkeeper-hack)** — Маскирует «Питание и производительность» под международную версию, чтобы GMS не ограничивался. (LSPosed)
- **[Pickup Code Grabber](https://github.com/o-kai/xiaomi-hyperos-pickup-code-grabber)** — Извлекает коды получения заказов из SMS и уведомлений, виджет на рабочем столе. (LSPosed)

### Звук и наушники

- **[Mi-HyperOS-AudioIO](https://github.com/huberhayu/mi-hyperos-audioio)** — Улучшает звук и обработку аудио на Xiaomi и Redmi. (Magisk/KernelSU)
- **[Audio X (13T Pro / K60 Ultra)](https://github.com/winamin/xiaomi-13t-pro-redmi-k60-ultra-audio-x)** — Оптимизация динамиков для Xiaomi 13T Pro и Redmi K60 Ultra. (Magisk/KernelSU)
- **[Nuwa LE Audio Unlock](https://github.com/themerror/nuwa-le-audio-fix)** — Включает LE Audio на Xiaomi 13 Pro, отключённый прошивкой. (Magisk)
- **[HyperOS HeadsetPopupCustomizer](https://github.com/wild0408/hyperos-headsetpopupcustomizer)** — Настройка всплывающего окна подключения наушников. (LSPosed)
- **[EarfunHyper](https://github.com/nekohy/earfunhyper)** — Интеграция наушников EarFun Air Pro 4: заряд, шумоподавление, жесты. (LSPosed)
- **[HyperTorch](https://github.com/aetherpx/hypertorch)** — Настройка панели фонарика и яркости. (LSPosed)
- **[MediaControlTweak](https://github.com/rcmiku/mediacontroltweak)** — Настройка панели управления музыкой. (LSPosed)
- **[AOD Single-Tap Wake](https://github.com/zxhzxhz/tapwake)** — Одиночное нажатие на AOD включает экран. (Magisk/KernelSU)

### Сеть

- **[ModemPro](https://github.com/weverses/modempro)** — Улучшение модема: двухсимочный 5G, новые диапазоны, умное переключение SIM. (LSPosed)
- **[MTB Tool](https://github.com/alfnnnnyy/mtbtool-module)** — Управление EFS NV модема Qualcomm: блокировка диапазонов, чтение и запись NV, мониторинг сот. (Magisk/KernelSU)
- **[FlClash VPN Fix](https://github.com/fouc3-mirror/hyperos-flclash-vpn-fix)** — Исправляет невозможность запуска VPN в FlClash на HyperOS/MIUI. (KernelSU/Magisk)
- **[HyperSIM](https://github.com/epiphany311/hypersim)** — Показывает остаток трафика и баланс оператора в центре управления. (KernelSU)

### Производительность и батарея

- **[MemeUI Enhancer](https://github.com/iamlooper/memeui-enhancer)** — Твики MIUI/HyperOS для экономии батареи и производительности. (Magisk/KernelSU/APatch)
- **[Hyper Optimize](https://github.com/tatshsiow/hyperoptimize)** — Оптимизация системных и ядерных параметров для снижения расхода энергии. (Magisk/KernelSU)
- **[Seto Thermal Control](https://github.com/setoskins/setoskins_thermal)** — Расширенное управление температурой для MIUI/HyperOS. (Magisk/KernelSU)
- **[MiThermal Tuner](https://github.com/colorxi/mithermaltuner)** — Мониторинг и настройка mi_thermald с расшифровкой зашифрованной конфигурации. (Magisk/KernelSU + приложение)
- **[Kill HyperOS Preload](https://github.com/noelle20233/kill-hyperos-preload)** — Отключает предзагрузку приложений, расходующую батарею. (KernelSU)
- **[dex2oat All-Core Unlock](https://github.com/fnyoat/unlock_core_for_dex2oat)** — Разрешает dex2oat использовать все ядра CPU. (KernelSU/Magisk)
- **[POCO Perfgov](https://github.com/rianprei/poco-perfgov-magisk)** — Фиксирует governor CPU и GPU Mali в режиме performance. (Magisk)
- **[99 HyperOS Tweaks](https://github.com/chumra-max/99_hyperos_tweaks)** — Консервативные твики производительности, LMK и ZRAM. (Magisk/KernelSU)
- **[HyperOS Tweaker](https://github.com/codeenk/hyperos_tweaker)** — Удаление предустановленных приложений, управление памятью и оптимизация батареи. (Magisk)
- **[ChargeProtectSetter](https://github.com/hank9999/chargeprotectsetter)** — Настройка уровня заряда для защиты батареи. (LSPosed)
- **[HyperSmartCharge](https://github.com/buffcow/hypersmartcharge)** — Включает умное отключение зарядки вне навигации на поддерживаемых устройствах. (LSPosed)
- **[Cryostasis](https://github.com/aotianneo/cryostasis)** — Перенаправляет выключение при низком заряде в режим ультра-экономии. (LSPosed)
- **[Warsaw Fan Control](https://github.com/sonnetoend/warsaw-fan-control)** — Управление встроенным вентилятором: работа при выключенном экране, турбо-режим, скорость по приложениям. (LSPosed)
- **[RefreshRateSwitcher](https://github.com/xgmrxxc/refreshrateswitcher)** — Переключение и блокировка частоты обновления, автоматически по приложениям. (KernelSU)

### Root, приватность и безопасность

- **[Don't mind me](https://github.com/tungnguyensnk/dont_mind_me)** — Скрытие рута, Play Integrity, подмена свойств сборки и исправление задержки push-уведомлений; WebUI. (KernelSU/APatch)
- **[euPIF](https://github.com/nedorazrab0/eupif)** — Готовый `pif.json` от Xiaomi.eu для Play Integrity Fix. (Magisk/KernelSU)
- **[Camouflage Xiaomi 15 Pro](https://github.com/clcwpwqi/camouflage-xiaomi-15-pro)** — Маскирует устройство под Xiaomi 15 Pro (модель, код, отпечаток). (Magisk)
- **[FuckMIUIHelperService](https://github.com/baka-sky/fuckmiuihelperservice)** — Отключает проблемный системный сервис-помощник HyperOS. (KernelSU/Magisk)
- **[XSOF Privacy](https://github.com/yunyizea/xsof-privacy)** — Перехватывает в телефоне Xiaomi (XSOF) поведение, связанное с антифрод-проверками и записью данных. (LSPosed)
- **[NoMiTrust](https://github.com/tigergalaxy1st/nomitrust)** — Блокирует сервис MiTrust. (LSPosed)
- **[MIUI Blank Pass Ultra](https://github.com/a285865818-crypto/miui-blank-pass-ultra)** — Возвращает пустые данные на запросы разрешений и личной информации. (LSPosed)
- **[HideMIUIClipboardDialog](https://github.com/zerorooot/hidemiuiclipboarddialog)** — Скрывает диалог доступа к буферу обмена. (LSPosed)
- **[HyperOS Accessibility Fix](https://github.com/chkndrp/hyperos-accessibility-fix)** — Не даёт HyperOS случайно отключать службы доступности. (Magisk/KernelSU)
- **[Xiaomi USB Security Bypass](https://github.com/cherwing/xiaomi_usb_security_bypass)** — Включает USB-отладку и установку по USB без аккаунта Mi и SIM-карты. (Magisk)
- **[Enable MIUI ADB](https://github.com/Ylarod/enable-miui-adb)** — Включает `adb install` на MIUI/HyperOS без входа в аккаунт и проверки SIM. (Magisk)
- **[No-SIM USB Debug & Install Unlock](https://github.com/vip-svip/nosim_adb_unlock)** — Принудительно включает USB-отладку и установку без SIM-карты. (Magisk/KernelSU/APatch)
- **[HyperTrust](https://github.com/Xposed-Modules-Repo/io.github.stevenwin818.hypertrust)** — Восстанавливает скрытую функцию «Продлить разблокировку» (Smart Lock). (LSPosed)

### Google и GMS

- **[HyperOS Notification Fix](https://github.com/sajidifti/hyperos-notification-fix)** — Не даёт PowerMillet и Greeze замораживать Google Play Services; WebUI с переключателями. (Magisk/KernelSU/APatch)
- **[HyperOS Sync Patch](https://github.com/sherlockchiang/hyperos_sync_patch)** — Восстанавливает синхронизацию контактов, календаря и истории местоположений Google на китайской прошивке. (Magisk/KernelSU)

### NFC, eSIM и оплата

- **[MISmartCards](https://github.com/dr-tsng/mismartcards)** — Включает эмуляцию NFC-карт на глобальных и европейских прошивках Xiaomi. (Magisk/KernelSU)
- **[Xiaomi eSIM LPA](https://github.com/tehcneko/xiaomiesimlpa)** — Добавляет управление eSIM на Xiaomi с прошивками без поддержки eSIM. (Magisk/KernelSU)

### Темы, шрифты и загрузка

- **[MIUI Monet Project](https://github.com/miui-monet-project/module)** — Динамические цвета Material You из обоев для системных приложений MIUI и HyperOS. (Magisk/KernelSU)
- **[DisableMiFontOverlay](https://github.com/yukonga/disablemifontoverlay)** — Отключает наложение шрифтов Xiaomi. (Zygisk)
- **[MiSans for Android](https://github.com/nangongjing1/misans-module-for-magisk)** — Шрифт MiSans для AOSP и устаревших устройств MIUI 13+. (Magisk/KernelSU)
- **[MiSans](https://github.com/adivenxnataly/misans)** — Устанавливает шрифт MiSans. (Magisk/KernelSU)
- **[MIUI Theme Extension](https://github.com/purainity/miui-theme-extension)** — Разблокирует платные темы, шрифты и значки, разрешает импорт сторонних тем. (LSPosed)
- **[HyperOS Boot Animation Module](https://github.com/disbishxb/hyperos-boot-animation-module)** — Замена загрузочной анимации без изменения разделов. (Magisk/KernelSU)
- **[bootifyX](https://github.com/p1xagon/bootifyx)** — Системная замена загрузочной анимации. (KernelSU)
- **[Magisk HyperOS CustomBoot](https://github.com/schnitzelpommes/magisk-hyperos-customboot)** — Замена загрузочной анимации на свою. (Magisk)

### Планшеты и задний экран

- **[Xiaomi Pad Application Mixin](https://github.com/sothx/xiaomi-pad-application-mixin)** — Добавляет «Портал», плавающий шар и образовательный центр на планшеты HyperOS. (Magisk)
- **[PadAdapt](https://github.com/pangziqiang/padadapt)** — Растягивает приложения на весь экран планшета в альбомной ориентации. (LSPosed)
- **[Xiaomi Stylus Buttons](https://github.com/hagb/xiaomi-stylus-buttons)** — Переназначает кнопки стилуса Xiaomi Pad 6. (Magisk)
- **[RELEGION](https://github.com/northstark-lvy/lenovopen-hyperos)** — Адаптация стилуса Lenovo: статус, заряд, боковая кнопка, межсетевое взаимодействие, высокая частота в играх. (LSPosed/Vector)
- **[HyperDeX](https://github.com/ctrl-spidey/hyperdex)** — Два режима рабочего стола для планшетов Xiaomi: штатная рабочая станция или классический DeX. (LSPosed)
- **[ZHITool](https://github.com/xzowo/zhitool)** — Инструменты заднего экрана Xiaomi 17: запуск приложений, скриншоты, запись, DPI, текст песни. (LSPosed + root)
- **[RearScreen AppCard Preset](https://github.com/zilewang7/xiaomi-rearscreen-appcard-preset)** — Добавляет недостающие карточки в центр приложений заднего экрана Xiaomi 17 Pro. (Magisk/KernelSU)
- **[Janus](https://github.com/penguinyzsh/janus)** — Расширение заднего экрана Xiaomi: снятие ограничений на музыку и живые обои. (LSPosed)

### Деблоат

- **[Bloatware Slayer](https://github.com/astoritin/bloatwareslayer)** — Системное удаление предустановленных приложений без изменения разделов. (Magisk)
- **[Miui/HyperOS Debloater](https://github.com/div-vishal-07/hyperos-miui_debloater_plugin-module)** — Удаление приложений Google и Xiaomi с сохранением данных. (Magisk/KernelSU)
- **[Systemless DeBloater Xiaomi](https://github.com/systemless-debloaters/systemless_debloater_xiaomi)** — Системное удаление предустановленных приложений Xiaomi. (Magisk)
- **[CN ROM Debloater](https://github.com/tinlera/cn-based_rom-debloater)** — Очистка предустановленных приложений китайских прошивок (MIUI, HyperOS, ColorOS и др.). (LSPosed)
- **[Magisk Module MIUI CN2Global](https://github.com/androplus-org/magisk-module-miui-cn2global)** — Добавляет языки в китайскую прошивку MIUI/HyperOS. (Magisk)

### Обмен данными

- **[MiSharePlus](https://github.com/keaeye/mishareplus-magisk)** — Расширенная версия «Ми Шэра» с интегрированным MIUI Core. (Magisk)
- **[Keep MiShare on](https://github.com/patrick-ze/magisk-keepmishareon)** — Постоянно держит «Ми Шэр» включённым. (Magisk)
- **[MiShareDesktopTweaks](https://github.com/ayyy7128/misharedesktoptweaks)** — Улучшения для Mi Share Desktop и совместной работы между экранами. (LSPosed)
- **[HyperConnectToolkit](https://github.com/silverpoetry/hyperconnecttoolkit)** — Совместимость планшетов HyperOS: передача уведомлений, потоковая передача приложений, MiLink. (LSPosed)

### Локализация

- **[vi-VN Xiaomi](https://github.com/YuYu-VN/vi-VN_Xiaomi)** — Вьетнамская локализация Xiaomi. (Magisk)
- **[VietHoaOS](https://github.com/torrytran/moduleviethoaos)** — Вьетнамская локализация, настройка и оптимизация системы. (Magisk/KernelSU)

### Прочее

- **[HyperUnlocked](https://github.com/ukriu/hyperunlocked)** — Разблокирует функции камеры, дисплея и интерфейса на всех устройствах Xiaomi. (Magisk/KernelSU/APatch)
- **[FullAODForHyperOS](https://github.com/rainophey/fullaodforhyperos)** — Включает функции устройства, отключённые по умолчанию. (Magisk)
- **[Mi Use AOSP Share Sheet](https://github.com/yifeplayte/mi-use-aosp-share-sheet)** — Возвращает системные окна «Поделиться» и «Открыть с помощью» из AOSP. (LSPosed)
- **[FkHDR](https://github.com/huniangitb/fkhdr)** — Исправление яркости HDR и `hdrSdrRatio` на ColorOS и HyperOS. (LSPosed)
- **[MI Screen HDR Enhanced](https://github.com/timenexsakura/mi-screen-hdr-enhanced)** — Сохраняет данные яркости HDR на скриншотах Xiaomi. (LSPosed + KSU/Magisk)
- **[AARoleFix](https://github.com/choultion-rudas/aarolefix)** — Исправляет роли Android Auto на китайских прошивках. (Magisk)
- **[Leica Camera Enabler](https://github.com/mexusbg/nezha-leica-camera-enabler)** — Включает функции Leica в камере Xiaomi 17 Ultra. (Magisk/KernelSU + LSPosed)
