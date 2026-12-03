# LSPosed / Vector

Xposed-модули устанавливаются как обычные приложения (APK) и включаются в менеджере фреймворка. Нужны root, работающий Zygisk (встроенный в Magisk либо отдельный модуль для KernelSU/APatch) и сам фреймворк:

- **Vector** — актуальное продолжение LSPosed (JingMatrix), Android 8.1–17.
- **LSPosed** — оригинальный проект; последний публичный релиз на GitHub — 1.9.2 (2023).

После установки модуля задайте область действия (scope) и перезапустите целевое приложение.

## Система и интерфейс

- **[HyperCeiler](https://github.com/ReChronoRain/HyperCeiler)** — Кастомизация системного интерфейса, лаунчера и системных приложений HyperOS (Android 15–16).
- **[CustoMIUIzer A14](https://github.com/thetvplus/customiuizer-a14)** — Кастомизация системного интерфейса, лаунчера и жестов на HyperOS 1 (Android 14).
- **[Pengeek](https://github.com/monwf/customiuizer)** — Кастомизация статус-бара, уведомлений, лаунчера и жестов на HyperOS 4 и Android 17+.
- **[HyperStar](https://github.com/YunZiA/HyperStar)** — Кастомизация Центра управления Xiaomi HyperOS.
- **[One UI X](https://github.com/SoClear/OneUIX)** — Снимает ограничения и кастомизирует статус-бар, быстрые настройки и нативные приложения Samsung One UI.
- **[Oxygen-Customizer](https://github.com/DHD2280/Oxygen-Customizer)** — Кастомизация интерфейса OxygenOS, ColorOS и realme UI (версии 13–16).
- **[OShin](https://github.com/suqi8/OShin)** — Кастомизация статус-бара, Центра управления, лаунчера и экрана блокировки на ColorOS 16.
- **[NothingTweaks](https://github.com/RevealedSoulEven/NothingTweaks)** — Кастомизация статус-бара Nothing OS и жесты (например, двойное касание для сна).
- **[GravityBox [O]](https://repo.xposed.info/module/com.ceco.oreo.gravitybox)** — Классический набор твиков для AOSP: статус-бар, экран блокировки, навигация, питание, дисплей (только для Android 8.1 Oreo).
- **[Pixel Launcher Enhanced](https://github.com/Mahmud0808/PixelLauncherEnhanced)** — Кастомизация сетки, дока, папок и других настроек Pixel Launcher и Launcher3.
- **[Global Icon Pack](https://github.com/RichardLuo0/global-icon-pack-android)** — Применяет иконпаки в поддерживаемых приложениях.
- **[Glass Layer](https://github.com/Mahmud0808/GlassLayer)** — Эффект «жидкого стекла» (преломление, размытие, блики) для быстрых настроек, уведомлений, экрана блокировки и диалогов.
- **[Dynamic Island](https://github.com/sampple-korea/dynamicisland)** — Заменяет капсулу Now Bar в One UI на островок с карточками звонков, таймеров, медиа и уведомлений (Android 15+).
- **[HyperIsland](https://github.com/1812z/HyperIsland)** — Уведомления в стиле Dynamic Island для HyperOS 3.
- **[Lyricon](https://github.com/tomakino/lyricon)** — Синхронизированный текст песен в статус-баре с настраиваемыми провайдерами.
- **[DPIS](https://github.com/Kwensiu/DPIS)** — Настройка масштаба интерфейса, наименьшей ширины и размера шрифта для каждого приложения.
- **[Three-Finger-Screenshot](https://github.com/hxreborn/three-finger-swipe)** — Настраиваемый жест свайпа тремя пальцами для скриншотов и системных действий (Android 9–16).
- **[XGesture](https://github.com/qpst4/XGesture)** — Набор жестов и навигации одной рукой: боковые панели, курсор, плавающий шар, обработка уведомлений, заморозка приложений.
- **[Hide App from Recent](https://github.com/Young-Lord/hideRecent)** — Скрывает выбранные приложения из списка недавних задач.

## Приватность и скрытие

- **[HMA-OSS](https://github.com/frknkrc44/HMA-OSS)** — Свободная реализация Hide My Applist: скрывает список приложений, настройки и установщики пакетов.
- **[IAmNotADeveloper](https://github.com/xfqwdsj/IAmNotADeveloper)** — Скрывает статус настроек разработчика от приложений.
- **[Do Not Try Accessibility Reborn](https://github.com/zjz-Beiming/DoNotTryAccessibility-Reborn)** — Скрывает включённые службы доступности от приложений из чёрного списка.
- **[Hide Mock Location](https://github.com/auag0/HideMockLocation)** — Скрывает настройки фиктивного местоположения от приложений (архивный).
- **[XposedFakeLocation](https://github.com/noobexon1/XposedFakeLocation)** — Подмена местоположения глобально или для отдельных приложений без режима mock location.
- **[MACsposed](https://github.com/DavidBerdik/MACsposed)** — Подмена MAC-адреса на Android 12–15.
- **[SSAID (Android ID Modifier)](https://github.com/HSSkyBoy/AndroidIDChange)** — Просмотр, изменение и резервное копирование Android SSAID.
- **[SpoofMyDevice](https://github.com/BuSung-dev/SpoofMyDevice)** — Создаёт, сохраняет и применяет профили подмены устройства для выбранных приложений.
- **[NoVPNDetect](https://github.com/RuslanUC/NoVPNDetect)** — Мешает некоторым приложениям определять подключение к VPN.
- **[TargetedHide](https://github.com/VisionR1/TargetedHide)** — Скрывает выбранные файлы, папки и пакеты от конкретных приложений.
- **[FuseHide](https://github.com/XiaoTong6666/FuseHide)** — Скрывает выбранные пути хранилища от MediaProvider на Android 12+.
- **[Tarnhelm](https://github.com/lz233/Tarnhelm)** — Очищает ссылки от трекинговых параметров.

## Безопасность

- **[Enable Screenshot](https://github.com/LSPosed/DisableFlagSecure)** — Разрешает скриншоты в защищённых приложениях и отключает обнаружение скриншотов (Android 14+) и записи экрана (Android 15+).
- **[SSL Killer](https://github.com/Xposed-Modules-Repo/com.simo.ssl.killer)** — Обходит SSL-pinning в поддерживаемых приложениях.
- **[Core Patch N](https://github.com/LSPosed/CorePatch)** — Отключает проверку подписи APK в Android.
- **[Pairipfix](https://github.com/ahmedmani/pairipfix)** — Обходит экран «Get this app from Play» при установке приложений из APK.
- **[Let Me Downgrade](https://github.com/DavidBerdik/Let-Me-Downgrade)** — Добавляет поддержку понижения версии приложений на Android 12–15 QPR1.
- **[Disable Target API Block](https://github.com/buttercookie42/DisableTargetAPIBlock)** — Позволяет устанавливать приложения для старых уровней API на Android 14+.
- **[Biometric App Lock](https://github.com/hxreborn/biometric-app-lock)** — Блокирует выбранные приложения отпечатком или распознаванием лица.
- **[Play Integrity Alert](https://github.com/Xiddoc/PlayIntegrityAlert)** — Уведомляет, когда приложение обращается к Play Integrity API.

## Производительность и батарея

- **[NoWakeLock](https://github.com/NoWakeLock/NoWakeLock)** — Управление wakelock-ами Android (Android 7+).
- **[TSBattery](https://github.com/fankes/TSBattery)** — Снижает расход батареи в QQ, TIM и WeChat.
- **[LSPDoze](https://github.com/Xposed-Modules-Repo/com.op.lspdoze)** — Включает глубокий Doze после выключения экрана; поддержка глубокого сна OPPO, OnePlus и Realme.

## Модификации приложений

- **[WAEnhancer X](https://github.com/WaEnhancerX/WaEnhancerX)** — Приватность, антиудаление, медиа и настройки интерфейса для WhatsApp и WhatsApp Business.
- **[ChromeXt](https://github.com/JingMatrix/ChromeXt)** — Поддержка пользовательских скриптов и DevTools для браузеров на базе Chromium и WebView.
- **[Pixel Mask](https://github.com/kinginu/PixelMask)** — Подменяет профиль устройства на Pixel в Google Фото для доступа к функциям Pixel.
- **[Enhance Google Phone](https://github.com/Rove24/EnhanceGooglePhone)** — Разблокирует запись звонков и другие функции в Google Телефон.
- **[YouTube Hide Ads](https://github.com/MrxSiN/YouTubeHideAds)** — Убирает рекламу в видео, ленте, поиске и Shorts в официальном YouTube и пропускает сегменты SponsorBlock.
- **[Yandex Maps Patcher](https://github.com/Xposed-Modules-Repo/ru.bluecat.yandexmapspatcher)** — Скрывает рекламу и навязчивые сервисы в Яндекс Картах.
- **[Killergram](https://github.com/shatyuka/Killergram)** — Удаляет спонсируемые сообщения из Telegram.
- **[XposedSmsCode](https://github.com/Rove24/XposedSmsCode)** — Распознаёт коды подтверждения из SMS, копирует их и подставляет в поля ввода.
- **[Advanced Power Menu](https://github.com/Xposed-Modules-Repo/com.sui.advancedpowermenu)** — Добавляет в меню питания перезагрузку, recovery, bootloader, перезапуск SystemUI и блокировку.
- **[CleanShare](https://github.com/hxreborn/cleanshare)** — Убирает предлагаемые контакты и беседы из меню «Поделиться».
- **[StorageRedirect](https://github.com/AcE77505/storage-redirect-module)** — Перенаправляет внешние каталоги приложения в его приватную папку, обходя FUSE-перенаправление Android 11+.
- **[GMS Flags Reborn](https://github.com/polodarb/GMS-Flags-Reborn)** — Просмотр и переопределение флагов Google Phenotype в поддерживаемых приложениях Google.
- **[KnoxPatch](https://github.com/salvogiangri/KnoxPatch)** — Восстанавливает работу приложений и функций Samsung на rooted-устройствах Galaxy после срабатывания Knox.
