# 🎯 Avito Sniper — Real-Time Market Monitoring & Telegram SaaS Bot

Автоматизированная система мониторинга вторичного рынка ноутбуков в реальном времени на **Python** с расчётом потенциальной маржи и подписочным Telegram-ботом.

## Возможности

- **Сбор и парсинг объявлений (`Chrome CDP` + `BeautifulSoup`):**
  - Имитация естественной пользовательской сессии с переходом внутрь карточек и разбором полной таблицы характеристик.
  - Автоматическая проверка работоспособности прокси с откатом при недоступности.
- **Фильтрация и оценка ликвидности:**
  - Автоматический отбор ликвидных моделей ноутбуков (MacBook M1–M4, игровые RTX/GTX, современные i5/i7/Ryzen) и расчёт потенциальной маржи.
- **Telegram SaaS-бот (`SQLite` + `Requests`):**
  - Админ-панель с переключением режимов (закрытый тест / подписки, эксклюзивная выдача / общая рассылка).
  - Пробный период, реферальная система, учёт пользователей в SQLite и экспорт данных в CSV.
  - Все секреты (`BOT_TOKEN`, `ADMIN_CHAT_ID`, прокси) конфигурируются исключительно через переменные окружения.

## Запуск

```bash
pip install requests beautifulsoup4
export BOT_TOKEN="your_telegram_bot_token"
export ADMIN_CHAT_ID="your_admin_chat_id"
python3 main.py
```

## Стек

`Python` · `SQLite` · `Telegram Bot API` · `BeautifulSoup` · `Chrome DevTools Protocol` · `Multithreading`
