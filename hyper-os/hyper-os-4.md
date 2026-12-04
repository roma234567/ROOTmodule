# HyperOS 4

Модули для Xiaomi HyperOS 4 (Android 17). В список попали только модули, у которых HyperOS 4 (или Android 17) упомянут в описании, темах, `module.prop` или README репозитория.

- Записи с пометкой «HyperOS 3/4» (или «HyperOS 2/3/4») продублированы в файле [`hyper-os-3.md`](hyper-os-3.md).
- В скобках указан тип модуля: **LSPosed** — Xposed-модуль (нужен LSPosed или Vector), **Magisk/KernelSU** — прошиваемый root-модуль, **Zygisk** — модуль Zygisk.
- Списки собраны по открытым репозиториям GitHub и не проверялись установкой на устройство.

## Системный интерфейс и статус-бар

- **[Pengeek (米客)](https://github.com/monwf/customiuizer)** — Форк CustoMIUIzer для HyperOS 4 и Android 17+: кастомизация статус-бара, уведомлений, лаунчера, жестов и системных приложений. (LSPosed)
- **[HyperChanger](https://github.com/coldp/hyperchanger)** — Кастомизация HyperOS 4: центр управления, системный интерфейс, экран блокировки, камера, настройки и задний экран. (LSPosed)
- **[HyperTweak](https://github.com/takekazex/hypertweak)** — Набор личных твиков для HyperOS 4 (Android 17); минимальная поддерживаемая версия — HyperOS 3. (LSPosed)
- **[HyperModifier](https://github.com/aritxonly/hypermodifier)** — Лёгкая доработка системного интерфейса HyperOS 4, включая эффект «жидкого стекла» HyperGlassify. (LSPosed)
- **[HyperLight](https://github.com/Xposed-Modules-Repo/com.kiminonawa.hyperlight)** — Настраиваемое «мягкое стекло» для панели уведомлений, центра управления и экрана блокировки; часы, стопка уведомлений, ползунок громкости. (LSPosed)
- **[HyperGlass](https://github.com/finall1008/hyperglass)** — Стеклянные значки и виджеты для HyperOS 4. (LSPosed)
- **[HyperDuo](https://github.com/yixing233/hyperduo)** — Значок в статус-баре в стиле iPhone Duo (три в одном); полностью проверен на HyperOS 4. (LSPosed)
- **[Guiyuan](https://github.com/chs-haple/guiyuan)** — Единый индикатор батареи, мобильной сети и Wi-Fi в статус-баре HyperOS 4. (LSPosed)
- **[HyperBackground](https://github.com/solomonstery/hyperbackground)** — Настройка системного фона и оформления. HyperOS 3/4. (LSPosed)
- **[iLayoutSettings](https://github.com/remoparrot/ilayoutsettings)** — Главный экран «Настроек» в стиле iOS: перестановка пунктов, карточки, нижняя строка поиска. HyperOS 3/4. (LSPosed)
- **[Hyper-Eternity](https://github.com/gemugi/hyper-eternity)** — Переделка уведомлений, всплывающих окон, экрана блокировки и медиаплеера в стиле iOS/OriginOS. HyperOS 3/4. (LSPosed)
- **[HyperCapsule](https://github.com/aut520/hypercapsule)** — Двойные капсулы в статус-баре для HyperOS 1–4. (LSPosed)
- **[MiuiBackGestureHook](https://github.com/wxxsfxyzm/miuibackgesturehook)** — Возвращает жесты AOSP и предиктивное возвращение на Xiaomi с Android 16/17. (LSPosed)
- **[HyperOS Shade Blend Controller](https://github.com/healer-01/hyperos-shade-blend-colors-controller)** — Регулировка затемнения фона центра управления и панели уведомлений. (LSPosed)
- **[HyperStatusBar](https://github.com/zoulin3/hyperstatusbar)** — Скрытие индикаторов приватности и управление содержимым статус-бара; исправляет падения SystemUI. (LSPosed)
- **[HyperOS Notification Count](https://github.com/gkeyes/hyperos-notification-count)** — Заменяет значки приложений в статус-баре на счётчик уведомлений. (LSPosed)
- **[HyperOS4NotificationImportance](https://github.com/blacktom222/hyperos4notificationimportance)** — Возвращает скрытую настройку «важность уведомлений» и прячет значки маловажных уведомлений. (LSPosed)
- **[HyperNotifyTweaks](https://github.com/imaegoo/hypernotifytweaks)** — Мелкие твики SystemUI: уведомления не попадают в историю, группировка отключается. (LSPosed)
- **[hyperOSNotImportant](https://github.com/soulpursuit/hyperosnotimportant)** — Возвращает классические «неважные уведомления» из MIUI. (LSPosed)
- **[StatusBarForceClose](https://github.com/wayneshao/statusbarforceclose)** — Двойное нажатие на статус-бар принудительно закрывает текущее приложение. (LSPosed)
- **[HyperOS Old Control Center Toggle](https://github.com/darkozof/hyperos-old-control-center-toggle)** — Переключение между классической шторкой MIUI и центром управления HyperOS кнопкой Action. (Magisk/KernelSU)
- **[FixHyperOSClockAnim](https://github.com/ugwap/fixhyperosclockanim)** — Плавная анимация часов экрана блокировки (масштаб и затухание). (LSPosed)
- **[OmniRing](https://github.com/tvtjiesen/omniring)** — Универсальное кольцо масштабирования; поддерживается только HyperOS 4. (LSPosed)
- **[HyperOS 4 Dock Sink](https://github.com/chasers7ar-prog/hyperosdocksink)** — Опускание дока и настройка раскладки рабочего стола через Zygisk Next Hyos Runtime. (Zygisk)
- **[FiveGTile](https://github.com/usama6878786/fivegtile)** — Плитка быстрых настроек для переключения 5G. (LSPosed)
- **[Hyper5G Switch](https://github.com/buffcow/hyper5gswitch)** — Добавляет переключатель 5G в панель мобильной сети и умеет принудительно включать 5G на HyperOS 4. (LSPosed)
- **[Unbind Brightness](https://github.com/hqyue/unbind-brightness)** — Запрещает видеоприложениям менять системную яркость; поведение как на HyperOS 3. (LSPosed)
- **[AppVolumeBarHook](https://github.com/leaf-lsgtky/appvolumebarhook)** — Настройка ползунка громкости приложений, включая стеклянные материалы. HyperOS 3/4. (LSPosed)
- **[HyperVolumeFine](https://github.com/usama6878786/hypervolumefine)** — Делает 29 уровней громкости Xiaomi 100-ступенчатыми с точной настройкой в нижнем диапазоне. (LSPosed)
- **[Mi Volume Enhanced](https://github.com/lcebot/mi-volume-enhanced)** — Шумоподавление и громкость по приложениям прямо в панели громкости. (LSPosed)
- **[HyperDusk](https://github.com/mcxiaochenn/hyperdusk)** — Жесты «касание по спинке → фонарик» и «двойное нажатие громкости вверх», импорт локальных тем `.mtz`. (LSPosed)
- **[EtaGesture](https://github.com/mikudream/etagesture)** — Двойное нажатие по полосе жестов вызывает плавающее окно помощника Eta. (LSPosed)
- **[AI Key Plus](https://github.com/jumaoli/aikey-plus-lsp)** — Перехват кнопки AI: одиночное, двойное, тройное нажатие и удержание, свои действия и виджет на заднем экране. (LSPosed + root)
- **[MakeFontsGreatAgain](https://github.com/numbersf/makefontsgreatagain)** — Системная замена шрифтов с маскированием шрифтов Google Play Services и фильтром диапазонов Unicode; адаптирован под HyperOS 4. (LSPosed + Magisk/KernelSU)

## Уведомления и супер-остров

- **[HyperIsland](https://github.com/1812z/hyperisland)** — Расширенные уведомления в супер-острове. HyperOS 3/4. (LSPosed)
- **[DSHA Island](https://github.com/ralsei1337/dsha-island)** — Адаптация супер-острова HyperOS 4 для DSHA: root-модуль и облегчённая версия без root. HyperOS 3/4. (LSPosed)
- **[SubwayIsland](https://github.com/baiyigrey/subwayisland)** — Выводит навигацию метро и автобусов из Baidu и AMap в супер-остров. (LSPosed)
- **[HyperTorchIsland](https://github.com/leset0ng/hypertorchisland)** — Регулировка яркости фонарика прямо в супер-острове. (LSPosed)
- **[LocalAiNotif](https://github.com/internetbugs/localainotif-for-hyperos)** — Локальная языковая модель суммирует уведомления, выделяет важные и снижает отвлечения. (LSPosed)
- **[FocusRestore](https://github.com/imkani/focusrestore)** — Возвращает отображение фокусных уведомлений в статус-баре, как было на HyperOS 2. HyperOS 3/4. (LSPosed)
- **[FocusReturn](https://github.com/guchnn/focusreturn)** — Возвращает фокусные уведомления на HyperOS 4 с настройкой шрифта, цвета, значков, положения и нажатия. (LSPosed)
- **[AutoExpandNotifications](https://github.com/kvmy666/-autoexpandnotifications)** — Автоматически раскрывает уведомления; в таблице поддержки есть HyperOS 2/3/4. (LSPosed)

## Экран блокировки, AOD и обои

- **[HyperMusicCover Enhanced](https://github.com/lewewe/hypermusiccover-enhanced)** — Улучшенная музыкальная заставка экрана блокировки с поддержкой складных экранов; только HyperOS 4. (LSPosed)
- **[HyperLockMusic](https://github.com/leowalk0613/hyperlockmusic)** — Перерисовка обложек и текста песни на экране блокировки и AOD, расширенные медиакнопки. (LSPosed)
- **[HyperExtreme](https://github.com/22frederic/hyperextreme)** — Пространственные, растровые и «живые» обои; адаптировано только под HyperOS 4. (LSPosed)
- **[GravityWall](https://github.com/jawnd/gravitywall)** — Многослойные обои с параллаксом от гироскопа на экране блокировки. (LSPosed)
- **[HyperOS 3/4 Scroll Setter](https://github.com/blizzardan225/hyperos3scrollsetter)** — Делает обои прокручиваемыми вместе с экраном. HyperOS 3/4. (LSPosed)
- **[TabletAOD](https://github.com/silverpoetry/tabletaod)** — Полноценный AOD для планшетов HyperOS 4 с адаптивной яркостью LCD. (LSPosed + KernelSU)
- **[AodNotificationRing](https://github.com/onlyjco/aodnotificationring-for-hyperos4)** — Добавляет кольца уведомлений к световому эффекту AOD. (LSPosed)
- **[PinSwipe](https://github.com/z7ui/pinswipe)** — Ввод PIN на экране блокировки свайпом, как в Flyme. (LSPosed)
- **[CallRecAuto](https://github.com/chqchshj/hyperos-callrec-overlay)** — Автоматически открывает диктофон поверх звонка и расшифровывает речь для телефонных и сторонних звонков. (LSPosed)

## Лаунчер, рабочий стол и значки

- **[HyperMax](https://github.com/lds-xiaoye/hypermax)** — Модификация рабочего стола HyperOS 4: сетка, док, папки и жесты. (LSPosed)
- **[MonoIcon](https://github.com/jerrey-liang/monoicon)** — Перерисовывает значки приложений HyperOS в одноцветные темы Material You. (LSPosed)
- **[Ruoguang Glass](https://github.com/gjwjy/ruoguang-glass)** — Материал «мягкого стекла» для рабочего стола HyperOS 4. (LSPosed)
- **[Deskly](https://github.com/cobylinweiqi/deskly)** — Сортировка значков рабочего стола по цвету или функции, резервная копия раскладки. (LSPosed)
- **[HyperOS Drawer Initials](https://github.com/sw1313/hyperos-drawer-initials)** — Поиск в ящике приложений по первым буквам пиньиня с любой позиции названия. (LSPosed)
- **[HyperOS Home Wallpaper Fix](https://github.com/cr4player/hyperos-home-wallpaper-fix)** — Исправляет ошибку обоев рабочего стола на Android 17 и пропадание значка живых обоев. (LSPosed)
- **[HyperGestures](https://github.com/mexusbg/hypergestures)** — Полноэкранные жесты и недавние приложения в стиле HyperOS со сторонним лаунчером. (KernelSU)
- **[HyperOS WallKit](https://github.com/liuliu-qaq/hyperos_wallkit)** — Менеджер наборов динамических обоев для планшетов HyperOS 4. (KernelSU)

## Жесты, окна и многозадачность

- **[Mi Step](https://github.com/jiusis/mistep)** — Многозадачность для HyperOS 2/3/4: настоящие плавающие окна, смена главного и дочернего окна, окна без ограничений. (LSPosed)
- **[OneStepLite](https://github.com/zerohomers0/onesteplite)** — Одно главное окно и три плавающих, видео поверх, закрепление альбомных приложений. (LSPosed)
- **[MiFreeformUnbounded](https://github.com/nanjimenwai41-oss/mifreeformunbounded)** — Свободные окна, стеклянные часы экрана блокировки и глубина супер-обоев. HyperOS 3/4. (LSPosed)
- **[HyperOS4 SmallWindow Input Filter](https://github.com/zilewang7/hyperos4smallwindowinputfilter)** — Возвращает старый жест двух пальцев для маленького окна. (LSPosed)
- **[MiniBar Hide](https://github.com/wanzai40/minibar-hide-xposed)** — Скрывает полоску-подсказку маленького окна и освобождает занимаемое место. (LSPosed)
- **[HyperDesktopUnlock](https://github.com/the-marox/hyperdesktopunlock)** — Разблокирует режим рабочего стола Android 17 на внешнем мониторе: второй экран вместо зеркалирования. (LSPosed)
- **[HyperOSDisplayDeadlockFix](https://github.com/hxlh50k/hyperosdisplaydeadlockfix)** — Исправляет взаимную блокировку system_server (дисплей, яркость, оконный менеджер). (LSPosed)

## Клавиатура и ввод

- **[XiaoAiTypeUnblock](https://github.com/lm060719/xiaoaitypeunblock)** — Снимает ограничения встроенной клавиатуры «Супер Сяоай» (HyperOS 4 / Android 17). (LSPosed)
- **[FancyXiaoAiType](https://github.com/skyshadowhero/fancyxiaoaitype)** — Оформление клавиатуры XiaoAi, кнопки управления плавающим окном и курсор для планшетов HyperOS 4. (LSPosed)
- **[MOS Input Glass](https://github.com/superboyyy/mos-input-glass)** — Системный стеклянный материал для клавиатур WeChat и Doubao. (LSPosed)
- **[Sogou IME Enhancer](https://github.com/kirito787-neet/sogou-ime-enhancer)** — Включает полноэкранную нижнюю панель и убирает рекламу в официальной клавиатуре Sogou. (LSPosed)
- **[WeType Tool](https://github.com/0x1e93d/wetype-tool)** — Жесты, буфер обмена, панель редактирования, автозаполнение и темы для клавиатуры WeChat; есть версия без root. (LSPosed)
- **[HyperOS Keyboard Fix](https://github.com/hmqyhm/hyperoskeyboardfix)** — Передаёт горячие клавиши физической клавиатуры выбранным приложениям, макросы клавиатуры и мыши. HyperOS 3/4. (LSPosed)
- **[WeType UI Enhanced](https://github.com/neoruaa/wetype_ui_enhanced)** — Оформление клавиатуры WeChat и снятие ограничений полноэкранной оптимизации; тестировалось на HyperOS 4.0.0.27 Beta. (LSPosed)
- **[KeyFill](https://github.com/zrmugua/keyfill)** — Встроенное автозаполнение для WeChat, XiaoAi, Sogou, Baidu, iFlytek и Doubao, разблокировка passkeys HyperOS; проверено на HyperOS 4.0. (LSPosed)

## Приложения Xiaomi

- **[Fxxk-MiBrowser](https://github.com/duhmatt/fxxk-mibrowser)** — Перенаправляет ссылки, которые HyperOS принудительно открывает в браузере Xiaomi, в браузер по умолчанию. HyperOS 3/4. (LSPosed)
- **[HyperStoreHelper](https://github.com/daguduiyuan/hyperstorehelper)** — Очистка магазина приложений Xiaomi от рекламы и лишних элементов. (LSPosed)
- **[DownloadProviderMod](https://github.com/laoch832/downloadprovidermod)** — Убирает рекламу в менеджере загрузок Xiaomi и перенаправляет загрузки Edge в системный загрузчик. (LSPosed)
- **[OS4 InstallerVerify Bypass](https://github.com/huyil/os4-installerverify-bypass)** — Отключает проверку «частые установки → риск» в установщике пакетов HyperOS 4. (LSPosed)
- **[GallerySrgbFix](https://github.com/lan13443/google-photo-on-xringo1)** — Исправляет пожелтение и сдвиг цвета в Google Фото и галерее Xiaomi на платформе XRING O1. (Zygisk)
- **[HyperAlarmPlus](https://github.com/daguduiyuan/hyperalarmplus)** — Добавляет повтор будильника «рабочие дни, включая субботу». (LSPosed)
- **[ClockWitness](https://github.com/sora520/xiaomi-clock-witness)** — Записывает, срабатывал ли будильник в приложении «Часы» Xiaomi. (LSPosed)
- **[Xiaomi-NetDisk](https://github.com/yunyanshaokaojiang/xiaomi-netdisk)** — Подключает папки WebDAV и SMB в файловом менеджере Xiaomi. (LSPosed)
- **[HyperOS OTA Blocker](https://github.com/iammaplezeng/hyperos-ota-blocker)** — Отключает системные обновления (проверено на Xiaomi 15 Ultra). (LSPosed)
- **[CardFace (卡面工坊)](https://github.com/miambao/cardface-miuix)** — Замена изображения карты в «Смарт-картах» Xiaomi; проверялось на Xiaomi 15 Pro с HyperOS 4. (LSPosed)

## Камера

- **[Phoenix Camera](https://github.com/benbaobaoshigemi/prometheus-camera)** — Улучшения камеры Xiaomi 14 Ultra; заявлена поддержка HyperOS 3 и 4. (LSPosed)

## Мультимедиа, звук и наушники

- **[HyperLyric](https://github.com/limczhh/hyperlyric)** — Системный текст песни в супер-острове и статус-баре, разные раскладки медиа-карточки. HyperOS 3/4. (LSPosed)
- **[HyperLyrics Enhanced](https://github.com/juren233/hyperlyrics-enhanced)** — Текст песни в супер-острове и на AOD, оптимизация интерфейса Apple Music. (LSPosed)
- **[HyperGlow CN+](https://github.com/aodianjun/com.aodianjun.hyperglow.cnplus)** — Анимированный текст песни на экране блокировки и AOD с караоке-подсветкой и спектром. HyperOS 3/4. (LSPosed)
- **[Aurora](https://github.com/shisjsji/aurora)** — Многополосный эквалайзер, подключаемый к сессиям воспроизведения; сделан для Xiaomi 17 и HyperOS 4. (LSPosed)
- **[HyperEars](https://github.com/silverpoetry/hyperears)** — Системная интеграция Bluetooth-наушников: карточки, заряд кейса и наушников, шумоподавление. HyperOS 3/4. (LSPosed)
- **[HyperOrig](https://github.com/kirichen-wind/hyperorig)** — Интеграция наушников YuanDao OriG в HyperOS 3/4. (LSPosed)
- **[FIILPods](https://github.com/fnkg9527/fiilpods)** — Системное управление наушниками FIIL. HyperOS 2/3/4. (LSPosed)
- **[AAC-ELD for AirPods](https://github.com/wasdwasd0105/xiaomi-airpods-aac-eld)** — Включает кодек AAC-ELD для AirPods на Xiaomi; проверено на HyperOS 3 и 4. (LSPosed)
- **[HyperPods](https://github.com/p5ycho00/hyperpods)** — Озвучивает системные уведомления в AirPods. (LSPosed)
- **[RosePods](https://github.com/shiwushuifeng/rosepods)** — Системное управление наушниками Rose Technics CERAMICS-U: шумоподавление, уведомления, плавающая панель. (LSPosed)
- **[BudsID](https://github.com/jumaoli/budsid-lsp)** — Подменяет идентификатор наушников Xiaomi, чтобы использовать анимации, супер-остров и изображения другой модели. (LSPosed)
- **[HyperAudio Bridge](https://github.com/li-junlei/hyperaudio-bridge)** — Транслирует системный звук HyperOS на Windows по локальной сети. (LSPosed)

## Сеть, уведомления Google и root

- **[Silent WireGuard](https://github.com/kettycard/silent-wg-app)** — WireGuard на уровне ядра без VpnService и значка VPN, с перехватом DNS. (KernelSU + LSPosed)
- **[HyperOS FCM Unified Guard](https://github.com/e3n-glotm/hyperos-fcm-unified-guard)** — Повышает надёжность FCM и снимает фоновые ограничения для GMS. (Magisk)
- **[HyperFCMFix](https://github.com/kettycard/hyperfcmfix)** — Исправляет задержки и пропадание push-уведомлений FCM; автонастройка и перехват PowerKeeper. (LSPosed)
- **[Galaxy Watch Notification Guard](https://github.com/zhengwugeng/galaxy_watch_notification_guard_hyperos4)** — Защищает уведомления Galaxy Watch 7 от задержек на HyperOS 4. (LSPosed)
- **[MT6639 Wi-Fi 7](https://github.com/hi-jiajun/mt6639-wifi7-dijun)** — Экспериментальный переключатель 6 ГГц и панель состояния для чипа MT6639. HyperOS 3/4. (LSPosed)
- **[HyperOS Google Passkey Router](https://github.com/frame-lix/hypergpm_router_sukisu)** — Направляет passkeys в Google вместо Xiaomi на HyperOS 3/4. (KernelSU)
- **[HyperPasskeySyncFix](https://github.com/joyelliot/hyperpasskeysyncfix)** — Исправляет облачную синхронизацию passkeys на старых устройствах с портированным HyperOS 4. (LSPosed)
- **[HyperPrivacy](https://github.com/12dora/hyper-privacy)** — Блокировка рекламы и отчётов приватности HyperOS: 110 правил для 123 системных приложений и 210 сторонних SDK. (LSPosed)
- **[Gemini For HyperOS4](https://github.com/fulu2778/gemini-for-hyperos4)** — Заменяет системные точки входа на Google: Gemini по кнопке питания, Circle to Search. (LSPosed)
- **[AICallAgent](https://github.com/cherry1jay/aicallagent)** — Подключает любую OpenAI-совместимую модель к AI-звонкам Xiaomi. (LSPosed)
- **[Hyper AICR Bypass](https://github.com/wayneshao/com.wayne.hyperaicrbypass)** — Обход ограничений AICR на HyperOS 4 / Android 17. (LSPosed)

## Производительность, батарея и температура

- **[MiThermalScheduler](https://github.com/michongs/mithermalscheduler)** — Планировщик температуры для Xiaomi/Redmi: несколько схем, автопереключение по приложениям, защита от перегрева, WebUI. (KernelSU)
- **[ecl_autoscene](https://github.com/bjbjshao/ecl_autoscene)** — Автоматическое переключение температурных профилей: максимум для выбранных приложений, возврат к штатным после выхода. (KernelSU)
- **[chg_thermal_42c](https://github.com/763061952/chg_thermal_42c)** — Снимает температурное снижение мощности при зарядке и удерживает стабильную мощность. (KernelSU/Magisk)
- **[A1 Memory (HyperOS 4)](https://github.com/lykwzzwzss/a1memory-hyperos4)** — Лёгкая защита игровых процессов от выгрузки. (Magisk/KernelSU)
- **[Game Turbo FPS Graph](https://github.com/monkey-dohn/game-turbo-fps-graph)** — Возвращает старую панель Game Turbo с графиком FPS. (Magisk/KernelSU)
- **[Xiaomi FanUltra](https://github.com/yunnijian/xiaomi_fanultra)** — Добавляет ультра-режим вентилятора в центр управления. HyperOS 3/4. (LSPosed)
- **[HyperOS Torch 255](https://github.com/e3n-glotm/hyperos-torch-255)** — Усиление яркости фонарика с температурной защитой. (Magisk)
- **[HyperOS UI SOH 100 Lock](https://github.com/e3n-glotm/hyperos-ui-soh-100-lock)** — Фиксирует отображение здоровья батареи на 100% (экспериментальный модуль). (Magisk + LSPosed)
- **[XMillet](https://github.com/univers629/xmillet)** — Управление механизмом «надгробий» Millet в HyperOS 1.0–4.0. (LSPosed)
- **[CoreSurface](https://github.com/mystivara-creator/coresurface)** — Разблокировка флагманских функций Xiaomi: размытие, материалы, плавные углы. HyperOS 3/4. (Magisk/KernelSU)
- **[A2H Hook](https://github.com/bbbomb0/a2hhook)** — Белый список музыкальной тактильной отдачи (Audio to Haptic). HyperOS 2/3/4. (KernelSU + Zygisk)
- **[HyperOS Debloat](https://github.com/wenrouhao/hyperos-debloat)** — Удаление предустановленных приложений: четыре режима, WebUI. HyperOS 3/4. (Magisk/KernelSU)

## Складные устройства, планшеты и задний экран

- **[HyperPlus](https://github.com/213dee/hyperplus)** — Функции для Xiaomi 18 Fold: поворот по лицу, до восьми панелей, температурная защита. (LSPosed)
- **[MixFlip2Cover](https://github.com/jabe1122/mixflip2cover)** — Расширение внешнего экрана Xiaomi MIX Flip 2. (LSPosed)
- **[MiBluetoothUnlocker](https://github.com/zixing131/mibluetoothunlocker)** — Разблокировка телефона браслетом Xiaomi; совместимость с экраном блокировки HyperOS 4. (LSPosed)
- **[NfcNoWake](https://github.com/tongzhao9417/nfcnowake)** — Не даёт экрану загораться при оплате картой Xiaomi; уведомление в супер-острове остаётся. (LSPosed)

## eSIM, AirDrop и локализация

- **[HyperOS 4 ESTKme eSIM LPA](https://github.com/jabe1122/hyperos4-estkme-esim-lpa)** — Поддержка съёмных физических eSIM (ESTKme) и системного LPA. (LSPosed)
- **[HypereSIM](https://github.com/xrh0905/hyperesim)** — Системное управление съёмной eUICC-картой на HyperOS 4. (LSPosed)
- **[MiAirDrop](https://github.com/wxxsfxyzm/miairdrop)** — Включает передачу файлов с устройствами Apple (AirDrop) в Xiaomi Share на Xiaomi 17 Pro Max. (KernelSU + LSPosed)
- **[Annibale AirDrop](https://github.com/ryanchanunknown/annibale-airdrop)** — AirDrop через Xiaomi Share на REDMI K90. (KernelSU + LSPosed)
- **[HyperOS AirDrop (songyuan)](https://github.com/scluzlep/k100pm-airdrop)** — AirDrop через Xiaomi Share на REDMI K100 Pro Max. (KernelSU + LSPosed)
- **[HyperOS RU](https://github.com/kazhemons/hyperos-ru)** — Русская локализация китайской HyperOS 4: добавляет русский язык в системное меню и переводит приложения на лету. (LSPosed)
- **[MiLink TR RegionFix](https://github.com/mahmutuslu/milink-tr-regionfix)** — Турецкий интерфейс и региональная совместимость MiLink и Xiaomi Share. (LSPosed)

## Перо, часы и прочее

- **[FocusPen Pro X](https://github.com/hmqyhm/focuspenprox)** — Жесты, мышь-перо и лазерная кисть для стилуса Xiaomi Focus Pen Pro. HyperOS 3/4. (LSPosed)
- **[FocusPen Pointer](https://github.com/ski-night/focuspenpointer)** — Превращает стилус Focus Pen Pro в воздушный указатель. HyperOS 3–4. (LSPosed)
- **[WatchTap](https://github.com/t-rabbit/watchtap)** — Перехват BLE-трафика часов OPPO и связка режима сна с «Не беспокоить». (LSPosed)
- **[BYDAutoStart](https://github.com/on-dream/bydautostart)** — Автоматическое включение питания автомобиля BYD при разблокировке телефона. (LSPosed)
- **[Agent Mobile Use](https://github.com/huantuoshen-prog/agent-mobile-use-hyperos)** — Фоновый виртуальный второй экран для ИИ-агентов со статусом в супер-острове. (KernelSU + LSPosed)
- **[XiaomiAutomation](https://github.com/petittux1/xiaomiautomation)** — Root-автоматизация для Xiaomi 17 Pro: расписание по профилям, запись и повтор действий в приложениях. (KernelSU/Magisk)
- **[启幕 (Qimu)](https://github.com/lamireuxp/qimu)** — Менеджер загрузочной анимации: замена, импорт, сортировка, разрешение. (KernelSU/Magisk/APatch)
- **[序章 (Xuzhang)](https://github.com/lamireuxp/xuzhang)** — Менеджер первого экрана загрузки (логотип загрузчика) с резервной копией раздела. (KernelSU/Magisk/APatch)
- **[CoreType](https://github.com/mystivara-creator/coretype)** — Шрифт San Francisco Pro и эмодзи iOS для HyperOS 1–4 и Android 12–17. (Magisk/KernelSU)
