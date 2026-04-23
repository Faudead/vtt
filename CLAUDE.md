# VTT Project — Context for Claude Code

## Проєкт
Простий веб-інструмент для настільних рольових ігор (аналог Roll20).
Один розробник, без досвіду, ітеративно.

## Середовище
- Розробка: локально через Claude Code
- Продакшн: AlmaLinux сервер, Docker + docker-compose
- Деплой: git pull + docker compose up -d

## Стек
- client/: HTML + CSS + vanilla JS (без фреймворків)
- server/: Node.js + пакет ws (WebSocket)
- Інфра: nginx для статики, docker-compose для оркестрації

## Структура
vtt/
├── CLAUDE.md
├── docker-compose.yml
├── .env
├── client/
│   ├── index.html
│   ├── style.css
│   └── main.js
└── server/
    ├── Dockerfile
    ├── package.json
    └── server.js

## Поточний статус
Ітерація 1 — не почата.

## План ітерацій

### ✅ Ітерація 1 — Local VTT (статичний фронтенд)
- [ ] client/index.html + style.css + main.js
- [ ] Canvas з сіткою 20×15, клітина 60px
- [ ] Токени: клік → кружок на клітині
- [ ] Drag & drop токенів по сітці
- [ ] Панель з кубиками: d4 d6 d8 d10 d12 d20
- [ ] Лог останніх 5 ролів
- [ ] docker-compose.yml з nginx для client/
- [ ] Працює на сервері: http://IP:3000

### 🔵 Ітерація 2 — Мультиплеєр
- [ ] server/server.js — Node.js + WebSocket
- [ ] server/Dockerfile
- [ ] Додати server сервіс у docker-compose.yml
- [ ] Синхронізація токенів між клієнтами
- [ ] Базові дані токена: ім'я, HP current/max

### 🟡 Ітерація 3 — Ролі + Fog of War
- [ ] GM / Player ролі (без складної авторизації)
- [ ] GM бачить все, Player — тільки revealed зони
- [ ] GM reveal/hide клітин

### 🟣 Ітерація 4 — (потім)
- Персонажі, здібності — не думаємо про це зараз

## Правила
- Кожен крок = видимий результат у браузері
- Не ускладнювати поки поточна ітерація не працює
- Коментарі в коді — бажані, я вчусь
- Зміни в docker-compose — мінімальні і пояснені