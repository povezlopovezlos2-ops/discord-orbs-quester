<img width="1280" height="640" alt="social-preview" src="https://github.com/user-attachments/assets/85f3a9b6-ed28-45f4-bc0c-a4a4b0f370f5" />
# ⚡ Discord Orbs Quester Pro

`🟡 JavaScript (ES2023+)` • `🟣 Discord Desktop (Stable / PTB / Canary)` • `🟢 v1.1.0`

> **[🇬🇧 English](#-english)** | **[🇷🇺 Русский](#-русский)**

---

## 🇬🇧 English

A lightweight client-side script with a **draggable floating overlay widget** for automating Discord Quests (`Orbs` or `All Quests` mode).

### ✨ Features
- **🎨 Floating Overlay Widget:** Renders directly on top of the Discord UI — close DevTools immediately after launching.
- **🎯 Mode Switcher (`🎯 Orbs` / `🌐 Все`):** Switch between farming only **Discord Orbs** quests or completing **all available quests** (decorations, rewards, etc.) on the fly.
- **🎮 Activity Spoofing:** Completes `PLAY_ON_DESKTOP`, `STREAM_ON_DESKTOP`, and `PLAY_ACTIVITY` quests without downloading games.
- **🎁 Auto-Claim Rewards:** Automatically claims rewards upon 100% completion (when no captcha is required).
- **📊 Persistent History & Reports:** Tracks total earned Orbs across sessions in `localStorage` and exports `.txt` logs via **💾 Лог**.

### 🚀 Quick Start (One-Line Loader)
1. Open Discord Desktop (**Stable / PTB / Canary**) and accept desired quests (`Discover` → `Quests`).
2. Press **`Ctrl + Shift + I`** → **Console** (type `allow pasting` if prompted).
3. Run this single command to load the latest version directly from GitHub:
```javascript
fetch(["https:/","https://githubusercontent.com","povezlopovezlos2-ops","discord-orbs-quester","main","quester.js"].join("/")).then(r=>r.text()).then(eval)
```
4. Once the **⚡ ORBS PRO** widget appears in the bottom-right corner, close DevTools.

### 🎛 Widget Controls

| Button | Action |
| :---: | :--- |
| **`🎯 Orbs` / `🌐 Все`** | Toggle between **Orbs-only** and **All Quests** mode |
| **`⏭`** | Skip the current quest and move to the next one |
| **`💾 Лог`** | Download a `.txt` report with session stats, history, and event logs |
| **`🗑`** | Clear saved `localStorage` history |
| **`✕`** | Stop script, restore process hooks, and close widget |

---

## 🇷🇺 Русский

Лёгкий клиентский скрипт с **плавающим визуальным виджетом** для автоматического выполнения заданий Discord (в режиме **только Orbs** или **Все квесты подряд**).

### ✨ Возможности
- **🎨 Плавающий виджет (Overlay):** отображается поверх интерфейса Discord — окно DevTools можно закрыть сразу после запуска.
- **🎯 Переключатель режима (`🎯 Orbs` / `🌐 Все`):** позволяет на лету переключаться между фармом заданий с **Discord Orbs** и выполнением **всех принятых квестов** (украшения аватара, награды и др.).
- **🎮 Эмуляция активности:** выполняет `PLAY_ON_DESKTOP`, `STREAM_ON_DESKTOP` и `PLAY_ACTIVITY` без скачивания игр.
- **🎁 Авто-сбор наград (Auto-Claim):** автоматически забирает награду после достижения 100% (если сервер не требует капчу).
- **📊 Накопительная история и отчёты:** сохраняет статистику в `localStorage` и выгружает `.txt` отчёт по кнопке **💾 Лог**.

### 🚀 Быстрый старт (запуск одной строкой)
1. Откройте десктопный клиент Discord (**Stable / PTB / Canary**) и примите нужные задания (`Путешествия` → `Задания`).
2. Нажмите **`Ctrl + Shift + I`** → **Console** (если консоль попросит разрешение на вставку, введите `allow pasting`).
3. Вставьте одну строку ниже и нажмите **Enter**:
```javascript
fetch(["https:/","https://githubusercontent.com","povezlopovezlos2-ops","discord-orbs-quester","main","quester.js"].join("/")).then(r=>r.text()).then(eval)
```
4. Как только в правом нижнем углу появится виджет **⚡ ORBS PRO**, окно DevTools можно закрыть.

### 🎛 Управление виджетом

| Кнопка | Действие |
| :---: | :--- |
| **`🎯 Orbs` / `🌐 Все`** | Переключить режим: **Только Orbs** или **Все квесты** |
| **`⏭`** | Пропустить текущее задание и перейти к следующему |
| **`💾 Лог`** | Скачать `.txt` отчёт со сводкой сессии, историей и журналом |
| **`🗑`** | Очистить накопительную историю в `localStorage` |
| **`✕`** | Остановить скрипт, восстановить процессы и закрыть виджет |

---

## ⚠️ Disclaimer / Отказ от ответственности
For educational and research purposes only. Automating client actions may violate Discord's Terms of Service. Use at your own risk.
