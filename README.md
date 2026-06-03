# Jarvis Agent Bot

Персональный Telegram-бот на базе Claude Code Pro, работающий на VPS 24/7.

## Статус

✓ Полностью установлен и работает
- Сервер: 159.194.214.128
- Telegram: @dgeims_bot
- Авторизация: Claude Code Pro

## Управление

Скрипты управления находятся в `C:\Users\User\`:
- `bot-control.ps1` — управление ботом (status, logs, restart и т.д.)
- `bot-commands.md` — справочник всех команд
- `connect-to-bot.ps1` — прямое SSH подключение

Примеры:
```powershell
.\bot-control.ps1 status       # Статус бота
.\bot-control.ps1 logs         # Логи
.\bot-control.ps1 logs-live    # Логи в реальном времени
.\bot-control.ps1 restart      # Перезапустить бота
```

## Функции

- Обработка текстовых сообщений
- Распознавание голоса (Whisper)
- Анализ фото (Vision)
- Работа с видео
- Поддержка документов (PDF, DOCX, PPTX, TXT)
- Персональная память (SQLite база)

## Архитектура

- **Платформа:** Node.js + Grammy (Telegram framework)
- **AI:** Claude 3.5 Sonnet через Claude Code Pro
- **База:** SQLite (`/home/agent/.agent/memory.db`)
- **Память:** Файлы в `/home/agent/workspace/memory/`
- **Авторизация:** Claude Code credentials

## История развертывания

- **2026-06-02:** Начало установки
- **2026-06-03:** Завершение установки, полная диагностика пройдена, инструменты управления созданы
