# Drop Alem — Airdrop OS

**Русский | English**

---

## 🇷🇺 Русский

### О проекте

**Drop Alem** — персональная рабочая панель для организации активности в крипто- и airdrop-проектах. Она помогает вести каталог проектов, планировать задания, отслеживать роли и доступы, контролировать даты активностей и учитывать результаты после TGE.

### Основные возможности

- **Обзор и каталог проектов** — список проектов и быстрый доступ к их карточкам.
- **Карточка проекта** — основные данные, роли и доступы, активности и связанные записи.
- **Активности** — создание и редактирование задач, привязка к проектам, даты начала и завершения.
- **Календарь** — просмотр запланированных активностей по датам; отдельные даты публикаций и чекинов.
- **План на сегодня** — удобный список текущих и ближайших задач.
- **TGE и портфель** — учет токенов, продаж и оставшихся активов, а также сводная аналитика.
- **Записи и напоминания** — заметки и важная информация, которую нужно сохранить.

### Технологии и формат

- HTML, CSS и JavaScript.
- Веб-приложение с `manifest.webmanifest` и Service Worker.
- Поддержка установки в виде PWA в совместимых браузерах.
- Данные приложения сохраняются в браузере с использованием Local Storage.

### Запуск

1. Скачайте или клонируйте репозиторий.
2. Откройте `index.html` в браузере либо разместите файлы на статическом веб-хостинге.
3. Для корректной работы PWA и Service Worker используйте HTTPS или локальный сервер.

> **Важно:** в этой версии данные хранятся локально в браузере. Для загрузки данных используйте файл `drop-alem-backup` в качестве примера. Вы можете экспортировать (сохранить) свои данные в файл, а затем импортировать (загрузить) их обратно. Также можно экспортировать и импортировать собственный файл резервной копии. Очистка данных сайта или использование другого браузера/устройства может привести к тому, что сохранённые записи не будут доступны. Перед переносом или очисткой данных сохраните резервную копию.

---

## 🇬🇧 English

### About

**Drop Alem** is a personal workspace for organizing activity across crypto and airdrop projects. It helps users maintain a project catalog, plan tasks, track roles and access, manage activity dates, and record outcomes after TGE.

### Key Features

- **Dashboard and project catalog** — browse projects and quickly open their details.
- **Project details** — keep project information, roles and access, activities, and related notes together.
- **Activities** — create and edit tasks, link them to projects, and set start and end dates.
- **Calendar** — review scheduled activities by date, including separate publishing and check-in dates.
- **Today’s Plan** — keep current and upcoming tasks easy to find.
- **TGE and portfolio tracking** — record token amounts, sold and remaining assets, and review portfolio analytics.
- **Notes and reminders** — save important information and reminders.

### Technology

- HTML, CSS, and JavaScript.
- Web app with a `manifest.webmanifest` file and a Service Worker.
- Installable as a Progressive Web App (PWA) in supported browsers.
- Application data is stored in the browser using Local Storage.

### Getting Started

1. Download or clone this repository.
2. Open `index.html` in a browser, or deploy the files to a static web host.
3. Use HTTPS or a local development server for proper PWA and Service Worker behavior.

> **Note:** this version stores data locally in the browser. To import data, use the `drop-alem-backup` file as an example. You can export (save) your data to a file and then import (upload) it again. You can also export and import your own backup file. Clearing site data or switching browsers/devices may make saved records unavailable, so save a backup before clearing browser storage or moving to another device.
