# ⚡ Discord Orbs Quester Pro

![JavaScript](https://shields.io)
![Discord](https://shields.io)
![License](https://shields.io)

> **[🇬🇧 English](#-english)** | **[🇷🇺 Русский](#-русский)**

---

## 🇬🇧 English

A lightweight client-side script with a **draggable floating overlay widget** for automating Discord Quests that reward **Discord Orbs**.

### ✨ Features
- **🎨 Floating Overlay Widget:** Renders directly on top of the Discord UI — you can close DevTools immediately after launching.
- **🎯 Orbs Filtering:** Automatically detects only accepted quests that reward Discord Orbs.
- **🎮 Activity Spoofing:** Completes `PLAY_ON_DESKTOP`, `STREAM_ON_DESKTOP`, and `PLAY_ACTIVITY` quests without downloading or running heavy games.
- **🎁 Auto-Claim Rewards:** Automatically claims Orbs once a quest reaches 100% (when no captcha is required).
- **📊 Persistent History & Reports:** Tracks total earned Orbs across sessions in `localStorage` and exports detailed `.txt` reports via the **💾 Отчёт** button.

### 🚀 Quick Start
1. Open Discord Desktop (**Stable / PTB / Canary**) and accept available **Orbs** quests (`Discover` → `Quests`).
2. Press **`Ctrl + Shift + I`** to open DevTools and switch to the **Console** tab.
3. Open [`quester.js`](./quester.js), copy the entire code, paste it into the console, and press **Enter**.
4. Once the **⚡ ORBS PRO** widget appears in the bottom-right corner, you can close DevTools.

### 🎛 Widget Controls

| Button | Action |
| :---: | :--- |
| **`⏭`** | Skip the current quest and move to the next one |
| **`💾 Отчёт`** | Download a `.txt` report with session stats, history, and event logs |
| **`🗑`** | Clear saved `localStorage` history |
| **`✕`** | Stop script, restore process hooks, and close widget |

> 💡 **Tip:** Drag the purple header (**`⚡ ORBS PRO`**) to move the widget anywhere on your screen.

### ⚠️ Disclaimer
This project is provided strictly for educational and research purposes. Automating client actions may violate Discord's Terms of Service. Use at your own risk.

---

## 🇷🇺 Русский

Лёгкий клиентский скрипт с **плавающим визуальным виджетом** для автоматического выполнения заданий Discord (Quests) с наградой в виде **Discord Orbs**.

### ✨ Возможности
- **🎨 Плавающий виджет (Overlay):** отображается поверх интерфейса Discord — окно DevTools можно закрыть сразу после запуска.
- **🎯 Фильтрация по Orbs:** автоматически находит только принятые задания, за которые дают Discord Orbs.
- **🎮 Эмуляция активности:** выполняет задания типов `PLAY_ON_DESKTOP`, `STREAM_ON_DESKTOP` и `PLAY_ACTIVITY` без скачивания и запуска тяжёлых игр.
- **🎁 Авто-сбор наград (Auto-Claim):** автоматически забирает награду после достижения 100% (если сервер не запрашивает капчу).
- **📊 Накопительная история и отчёты:** сохраняет общую статистику заработанных Orbs между сессиями в `localStorage` и выгружает подробный `.txt` отчёт по кнопке **💾 Отчёт**.

### 🚀 Быстрый старт
1. Откройте десктопный клиент Discord (**Stable / PTB / Canary**) и примите доступные задания с наградой **Orbs** (`Путешествия` → `Задания`).
2. Нажмите **`Ctrl + Shift + I`**, чтобы открыть DevTools, и перейдите во вкладку **Console**.
3. Откройте файл [`quester.js`](./quester.js), скопируйте весь код целиком, вставьте в консоль и нажмите **Enter**.
4. Как только в правом нижнем углу появится виджет **⚡ ORBS PRO**, окно DevTools можно закрыть.

### 🎛 Управление виджетом

| Кнопка | Действие |
| :---: | :--- |
| **`⏭`** | Пропустить текущее задание и перейти к следующему |
| **`💾 Отчёт`** | Скачать `.txt` файл со сводкой сессии, историей и журналом событий |
| **`🗑`** | Очистить накопительную историю в `localStorage` |
| **`✕`** | Остановить скрипт, восстановить список процессов и закрыть виджет |

> 💡 **Совет:** зажмите фиолетовую шапку (**`⚡ ORBS PRO`**) мышью, чтобы перетащить виджет в любое удобное место окна Discord.

### ⚠️ Отказ от ответственности
Проект создан исключительно в ознакомительных и исследовательских целях. Автоматизация действий в клиенте может нарушать Условия использования (ToS) Discord. Используйте на свой страх и риск.
