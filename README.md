# Titan Launcher — RU Edition

Official **release repository** for the RU edition of **Titan Launcher** (Titan Cockpit Launcher) for Dongfeng Aeolus Shine / Qinggan head units.

> This repository is release-only. Source code is not published here.

## Download

Get the latest APK from **[Releases](https://github.com/Saed-magdy/Titan-Launcher-RU/releases/latest)**.

Current version: **v3.2.28** (`Titan_Launcher_RU_v3.2.28.apk`)

## Titan Launcher RU — Журнал изменений

## Версия 3.2.28 — 21 декабря 2026

> [!CAUTION]
> **Внимание при установке — необходимо обновить оба файла**
>
> Этот выпуск состоит из **двух файлов, которые нужно установить оба**:
> 1. **Titan_Launcher_RU_v3.2.28.apk** — лаунчер (10.7 MB).
> 2. **Titan_Launcher_Service_Dashcam.apk** — служба видеорегистратора 360° и камеры слепых зон (260 KB).
>
> Установите оба файла, затем один раз откройте лаунчер заново. В этом выпуске служба обновлена для поддержки **камеры слепых зон** вместе с записью 360°. Для работы службы в версии RU требуется активная подписка Titan PRO.
>
> **Installation notice — two files required**
>
> This release consists of **two files that must both be installed**:
> 1. **Titan_Launcher_RU_v3.2.28.apk** — the launcher (10.7 MB).
> 2. **Titan_Launcher_Service_Dashcam.apk** — the 360° dashcam and blind spot camera service (260 KB).
>
> Install both files, then reopen the launcher once. This release updates the companion service to power the **Blind Spot Camera** alongside 360° dashcam recording. The RU edition requires an active Titan PRO subscription to use the service.

---

## Русский

### 1. Камера слепых зон (Blind Spot Camera)
#### Автоматическое и ручное управление
- Автоматический показ живой полосы камеры в верхней части экрана при включении поворотника (правый поворотник открывает правую камеру, левый — левую). На аварийную сигнализацию не реагирует и мгновенно закрывается после выключения поворотника.
- Быстрое ручное включение и отключение с кнопок на руле.
- Умный приоритет: автоматически уступает штатной камере 360° и выключенному экрану, а также закрывается кнопкой «Назад».

#### Настройки отображения
- Два режима отображения: **Вид зеркала (Mirror View)** с широким боковым обзором и значком слепой зоны или **3D-вид (3D View)**.
- Регулировка **затемнения фона** под полосой камеры (Слабое / Среднее / Сильное) и опция **зеркального отражения** изображения по горизонтали.
- Добавлена кнопка **обновления службы видеорегистратора** прямо из настроек лаунчера с отображением статуса службы и разрешения поверх других окон.

### 2. Встроенный Sound Master и безопасное усиление громкости до 120%
#### Titan Sound Master
- В новом разделе настроек **Звук и усиление (Sound & Boost)** встроен модуль улучшения качества и чистоты звука, использующий аудиопроцессор автомобиля со встроенной защитой динамиков.
- Доступны **4 готовых звуковых профиля**: **Titan Max**, **Extreme**, **Club** и **Vocal**.

#### Безопасное усиление громкости до 120%
- Отдельный переключатель постепенного усиления громкости выше 100% на **4 плавных шага по 5%** (105% / 110% / 115% / 120%) со встроенным безопасным ограничением для защиты динамиков.
- При нажатии «Громче» на 100% появляется быстрое подтверждение безопасности перед усилением; поддерживаются кнопки громкости на руле и на экране.
- Сохраняется чёткость **голосовых подсказок навигации (GPS)**, полная базовая громкость на 100%, а все параметры звука входят в резервную копию настроек.

### 3. Полная палитра цветов (Custom Color Picker)
#### Свободный выбор любого оттенка
- Добавлена радужная кнопка **+** в конце строк выбора цвета для **акцентного цвета интерфейса**, **фона 3D-автомобиля** и **фона страниц виджетов**.
- Интерактивный выбор цвета с **мгновенным предпросмотром**, отображением кода цвета и автоматической историей **последних 6 пользовательских цветов**.
- Автоматическая подстройка контрастности текста и кнопок, а также плавные тёмные и светлые градиенты для удобной читаемости при любом выбранном цвете.

### 4. Монитор памяти (RAM и ZRAM) и умная автоочистка
#### Контроль памяти в реальном времени
- В разделе **Система и RAM** добавлена карточка живого мониторинга **RAM и ZRAM** с цветной шкалой загрузки (обычный, жёлтый от 80%, красный от 90%) и кнопкой очистки в одно касание.

#### Умная автоматическая очистка RAM
- Добавлена опция **умной автоочистки памяти** (по умолчанию выключена для безопасности): срабатывает при достижении выбранного порога (**75%**, **80%** или **85%**) с паузой между запусками и отчётом о последней очистке.
- Автоматически защищает важные приложения (лаунчер, клавиатуру, навигацию, активные плееры и пользовательские исключения).

### 5. Интерфейс, векторные иконки и стабильность
- Обновлены значки в меню добавления виджетов, панели страниц и встроенных виджетах Titan — теперь используются чёткие единые **векторные иконки**.
- Обновлена структура разделов настроек, а все новые параметры полностью поддерживаются резервным копированием и восстановлением.

### Важные примечания по обновлению
- **Обновите оба APK:** этот выпуск включает обновлённую службу (Titan_Launcher_Service_Dashcam.apk), необходимую и для **видеорегистратора 360°**, и для **камеры слепых зон** — пожалуйста, установите/обновите **оба файла**.
- **Во избежание конфликтов звука:** если ранее вы устанавливали отдельное приложение для усиления звука (например, TitanAudioMaster или Bass Boost), рекомендуется удалить его и использовать встроенный модуль **Звук и усиление**.

---

## English

### 1. Blind Spot Camera
#### Automatic & Manual Operation
- Automatically displays a live camera strip at the top of the screen when activating a turn signal (right signal shows the right camera; left signal shows the left camera). Hazard lights do not trigger it, and the strip closes immediately once the signal turns off.
- Quick manual toggle via steering-wheel buttons.
- Smart priority handling that yields automatically to the car's OEM 360° camera or screen-off state, and dismisses instantly with the Back button.

#### View & Display Customization
- Choose between **Mirror View** (wide side-camera mirror with Blind Spot badge) or **3D View** (classic rear + side 3D view).
- Adjustable **background dimming** behind the camera strip (Light / Medium / Strong) and an optional **Mirror Stream** horizontal flip.
- Added an in-app **Dashcam Service Update** button right inside Settings, along with live service status and overlay permission check.

### 2. Built-in Sound Master & Safe Volume Boost (up to 120%)
#### Titan Sound Master
- Integrated an all-in-one audio enhancement suite under the new **Sound & Boost** settings tab, utilizing the car's audio processing with built-in speaker protection.
- Includes **4 ready-to-use sound profiles**: **Titan Max**, **Extreme**, **Club**, and **Vocal**.

#### Safe Volume Boost (up to 120%)
- Independent toggle to boost volume gradually beyond 100% in **4 smooth 5% steps** (105% / 110% / 115% / 120%) with a built-in safety cap to protect the car speakers.
- Pressing Volume Up at 100% displays a quick safety confirmation before boosting, with full support for steering-wheel volume buttons and on-screen controls.
- Protects GPS navigation voice guidance clarity, preserves full baseline loudness at 100%, and saves all audio preferences in Settings Backup & Restore.

### 3. Full Custom Color Picker
#### Unlimited Color Customization
- Added a rainbow **+** custom color picker at the end of the color rows for **UI Accent Color**, **3D Car Background**, and **Widget Pages Background**.
- Interactive color picker with **live preview**, color code display, and automatic history of your **last 6 custom colors**.
- Automatic text/button contrast adjustment and smooth dark/light gradients for clear readability with any chosen color.

### 4. Live RAM & ZRAM Monitor + Smart Auto-Cleanup
#### Real-Time Memory Monitoring
- Added a **Live RAM & ZRAM Monitor** inside **System & RAM** with a color-coded usage bar (normal, yellow at 80%, red at 90%) and a 1-tap manual cleanup button.

#### Smart Auto-RAM Cleanup
- Added an optional **Smart Auto-Cleanup** toggle (off by default for safety) that cleans memory automatically at your chosen threshold (**75%**, **80%**, or **85%**) with a cooldown interval and last-cleanup status report.
- Automatically protects essential apps (launcher, keyboard, navigation, active music players, and your custom excluded apps).

### 5. UI, Vector Icons & Stability
- Upgraded icons across widget pickers, the page manager bar, and built-in Titan widgets to crisp, unified **vector icons**.
- Updated Settings navigation to organize the new sections cleanly, with full backup and restore support for all new preferences.

### Important Update & Installation Notes
- **Update Both APKs:** This release includes an updated companion service (Titan_Launcher_Service_Dashcam.apk) required for both **360° Dashcam** and **Blind Spot Camera** — please install/update **both** the Launcher APK and the Dashcam Service APK.
- **Avoid Audio Conflicts:** If you previously installed a standalone audio booster app (such as TitanAudioMaster or Bass Boost), please uninstall it and use the built-in **Sound & Boost** engine instead.

---

## Версия 3.2.23 — первый выпуск

Первый официальный выпуск Titan Launcher для русскоязычной версии головного устройства. В этом документе перечислены все основные возможности лаунчера, доступные в данной версии.

---

## Русский

### 1. Интерфейс и внешний вид

- Полностью русский интерфейс, а также английский язык; портретная компоновка 960×1080.
- Светлая, тёмная и автоматическая темы; автоматический режим переключается по включению фар.
- Встроенные темы Win 11 Fluent и Apex Carbon.
- Студия тем Theme Studio: создание, редактирование, сохранение, импорт, экспорт, сброс и удаление пользовательских тем.
- Шрифты Jakarta, Space Grotesk и Cairo.
- Настройка акцентного цвета, фона 3D-автомобиля и фона страниц виджетов.
- Центральный дисплей: часы или цифровой спидометр.
- Панель показателей: уровень топлива в процентах и литрах, температура за бортом, наглядные индикаторы.

### 2. Главный экран и рабочие страницы

- Интерактивный 3D-автомобиль.
- Дополнительные страницы для виджетов, ярлыков и папок (PRO); панель страниц, выбор стартовой страницы и блокировка компоновки (PRO).
- Шесть встроенных виджетов: топливо и запас хода, поездка, состояние автомобиля и TPMS, быстрые команды и RAM, часы и погода, мини-плеер (PRO).
- Ярлыки приложений, папки, перетаскивание, изменение размера и контекстное меню.
- Настройка компонентов главного экрана: панель освещения, медиакарта, элементы управления автомобилем и панель быстрых приложений (PRO).
- Редактирование компонентов непосредственно на экране автомобиля (PRO).

### 3. Автомобиль и поездка

- Данные автомобиля: скорость, передача, топливо, запас хода, расход, температуры, давление в шинах.
- Управление дверями, окнами, люком, багажником и освещением.
- Безопасность: багажник открывается только на стоянке; открытие всех окон при движении требует удержания.
- Климат-контроль.
- Компьютер поездки A и B: расстояние, время, расход, стоимость топлива; отдельный сброс.
- Предупреждение о низком уровне топлива с голосовым сообщением или звуковым сигналом и кнопкой поиска АЗС.
- Предупреждение о давлении в шинах с указанием проблемного колеса и голосовым оповещением.

### 4. Безопасность и помощь водителю

- Предупреждение о превышении скорости: фиксированный порог или дорожное ограничение (при наличии данных), голосовое оповещение и приглушение музыки.
- Smart 360 (PRO): автоматическое открытие камеры ниже заданной скорости и закрытие выше неё; пороги 1–40 км/ч; защита от повторного срабатывания; управление кнопкой на руле; сохранение звука при движении задним ходом.
- Smart Lock (PRO): блокировка дверей при движении выше 10 км/ч, при уходе водителя и разблокировка при выключении двигателя; состояние синхронизируется с автомобилем.
- Оповещения поверх других приложений.
- Защита от случайных нажатий и безопасные зоны касания.

### 5. Медиа и звук

- Shine Wave: USB и локальные файлы, Bluetooth, штатное радио FM/AM, интернет-радио и внешние медиаприложения.
- Очередь воспроизведения, перемешивание треков, повтор, эквалайзер, обложки, избранные радиостанции.
- Bluetooth: определение возможностей телефона, перемотка, длительное нажатие для быстрой перемотки, корректное переключение треков.
- Интернет-радио: автоматическое переподключение.
- Управление с руля, включая длительное нажатие.
- Переключение источников кнопкой MODE с экранным меню.
- Громкость навигации и Google Maps автоматически поддерживается выше уровня музыки.

### 6. Камера 360° и видеорегистратор

- Просмотр камеры 360° с приоритетом изображения.
- Shine Dashcam (PRO): запись на USB, циклическая запись, режимы «передняя», «задняя + передняя», «четыре камеры», «360° + передняя», выбор объектива и длины клипа.
- Автоматическая запись при загрузке и включении экрана при подключённом USB.
- Блокировка важных клипов, просмотр записей, локальная Wi-Fi галерея и удалённый просмотр через Tailscale.

### 7. Погода, время и навигация

- Погода на главном экране по выбранному городу, прогноз и сохранение последних данных.
- Защита местного времени при отсутствии интернета и выбор часового пояса.
- Часы и дата.
- Громкость навигации и голосовых подсказок.

### 8. Система, обновления и обслуживание

- Проверка обновлений и загрузка новой версии.
- Резервное копирование и восстановление настроек, страниц, папок, избранного радио и исключений RAM.
- Очистка RAM и список защищённых приложений.
- Автозапуск при загрузке.
- Защита от сбоев и возврат к штатному лаунчеру при повторных ошибках.
- Усиленная защита файлов приложения.
- Повышение стабильности и производительности.

### 9. Titan PRO

- Бесплатный режим и подписка Titan PRO.
- PRO открывает: компоненты главного экрана, видеорегистратор 360°, страницы и оформление виджетов, Smart 360 и Smart Lock.
- Тарифы: 7-дневный пробный период, месячная, годовая и пожизненная лицензия.
- Активация офлайн: Car ID и код формата TP1. Онлайн-активация недоступна.
- Статус PRO сохраняется после перезапуска.

### 10. Языки и установка

- Русский и английский интерфейс.
- Android 8.1 или новее, архитектура armv7, экран 960×1080.
- Установка через ADB или USB-накопитель.
- Независимый проект; не связан с Dongfeng или производителем автомобиля. Используйте на свой риск и не отвлекайтесь от дороги.

---

## English

### 1. Interface and Appearance

- Full Russian interface, plus English; portrait 960×1080 layout.
- Light, dark, and automatic themes; automatic mode follows the headlights.
- Built-in themes: Win 11 Fluent and Apex Carbon.
- Theme Studio: create, edit, save, import, export, reset, and delete custom themes.
- Fonts: Jakarta, Space Grotesk, and Cairo.
- Accent color, 3D car background, and widget page background customization.
- Center display: clock or digital speedometer.
- Dashboard: fuel percentage and liters, outside temperature, and clear status indicators.

### 2. Main Screen and Workspaces

- Interactive 3D vehicle.
- Extra pages for widgets, shortcuts, and folders (PRO); page bar, default startup page, and layout lock (PRO).
- Six built-in widgets: fuel and range, trip summary, vehicle health and TPMS, quick controls and RAM, clock and weather, mini player (PRO).
- App shortcuts, folders, drag and drop, resizing, and context menus.
- Main screen component controls: lights bar, music card, vehicle controls, and quick apps dock (PRO).
- Edit components directly on the car screen (PRO).

### 3. Vehicle and Trips

- Vehicle data: speed, gear, fuel, range, consumption, temperatures, and tyre pressure.
- Control doors, windows, sunroof, trunk, and lights.
- Safety: the trunk opens only at a standstill; opening all windows while driving requires a press-and-hold.
- Climate control.
- Trip computer A and B: distance, time, consumption, fuel cost, and independent reset.
- Low-fuel warning with voice or chime and a petrol station shortcut.
- Tyre pressure warning with the affected wheel highlighted and a voice alert.

### 4. Safety and Driver Assistance

- Speed alert: fixed limit or road limit where data is available, with voice alert and music ducking.
- Smart 360 (PRO): opens the camera below a chosen speed and closes it above a second speed; 1–40 km/h range; repeat protection; steering-wheel button control; media continues in reverse.
- Smart Lock (PRO): locks doors above 10 km/h, when the driver walks away, and unlocks when the engine is switched off; state is synchronized with the vehicle.
- Alerts over other apps.
- Protection against accidental touches and safe touch targets.

### 5. Media and Audio

- Shine Wave: USB and local files, Bluetooth, factory FM/AM radio, internet radio, and external media apps.
- Playback queue, shuffle, repeat, equalizer, album art, and favorite radio stations.
- Bluetooth: phone capability detection, seeking, long-press fast-forward and rewind, and correct track skipping.
- Internet radio: automatic reconnection.
- Steering-wheel controls, including long press.
- Audio source switching from the MODE button with an on-screen menu.
- Navigation and Google Maps volume automatically kept above music.

### 6. 360° Camera and Dashcam

- 360° camera viewing with display priority.
- Shine Dashcam (PRO): USB recording, loop recording, front-only, rear and front, four-camera grid, and 360° plus front views; lens and clip length selection.
- Automatic recording at boot and screen-on when USB storage is connected.
- Lock important clips, browse recordings, local Wi-Fi gallery, and remote viewing through Tailscale.

### 7. Weather, Time, and Navigation

- Weather on the main screen for the selected city, forecast, and last known data.
- Offline local time protection and time zone selection.
- Clock and date.
- Navigation and voice guidance volume.

### 8. System, Updates, and Maintenance

- Update checking and downloading a new version.
- Backup and restore of settings, pages, folders, radio favorites, and RAM exclusions.
- RAM cleanup and protected apps.
- Start on boot.
- Crash protection and fallback to the factory launcher after repeated failures.
- Stronger application file protection.
- Stability and performance improvements.

### 9. Titan PRO

- Free mode and Titan PRO subscription.
- PRO unlocks: main screen components, 360° dashcam, widget pages and styling, Smart 360, and Smart Lock.
- Plans: 7-day trial, monthly, yearly, and lifetime license.
- Offline activation: Car ID and a TP1 code. Online activation is not available.
- PRO status persists after a restart.

### 10. Languages and Installation

- Russian and English interface.
- Android 8.1 or newer, armv7 architecture, 960×1080 display.
- Install through ADB or a USB drive.
- Independent project; not affiliated with Dongfeng or any vehicle manufacturer. Use at your own risk and do not operate the screen while driving.

## Install

1. Download the APK from Releases.
2. Install on the head unit:
   ```
   adb install -r Titan_Launcher_RU_v3.2.28.apk
   ```
   or copy it to a USB stick and open it on the car screen.
3. For the 360° dashcam suite, also install `Titan_Launcher_Service_Dashcam.apk` from the same release; an active Titan PRO subscription is required.
4. Requires Android 8.1+ (API 27), armv7.

## Titan PRO activation

1. Open **Settings → Updates & Backup → Titan PRO Subscription**.
2. Copy your **Car ID** (`TITAN-XXXX-XXXX`).
3. Send it to the developer and receive an offline activation code (`TP1-...`).
4. Enter the code and tap **Activate**.

Online activation is not available; all activation is offline.

## Safety

This is an independent project, not affiliated with or endorsed by Dongfeng Motor, Qinggan, or any vehicle manufacturer. Use at your own risk. Do not operate the screen while driving.

## Links

- AR edition releases: https://github.com/Saed-magdy/Titan-Launcher/releases
- Contact: saedmagdysms@gmail.com

---

**Changelog file:** [CHANGELOG.md](CHANGELOG.md)
