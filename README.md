<div align="center">

<h1>👁️ FaceGuard</h1>

**AI-powered face detection app for privacy and anti-surveillance protection**

[![Android](https://img.shields.io/badge/Android-6.0+-brightgreen?logo=android)](https://android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0-purple?logo=kotlin)](https://kotlinlang.org)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)
[![Release](https://img.shields.io/github/v/release/MigrantVano/faceguard-app)](https://github.com/MigrantVano/faceguard-app/releases)

</div>

---
<!-- ═══════════════════════════════════════════ -->
<!--  🇬🇧  ENGLISH                              -->
<!-- ═══════════════════════════════════════════ -->
<details open>
<summary><strong>🇬🇧 English</strong></summary>

## 👁️ FaceGuard — AI Privacy & Anti-Surveillance Protection

**An on-device AI app that detects unauthorized faces watching your phone screen
or monitoring you in real life — no internet connection required.**

[📥 Download APK](#-installation) · [💸 Support the project](#-support-the-project)

---

### 🔍 What is FaceGuard?

**FaceGuard** uses your smartphone's cameras and on-device machine learning
(ML Kit + MobileFaceNet) to detect when an unauthorized person is looking at
your screen or following you in your environment.

The app learns to recognize the **owner's face** and instantly reacts when a
**stranger** appears — triggering a haptic alert and capturing a watermarked
photo of the intruder with timestamp, GPS coordinates, and compass azimuth.

Everything runs **100% locally** — no internet, no cloud, no data sent anywhere.

---

### ⚙️ Two Operating Modes

#### 🖥️ Mode 1 — Screen Spy Protection (Shoulder Surfing)
Uses the **front camera** to protect your screen from unauthorized viewing.

FaceGuard analyzes faces in real time, checking head orientation (yaw & roll)
to confirm the person is looking directly at your display. When an unauthorized
face is detected:
- triggers an instant **double-pulse haptic vibration**;
- **captures a photo** of the person (mirrored, front-camera corrected);
- **logs the event** with timestamp, GPS coordinates, and compass azimuth.

**Use case:** reading private messages in public, working with confidential
documents in crowded spaces, using mobile banking on public transport.

#### 🕵️ Mode 2 — Physical Surveillance Detection
Uses the **rear (back) camera** to detect when someone is physically watching you.

FaceGuard analyzes faces around you and flags when the **same unknown face
reappears** — either after a set time interval or at a new GPS location —
indicating deliberate surveillance:
- triggers a **haptic vibration alert**;
- **captures a photo** of the suspected person;
- **logs the event** with timestamp, GPS coordinates, and compass azimuth.

Configurable thresholds: time interval (seconds) and distance (meters).
Trusted faces (owner + whitelist) are excluded from alerts.

**Use case:** detecting a tail in public places, identifying repeated
visual contact from unknown individuals in your surroundings.

---

### ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Face Recognition** | ML Kit + MobileFaceNet — accurate on-device matching |
| 👤 **Owner Enrollment** | Register your face — remembered permanently |
| 👥 **Trusted Faces Whitelist** | Add people to exclude from alerts |
| 🚨 **Haptic Alerts** | Double-pulse (Mode 1) or single-pulse (Mode 2) vibration |
| 📸 **Intruder Photo Capture** | Automatically photographs detected faces |
| 🏷️ **Photo Watermark** | Each photo is stamped with time, GPS, azimuth, mode, and object ID |
| 📋 **Event Log** | Full detection history grouped by person |
| 📍 **Geolocation Tagging** | GPS coordinates recorded for every detection event |
| 🧭 **Compass Azimuth** | Direction recorded alongside each detection |
| ⚙️ **Configurable Settings** | Adjust time/distance thresholds and analysis frame rate |
| ⚡ **100% Offline** | No internet required — all data stays on your device |

---

### 📥 Installation

**Requirements:** Android 6.0 (API 24) or higher

**Permissions required:**
- 📷 **Camera** — for face detection (mandatory)
- 📳 **Vibration** — for haptic alerts
- 💾 **Storage / File System** — for saving intruder photos and event logs to your device
- 📍 **Location** *(optional)* — for GPS tagging of detection events

**Step 1 — Allow installation from unknown sources**

> **Settings → Security → Install unknown apps** → enable for your file manager

**Step 2 — Download the APK**

Go to **[Releases](https://github.com/MigrantVano/faceguard-app/releases)**
and download `FaceGuard-v1.0-release.apk`

Direct link:
```
https://github.com/MigrantVano/faceguard-app/releases/latest/download/FaceGuard-v1.0-release.apk
```

**Step 3 — Install**

Open the downloaded file via your file manager and tap **Install**.

**Step 4 — First launch**

1. Grant the required permissions (Camera is mandatory)
2. Go to **Calibration** and enroll your face as the owner
3. Optionally add trusted faces to the whitelist
4. Select a mode and tap **Start Protection**

---

### 🗺️ Roadmap

Planned features for upcoming releases:

- 🐛 **Bug fixes & performance optimization**
- ⚙️ **Extended app settings** — granular controls for detection sensitivity and notifications
- 🔄 **Full background mode** — persistent protection that runs independently of the app being open
- 📂 **Batch photo/video analysis** — upload and analyze media files recorded on any other device
- 🌐 **P2P Threat Cross-Checking** — Decentralized capability to cross-check potential intruders with other app users or project participants via secure P2P data exchange. The developer's server acts solely as a signaling mechanism and will never access or store user data. Full user control: you choose exactly which data and faces you are willing to share for verification.
- 🎨 **Community-Driven Rebranding** — Openness to renaming, logo redesign, or visual overhaul based on user feedback, suggestions, and community consensus.

---

### 🐛 Bug Reports & Feedback

The author currently lacks the capacity and resources for extensive QA testing across a wide range of Android devices and OS versions. If you encounter any bugs, crashes, or unintended behavior — or simply have feedback and ideas — bug reports and feedback are deeply appreciated! Please feel free to open an **Issue** on GitHub.

---

### 🛡️ Privacy & Security

- All biometric data stored **locally only** (Room / SQLite)
- Source code protected by **R8/ProGuard obfuscation**
- **No network requests** made by the app
- Internet permission **not required**

> **On open-sourcing:** The source code *might* be made public at some point in the future —
> provided that donations reach a level sufficient to support further development and,
> equally importantly, the continued existence and creative capacity of the developer. 🙏😄
> Until then, the code quietly hides behind ProGuard, just like a face behind a crowd.

---

### 🏗️ Tech Stack

- **Language:** Kotlin · **UI:** Jetpack Compose + Material 3
- **Camera:** CameraX · **Face Detection:** Google ML Kit
- **Face Embeddings:** TensorFlow Lite (MobileFaceNet)
- **Database:** Room (SQLite) · **Architecture:** MVVM + Repository

---

### 💸 Support the Project

| Coin | Address |
|---|---|
| **TON (Gram)** | `UQDFPvRaNYfq7_iAAdAXvjWKfuMWjSA-CgCURw4PTsmVQT0c` |
| **USDT (TRC-20)** | `TJLcJ7RwWQt6X7VQ42oh5jwVuiiX3B7Rye` |
| **Ethereum (ETH)** | `0xfDfB6f6598e0bEF90c1aF534D0eA3431eE763010` |
| **Monero (XMR)** | `427UNLUeHRvKBmceHqo9wzaMgpAww63zBSEW46YhagqWX92n47gSGXUU3KEgoUUxmPcoxis84i71UdDuBfBnnqxAJteMGEp` |
| **Bitcoin (BTC)** | `bc1q277wcjdye6zhjhezlxacrtf7q7n4708sucjd70` |
| **Solana (SOL)** | `3rZ5ng87j6nva5RcwzeN32VLhNDchVMr4gJSiNCaYJrt` |
| **Tron (TRX)** | `TY8AqkoyUUdPnyaVBbfijufdYLqsNATdfc` |
| **Litecoin (LTC)** | `ltc1qwq02l7dxnn9y48n7hlwu6gfknnk3k2z0pzx5wh` |

---

📄 **License:** MIT — free to use with attribution.

</details>

---
<!-- ═══════════════════════════════════════════ -->
<!--  🇺🇦  УКРАЇНСЬКА                           -->
<!-- ═══════════════════════════════════════════ -->
<details>
<summary><strong>🇺🇦 Українська</strong></summary>

## 👁️ FaceGuard — Захист приватності та виявлення слідкування за допомогою ШІ

**Застосунок на базі ШІ, що виявляє сторонніх, які дивляться у ваш екран
або стежать за вами в реальному оточенні — без інтернету.**

[📥 Завантажити APK](#-встановлення) · [💸 Підтримати проєкт](#-підтримати-проєкт)

---

### 🔍 Що таке FaceGuard?

**FaceGuard** використовує камери смартфона та машинне навчання на пристрої
(ML Kit + MobileFaceNet) для виявлення моменту, коли стороння особа дивиться
на ваш екран або стежить за вами.

Застосунок навчається розпізнавати **обличчя власника** і миттєво реагує,
коли з'являється **чужа людина** — подає гаптичний сигнал тривоги та робить
фото з відміткою часу, GPS-координатами та компасним азимутом.

Усе працює **100% локально** — без інтернету, без хмари, дані нікуди не передаються.

---

### ⚙️ Два режими роботи

#### 🖥️ Режим 1 — Захист від підглядування в екран (Shoulder Surfing)
Використовує **фронтальну камеру** для захисту екрана від несанкціонованого перегляду.

FaceGuard аналізує обличчя в реальному часі, перевіряючи орієнтацію голови
(yaw і roll), щоб підтвердити, що людина дивиться прямо в дисплей. Коли виявлено
несанкціоноване обличчя:
- подає миттєвий **подвійний гаптичний сигнал**;
- **фотографує** особу (дзеркально виправлене фронтальне фото);
- **записує подію** з часовою міткою, GPS і азимутом.

**Застосування:** читання особистих повідомлень у громадських місцях, робота
з конфіденційними документами, мобільний банкінг у транспорті.

#### 🕵️ Режим 2 — Виявлення фізичного стеження
Використовує **задню (тилову) камеру** для виявлення фізичного спостереження за вами.

FaceGuard аналізує обличчя навколо і фіксує, коли **те саме невідоме обличчя
з'являється повторно** — через певний час або в іншому місці, — що свідчить про
навмисне спостереження:
- подає **гаптичний сигнал тривоги**;
- **фотографує** підозрювану особу;
- **записує подію** з часовою міткою, GPS і азимутом.

Налаштовувані пороги: інтервал часу (секунди) і відстань (метри).
Власник і білий список виключаються з тривог.

**Застосування:** виявлення «хвоста» у громадських місцях, ідентифікація
повторних візуальних контактів з незнайомцями.

---

### ✨ Можливості

| Функція | Опис |
|---|---|
| 🤖 **Розпізнавання облич на ШІ** | ML Kit + MobileFaceNet — точне зіставлення на пристрої |
| 👤 **Реєстрація власника** | Зареєструйте своє обличчя — запам'ятовується назавжди |
| 👥 **Білий список** | Додайте довірених осіб для виключення з тривог |
| 🚨 **Гаптичні сигнали** | Подвійний імпульс (Режим 1) або одинарний (Режим 2) |
| 📸 **Фото особи** | Автоматична зйомка виявленого обличчя |
| 🏷️ **Вотермарк на фото** | Час, GPS, азимут, режим та ID об'єкта на кожному фото |
| 📋 **Журнал подій** | Повна історія виявлень, згрупована за особою |
| 📍 **Геолокація** | GPS-координати фіксуються для кожної події |
| 🧭 **Компасний азимут** | Напрямок записується разом із кожним виявленням |
| ⚙️ **Налаштування** | Пороги часу/відстані та частота кадрів аналізу |
| ⚡ **100% офлайн** | Інтернет не потрібен — всі дані на пристрої |

---

### 📥 Встановлення

**Вимоги:** Android 6.0 (API 24) або вище

**Необхідні дозволи:**
- 📷 **Камера** — для виявлення облич (обов'язково)
- 📳 **Вібрація** — для гаптичних сигналів
- 💾 **Сховище / Файлова система** — для збереження фото та журналів подій на пристрій
- 📍 **Геолокація** *(опційно)* — для GPS-міток у журналі подій

**Крок 1 — Дозвольте встановлення з невідомих джерел**

> **Налаштування → Безпека → Встановлення з невідомих джерел** → увімкніть для файлового менеджера

**Крок 2 — Завантажте APK**

Перейдіть до **[Releases](https://github.com/MigrantVano/faceguard-app/releases)**
і завантажте `FaceGuard-v1.0-release.apk`

Пряме посилання:
```
https://github.com/MigrantVano/faceguard-app/releases/latest/download/FaceGuard-v1.0-release.apk
```

**Крок 3 — Встановіть**

Відкрийте завантажений файл через файловий менеджер і натисніть **«Встановити»**.

**Крок 4 — Перший запуск**

1. Надайте необхідні дозволи (Камера — обов'язково)
2. Перейдіть до **«Калібрування»** і зареєструйте своє обличчя
3. За потреби додайте довірених осіб до білого списку
4. Оберіть режим і натисніть **«Розпочати захист»**

---

### 🗺️ Плани розвитку

Заплановані функції для майбутніх версій:

- 🐛 **Виправлення помилок і оптимізація продуктивності**
- ⚙️ **Розширені налаштування** — детальніше керування чутливістю виявлення та сповіщеннями
- 🔄 **Повноцінний фоновий режим** — постійний захист без необхідності тримати застосунок відкритим
- 📂 **Пакетний аналіз фото/відео** — завантаження та аналіз медіафайлів, записаних на будь-яких інших пристроях
- 🌐 **P2P-звірка загроз** — Можливість звіряти потенційних зловмисників з іншими учасниками проєкту чи користувачами застосунку через безпечний P2P-обмін даними. Сервер розробника виконуватиме виключно сигнальну функцію і ніколи не матиме доступу до даних користувачів. Повний контроль: ви самі обираєте, якими даними та обличчями готові ділитися.
- 🎨 **Ребрендинг на основі думки спільноти** — Готовність до зміни назви, логотипа чи візуального стилю на основі відгуків, пропозицій та побажань користувачів.

---

### 🐛 Баг-репорти та зворотний зв'язок

Автор наразі не має можливості та ресурсів для повноцінного тестування застосунку на великій кількості різних пристроїв Android та версій ОС. Якщо ви виявили помилку, збій або маєте пропозиції щодо покращення — буду щиро вдячний за ваші баг-репорти та відгуки! Будь ласка, створюйте **Issue** у репозиторії.

---

### 🛡️ Конфіденційність і безпека

- Всі біометричні дані зберігаються **лише локально** (Room / SQLite)
- Вихідний код захищено обфускацією **R8/ProGuard**
- **Мережеві запити відсутні**
- Дозвіл на інтернет **не потрібен**

> **Щодо відкриття коду:** вихідний код *можливо* колись стане публічним —
> якщо донати досягнуть рівня, достатнього для підтримки подальшої розробки
> і, що не менш важливо, для забезпечення подальшого існування та творчого
> потенціалу автора проєкту. 🙏😄
> А поки що код тихенько ховається за ProGuard — як обличчя в натовпі.

---

### 🏗️ Технологічний стек

- **Мова:** Kotlin · **UI:** Jetpack Compose + Material 3
- **Камера:** CameraX · **Виявлення облич:** Google ML Kit
- **Ембедінги облич:** TensorFlow Lite (MobileFaceNet)
- **БД:** Room (SQLite) · **Архітектура:** MVVM + Repository

---

### 💸 Підтримати проєкт

| Монета | Адреса |
|---|---|
| **TON (Gram)** | `UQDFPvRaNYfq7_iAAdAXvjWKfuMWjSA-CgCURw4PTsmVQT0c` |
| **USDT (TRC-20)** | `TJLcJ7RwWQt6X7VQ42oh5jwVuiiX3B7Rye` |
| **Ethereum (ETH)** | `0xfDfB6f6598e0bEF90c1aF534D0eA3431eE763010` |
| **Monero (XMR)** | `427UNLUeHRvKBmceHqo9wzaMgpAww63zBSEW46YhagqWX92n47gSGXUU3KEgoUUxmPcoxis84i71UdDuBfBnnqxAJteMGEp` |
| **Bitcoin (BTC)** | `bc1q277wcjdye6zhjhezlxacrtf7q7n4708sucjd70` |
| **Solana (SOL)** | `3rZ5ng87j6nva5RcwzeN32VLhNDchVMr4gJSiNCaYJrt` |
| **Tron (TRX)** | `TY8AqkoyUUdPnyaVBbfijufdYLqsNATdfc` |
| **Litecoin (LTC)** | `ltc1qwq02l7dxnn9y48n7hlwu6gfknnk3k2z0pzx5wh` |

---

📄 **Ліцензія:** MIT — вільне використання з зазначенням авторства.

</details>

---
<!-- ═══════════════════════════════════════════ -->
<!--  🇷🇺  РУССКИЙ                              -->
<!-- ═══════════════════════════════════════════ -->
<details>
<summary><strong>🇷🇺 Русский</strong></summary>

## 👁️ FaceGuard — Защита приватности и обнаружение слежки с помощью ИИ

**Приложение на базе ИИ, которое обнаруживает посторонних, смотрящих в ваш экран
или наблюдающих за вами в реальном окружении — без интернета.**

[📥 Скачать APK](#-установка) · [💸 Поддержать проект](#-поддержать-проект)

---

### 🔍 Что такое FaceGuard?

**FaceGuard** использует камеры смартфона и машинное обучение на устройстве
(ML Kit + MobileFaceNet) для определения момента, когда посторонний смотрит
на ваш экран или следит за вами.

Приложение обучается распознавать **лицо владельца** и мгновенно реагирует,
когда появляется **чужой человек** — подаёт гаптический сигнал тревоги и делает
фото с отметкой времени, GPS-координатами и азимутом компаса.

Всё работает **100% локально** — без интернета, без облака, данные никуда не уходят.

---

### ⚙️ Два режима работы

#### 🖥️ Режим 1 — Защита от подглядывания в экран (Shoulder Surfing)
Использует **фронтальную камеру** для защиты экрана от несанкционированного просмотра.

FaceGuard анализирует лица в реальном времени, проверяя ориентацию головы
(yaw и roll), чтобы убедиться, что человек смотрит прямо в дисплей. При обнаружении
постороннего лица:
- подаёт мгновенный **двойной гаптический сигнал**;
- **фотографирует** человека (зеркально скорректированное фронтальное фото);
- **записывает событие** с временной меткой, GPS и азимутом.

**Применение:** чтение личных сообщений в общественных местах, работа с
конфиденциальными документами, мобильный банкинг в транспорте.

#### 🕵️ Режим 2 — Обнаружение физической слежки
Использует **тыльную (заднюю) камеру** для обнаружения физического наблюдения за вами.

FaceGuard анализирует лица вокруг и фиксирует, когда **одно и то же неизвестное
лицо появляется повторно** — через заданный интервал времени или в новом месте, —
что свидетельствует о намеренной слежке:
- подаёт **гаптический сигнал тревоги**;
- **фотографирует** подозреваемого;
- **записывает событие** с временной меткой, GPS и азимутом.

Настраиваемые пороги: интервал времени (секунды) и расстояние (метры).
Владелец и белый список исключаются из тревог.

**Применение:** обнаружение «хвоста» в общественных местах, выявление
повторных визуальных контактов с незнакомцами в вашем окружении.

---

### ✨ Возможности

| Функция | Описание |
|---|---|
| 🤖 **Распознавание лиц на ИИ** | ML Kit + MobileFaceNet — точное сопоставление на устройстве |
| 👤 **Регистрация владельца** | Зарегистрируйте своё лицо — запоминается навсегда |
| 👥 **Белый список** | Добавьте доверенных лиц для исключения из тревог |
| 🚨 **Гаптические сигналы** | Двойной импульс (Режим 1) или одинарный (Режим 2) |
| 📸 **Фото нарушителя** | Автоматическая съёмка обнаруженного лица |
| 🏷️ **Вотермарк на фото** | Время, GPS, азимут, режим и ID объекта на каждом фото |
| 📋 **Журнал событий** | Полная история обнаружений, сгруппированная по персоне |
| 📍 **Геолокация** | GPS-координаты фиксируются для каждого события |
| 🧭 **Азимут компаса** | Направление записывается вместе с каждым обнаружением |
| ⚙️ **Настройки** | Пороги времени/расстояния и частота кадров анализа |
| ⚡ **100% офлайн** | Интернет не нужен — все данные на устройстве |

---

### 📥 Установка

**Требования:** Android 6.0 (API 24) или выше

**Необходимые разрешения:**
- 📷 **Камера** — для обнаружения лиц (обязательно)
- 📳 **Вибрация** — для гаптических сигналов
- 💾 **Хранилище / Файловая система** — для сохранения фото и журналов событий на устройство
- 📍 **Геолокация** *(опционально)* — для GPS-меток в журнале событий

**Шаг 1 — Разрешите установку из неизвестных источников**

> **Настройки → Безопасность → Установка из неизвестных источников** → включить для файлового менеджера

**Шаг 2 — Скачайте APK**

Перейдите в раздел **[Releases](https://github.com/MigrantVano/faceguard-app/releases)**
и скачайте `FaceGuard-v1.0-release.apk`

Прямая ссылка:
```
https://github.com/MigrantVano/faceguard-app/releases/latest/download/FaceGuard-v1.0-release.apk
```

**Шаг 3 — Установите**

Откройте скачанный файл через файловый менеджер и нажмите **«Установить»**.

**Шаг 4 — Первый запуск**

1. Выдайте необходимые разрешения (Камера — обязательно)
2. Перейдите в **«Калибровка»** и зарегистрируйте своё лицо
3. При желании добавьте доверенных лиц в белый список
4. Выберите режим и нажмите **«Начать защиту»**

---

### 🗺️ Планы по развитию

Запланированные функции для будущих версий:

- 🐛 **Устранение багов и оптимизация производительности**
- ⚙️ **Расширенные настройки** — детальное управление чувствительностью обнаружения и уведомлениями
- 🔄 **Полноценный фоновый режим** — постоянная защита без необходимости держать приложение открытым
- 📂 **Пакетный анализ фото/видео** — загрузка и анализ медиафайлов, записанных на любых других устройствах
- 🌐 **P2P-сверка угроз** — Возможность сверять потенциальных злоумышленников с другими участниками проекта или пользователями приложения через защищенный P2P-обмен данными. Сервер разработчика будет выполнять исключительно сигнальную функцию и никоим образом не получит данные пользователей. Полный контроль: вы сами выбираете, какими данными и лицами готовы поделиться для сверки.
- 🎨 **Ребрендинг на основе мнения пользователей** — Готовность к изменению названия, логотипа или визуального стиля на основе отзывов, предложений и пожеланий сообщества.

---

### 🐛 Баг-репорты и обратная связь

У автора на данный момент нет возможности и ресурсов для полноценного тестирования приложения на большом количестве различных устройств Android и версий ОС. Если вы столкнулись с ошибкой, сбоем или у вас есть предложения по улучшению — буду очень благодарен за ваши баг-репорты и отзывы! Пожалуйста, создавайте **Issue** в репозитории.

---

### 🛡️ Конфиденциальность и безопасность

- Все биометрические данные хранятся **только локально** (Room / SQLite)
- Исходный код защищён обфускацией **R8/ProGuard**
- **Сетевые запросы отсутствуют**
- Разрешение на интернет **не требуется**

> **Об открытии кода:** исходный код *возможно* станет публичным в какой-то
> момент в будущем — при условии, что донаты достигнут уровня, достаточного
> для поддержки дальнейшей разработки и, что не менее важно, для обеспечения
> дальнейшего существования и творческого потенциала автора проекта. 🙏😄
> А пока что код скромно прячется за ProGuard — прямо как лицо в толпе.

---

### 🏗️ Технологический стек

- **Язык:** Kotlin · **UI:** Jetpack Compose + Material 3
- **Камера:** CameraX · **Распознавание лиц:** Google ML Kit
- **Эмбеддинги лиц:** TensorFlow Lite (MobileFaceNet)
- **БД:** Room (SQLite) · **Архитектура:** MVVM + Repository

---

### 💸 Поддержать проект

| Монета | Адрес |
|---|---|
| **TON (Gram)** | `UQDFPvRaNYfq7_iAAdAXvjWKfuMWjSA-CgCURw4PTsmVQT0c` |
| **USDT (TRC-20)** | `TJLcJ7RwWQt6X7VQ42oh5jwVuiiX3B7Rye` |
| **Ethereum (ETH)** | `0xfDfB6f6598e0bEF90c1aF534D0eA3431eE763010` |
| **Monero (XMR)** | `427UNLUeHRvKBmceHqo9wzaMgpAww63zBSEW46YhagqWX92n47gSGXUU3KEgoUUxmPcoxis84i71UdDuBfBnnqxAJteMGEp` |
| **Bitcoin (BTC)** | `bc1q277wcjdye6zhjhezlxacrtf7q7n4708sucjd70` |
| **Solana (SOL)** | `3rZ5ng87j6nva5RcwzeN32VLhNDchVMr4gJSiNCaYJrt` |
| **Tron (TRX)** | `TY8AqkoyUUdPnyaVBbfijufdYLqsNATdfc` |
| **Litecoin (LTC)** | `ltc1qwq02l7dxnn9y48n7hlwu6gfknnk3k2z0pzx5wh` |

---

📄 **Лицензия:** MIT — свободное использование с указанием авторства.

</details>
