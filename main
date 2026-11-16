#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Avito Sniper — v20.0 COMMERCIAL SaaS EDITION (Moscow)

Готовый коммерческий продукт для продажи доступа по подписке:
1. Анти-бан движок «Живой покупатель» (Real-Browser CDP + Item Click-Through):
   - Бот НЕ долбит пустой F5 по каталогу. Он заходит внутрь новых карточек (имитируя реального
     покупателя) и возвращается назад — антифрод Qrator видит 100% человеческую сессию.
   - Автоматически нажимает одиночную кнопку «Пройти проверку», если она появляется без капчи-пазла.
   - Автоматически проверяет AVITO_PROXY: если прокси живой — подключает его в Chrome;
     если трафик 0B (SUSPENDED) — работает напрямую без падений.
2. 100% точность оценки без мусора:
   - Считывает полную таблицу «Характеристики» (item-params) и полное описание внутри карточки.
   - Отбирает только ликвидные ноутбуки (MacBook M1-M4, Игровые RTX/GTX, Современные i5/i7/Ryzen)
     за сегодня и вчера с реальным торгом 2 000 – 8 000 ₽ и чистой маржой от 5 000 ₽.
3. Полная коммерческая SaaS-система в Telegram:
   - Переключение режимов «🧪 Закрытый тест» <-> «💳 Продажа подписок» прямо кнопкой в Админ-панели.
   - Переключение «В одни руки (Эксклюзив)» <-> «Всем подписчикам» кнопкой в Админ-панели.
   - Автоматический пробный период, прием заявок на оплату в 1 клик, реферальная программа, CSV-экспорт.
"""

import csv
import html
import io
import json
import os
import random
import re
import shutil
import socket
import sqlite3
import subprocess
import sys
import threading
import time
import traceback
from collections import deque
from datetime import datetime
from urllib.parse import urlparse

import requests
from bs4 import BeautifulSoup

BASE_DIR = os.path.dirname(os.path.abspath(__file__))


# =====================================================================
# 0. КОНФИГ И ДИНАМИЧЕСКИЕ НАСТРОЙКИ БИЗНЕСА
# =====================================================================

def load_env_file(path):
    if not os.path.exists(path):
        return
    with open(path, encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line or line.startswith("#") or "=" not in line:
                continue
            key, val = line.split("=", 1)
            os.environ.setdefault(key.strip(), val.strip().strip('"').strip("'"))


load_env_file(os.environ.get("CONFIG_FILE", os.path.join(BASE_DIR, "config.env")))


def env_bool(name, default):
    val = os.environ.get(name)
    if val is None or val.strip() == "":
        return default
    return val.strip().lower() in ("1", "true", "yes", "on", "да")


def env_int(name, default):
    try:
        return int(os.environ.get(name, default))
    except (TypeError, ValueError):
        return default


BOT_TOKEN = os.environ.get("BOT_TOKEN", "").strip()
ADMIN_CHAT_ID = env_int("ADMIN_CHAT_ID", 0)
ADMIN_USERNAME = os.environ.get("ADMIN_USERNAME", "").strip().lstrip("@")
TG_PROXY = os.environ.get("TG_PROXY", "").strip() or None
AVITO_PROXY = os.environ.get("AVITO_PROXY", "").strip() or None

TEST_MODE = env_bool("TEST_MODE", False)
EXCLUSIVE_DELIVERY = env_bool("EXCLUSIVE_DELIVERY", False)
FORCE_IPV4 = env_bool("FORCE_IPV4", False)

# Настройки тарифа для продажи
FREE_TRIAL_HOURS = env_int("FREE_TRIAL_HOURS", 5)
REFERRAL_BONUS_DAYS = env_int("REFERRAL_BONUS_DAYS", 7)
SUB_PRICE_RUB = env_int("SUB_PRICE_RUB", 1490)
SUB_PRICE_TEXT = f"{SUB_PRICE_RUB} ₽ / 30 дней"
PAYMENT_LINK = os.environ.get("PAYMENT_LINK", "").strip() or (f"https://t.me/{ADMIN_USERNAME}" if ADMIN_USERNAME else "")

# Настройки снайпера
FEED_REFRESH_RANGE = (28.0, 42.0)
MIN_ALLOWED_PRICE = 13000
MAX_ALLOWED_PRICE = 155000
MAX_SELLER_REVIEWS = 25
MAX_DEEP_CHECKS_PER_CYCLE = 4
SELLER_DEDUP_DAYS = 7
CDP_PORT = 9222

DB_FILE = os.path.join(BASE_DIR, os.environ.get("DB_FILE", "saas_sniper_bot.db"))
DEALS_CSV = os.path.join(BASE_DIR, os.environ.get("DEALS_CSV", "deals_log.csv"))
BROWSER_PROFILE = os.path.join(BASE_DIR, "avito_real_chrome_profile")
PROXY_EXT_DIR = os.path.join(BASE_DIR, "avito_proxy_auth_ext")

CATEGORIES = {
    "Gaming": "🎮 Игровые ноутбуки (RTX / GTX)",
    "MacBook": "🍎 Apple MacBook (M1 / M2 / M3 / M4)",
    "Office": "💼 Современные ультрабуки (i5 / i7 / Ryzen)",
}
DEFAULT_CATS = ["Gaming", "MacBook", "Office"]

if FORCE_IPV4:
    _orig_getaddrinfo = socket.getaddrinfo

    def _ipv4_only(host, port, family=0, type=0, proto=0, flags=0):
        return _orig_getaddrinfo(host, port, socket.AF_INET, type, proto, flags)

    socket.getaddrinfo = _ipv4_only

DB_LOCK = threading.Lock()
CSV_LOCK = threading.Lock()
PRIORITY_CITIES = deque()
INTERRUPT_SLEEP = threading.Event()


def log(msg):
    print(f"[{datetime.now().strftime('%H:%M:%S')}] {msg}", flush=True)


def fmt(n):
    return f"{int(n):,}".replace(",", " ")


def esc(s):
    return html.escape(str(s if s is not None else ""), quote=False)


def payment_instructions_text(chat_id):
    return (
        f"💳 <b>Оформление подписки ({SUB_PRICE_TEXT}):</b>\n\n"
        f"1️⃣ Нажмите кнопку «💸 Оплатить подписку» ниже (или напишите администратору).\n"
        f"2️⃣ В комментарии к платежу укажите ваш ID: <code>{chat_id}</code>\n"
        f"3️⃣ После перевода нажмите «✅ Я оплатил» — доступ откроется автоматически после подтверждения!"
    )


# =====================================================================
# 1. TELEGRAM API
# =====================================================================

PROXY_ENV_VARS = ("TG_PROXY", "HTTPS_PROXY", "https_proxy", "ALL_PROXY", "all_proxy",
                  "HTTP_PROXY", "http_proxy")


def _gsettings(key, schema="org.gnome.system.proxy"):
    try:
        out = subprocess.run(["gsettings", "get", schema, key], capture_output=True,
                             text=True, timeout=3)
    except (OSError, subprocess.SubprocessError):
        return None
    if out.returncode != 0:
        return None
    return out.stdout.strip().strip("'").strip('"')


def gnome_proxy():
    if _gsettings("mode") != "manual":
        return None
    for kind, scheme in (("https", "http"), ("http", "http"), ("socks", "socks5h")):
        host = _gsettings("host", f"org.gnome.system.proxy.{kind}")
        port = _gsettings("port", f"org.gnome.system.proxy.{kind}")
        if host and port and port.isdigit() and int(port) > 0:
            return f"{scheme}://{host}:{port}", kind
    return None


def resolve_proxy():
    if TG_PROXY:
        return TG_PROXY, "TG_PROXY (config.env)"
    for var in PROXY_ENV_VARS[1:]:
        val = (os.environ.get(var) or "").strip()
        if val:
            return val, f"системный прокси (${var})"
    found = gnome_proxy()
    if found:
        url, kind = found
        return url, f"системный прокси GNOME ({kind}: {url})"
    return None, "без прокси (прямое соединение)"


ACTIVE_PROXY, ACTIVE_PROXY_SRC = resolve_proxy()

_tg = requests.Session()
_tg.trust_env = True
if ACTIVE_PROXY:
    _tg.proxies = {"http": ACTIVE_PROXY, "https": ACTIVE_PROXY}


def tg_call(method, payload=None, files=None, timeout=15):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/{method}"
    for attempt in range(3):
        try:
            if files:
                r = _tg.post(url, data=payload or {}, files=files, timeout=timeout)
            else:
                r = _tg.post(url, json=payload or {}, timeout=timeout)
            data = r.json()
            if r.status_code == 429:
                time.sleep(int(data.get("parameters", {}).get("retry_after", 3)) + 1)
                continue
            if not data.get("ok") and method != "answerCallbackQuery":
                log(f"⚠️ Ошибка Telegram API ({method}): {r.status_code} {data.get('description', '')}")
            return data
        except requests.RequestException as e:
            log(f"⚠️ Сетевая ошибка Telegram ({method}): {e.__class__.__name__} (попытка {attempt + 1}/3)")
            time.sleep(pow(2, attempt + 1))
        except ValueError:
            return None
    return None


def tg_send(chat_id, text, markup=None, preview=False):
    payload = {"chat_id": chat_id, "text": text, "parse_mode": "HTML",
               "disable_web_page_preview": not preview}
    if markup:
        payload["reply_markup"] = markup
    return tg_call("sendMessage", payload)


def tg_ok(res):
    return bool(res and res.get("ok"))


# =====================================================================
# 2. БАЗА ДАННЫХ И УПРАВЛЕНИЕ ПОДПИСКАМИ
# =====================================================================

def db_exec(sql, params=(), fetch=None):
    with DB_LOCK:
        conn = sqlite3.connect(DB_FILE, timeout=20)
        conn.row_factory = sqlite3.Row
        try:
            cur = conn.execute(sql, params)
            if fetch == "one":
                row = cur.fetchone()
                result = dict(row) if row else None
            elif fetch == "all":
                result = [dict(r) for r in cur.fetchall()]
            else:
                result = cur.lastrowid
            conn.commit()
            return result
        finally:
            conn.close()


def _migrate(conn, table, columns):
    existing = [row[1] for row in conn.execute(f"PRAGMA table_info({table})").fetchall()]
    for name, definition in columns:
        if name not in existing:
            conn.execute(f"ALTER TABLE {table} ADD COLUMN {name} {definition}")


def init_db():
    global TEST_MODE, EXCLUSIVE_DELIVERY
    with DB_LOCK:
        conn = sqlite3.connect(DB_FILE, timeout=20)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS settings (
                key TEXT PRIMARY KEY,
                val TEXT
            )
        """)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS users (
                chat_id INTEGER PRIMARY KEY,
                username TEXT,
                first_name TEXT,
                city_slug TEXT DEFAULT 'moskva',
                categories TEXT DEFAULT 'Gaming,MacBook,Office',
                deal_mode TEXT DEFAULT 'BOTH',
                min_profit INTEGER DEFAULT 5000,
                max_budget INTEGER DEFAULT 150000,
                sub_until INTEGER DEFAULT 0,
                is_active INTEGER DEFAULT 1,
                created_at INTEGER
            )
        """)
        _migrate(conn, "users", [
            ("max_budget", "INTEGER DEFAULT 150000"),
            ("last_active_at", "INTEGER DEFAULT 0"),
            ("is_paid", "INTEGER DEFAULT 0"),
            ("total_paid_rub", "INTEGER DEFAULT 0"),
            ("payments_count", "INTEGER DEFAULT 0"),
            ("deals_received", "INTEGER DEFAULT 0"),
            ("expired_notified", "INTEGER DEFAULT 0"),
            ("referred_by", "INTEGER DEFAULT 0"),
            ("referrals_count", "INTEGER DEFAULT 0"),
            ("is_tester", "INTEGER DEFAULT 0"),
            ("last_deal_at", "INTEGER DEFAULT 0"),
        ])
        conn.execute("""
            CREATE TABLE IF NOT EXISTS seen_items (
                city_slug TEXT, item_id TEXT, created_at INTEGER, last_price INTEGER DEFAULT 0,
                PRIMARY KEY (city_slug, item_id)
            )
        """)
        _migrate(conn, "seen_items", [("last_price", "INTEGER DEFAULT 0")])
        conn.execute("""
            CREATE TABLE IF NOT EXISTS seen_sellers (
                city_slug TEXT, seller_key TEXT, created_at INTEGER,
                PRIMARY KEY (city_slug, seller_key)
            )
        """)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS cached_deals (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                city_slug TEXT, category TEXT, deal_type TEXT, title TEXT,
                hardware_title TEXT, specs_badge TEXT, condition_note TEXT DEFAULT '',
                price INTEGER, market_price INTEGER, target_offer INTEGER,
                direct_profit INTEGER, torg_profit INTEGER, roi_pct INTEGER,
                views_badge TEXT, url TEXT, msg_soft TEXT DEFAULT '', msg_hard TEXT DEFAULT '',
                created_ts INTEGER
            )
        """)
        _migrate(conn, "cached_deals", [
            ("condition_note", "TEXT DEFAULT ''"),
            ("msg_soft", "TEXT DEFAULT ''"),
            ("msg_hard", "TEXT DEFAULT ''"),
            ("assigned_to", "INTEGER DEFAULT 0"),
        ])
        conn.execute("""
            UPDATE users
            SET city_slug = 'moskva',
                is_active = 1,
                min_profit = CASE WHEN min_profit < 5000 THEN 5000 ELSE min_profit END
            WHERE chat_id = ?
        """, (ADMIN_CHAT_ID,))
        conn.commit()
        conn.close()

    saved_test = get_setting("TEST_MODE")
    if saved_test is not None:
        TEST_MODE = saved_test == "1"
    saved_excl = get_setting("EXCLUSIVE_DELIVERY")
    if saved_excl is not None:
        EXCLUSIVE_DELIVERY = saved_excl == "1"


def get_setting(key):
    row = db_exec("SELECT val FROM settings WHERE key = ?", (key,), fetch="one")
    return row["val"] if row else None


def set_setting(key, val):
    db_exec("INSERT OR REPLACE INTO settings (key, val) VALUES (?, ?)", (key, str(val)))


def is_admin(chat_id):
    return int(chat_id) == int(ADMIN_CHAT_ID)


def has_access(user):
    if is_admin(user["chat_id"]):
        return True
    if TEST_MODE:
        return bool(user.get("is_tester"))
    return int(user.get("sub_until") or 0) > int(time.time())


def user_cats(user):
    return [c for c in (user.get("categories") or "").split(",") if c in CATEGORIES]


def get_user(chat_id):
    return db_exec("SELECT * FROM users WHERE chat_id = ?", (chat_id,), fetch="one")


def get_or_create_user(chat_id, username="", first_name="", referrer_id=0):
    now = int(time.time())
    user = get_user(chat_id)
    if user:
        db_exec(
            "UPDATE users SET last_active_at = ?, username = ?, first_name = ? WHERE chat_id = ?",
            (now, username or user.get("username") or "", first_name or user.get("first_name") or "Клиент", chat_id),
        )
        return get_user(chat_id), False

    if is_admin(chat_id):
        sub_until, is_paid = now + 315360000, 1
    elif TEST_MODE:
        sub_until, is_paid = 0, 0
    else:
        sub_until, is_paid = now + FREE_TRIAL_HOURS * 3600, 0

    valid_ref = referrer_id if (referrer_id and int(referrer_id) != int(chat_id) and get_user(referrer_id)) else 0
    db_exec("""
        INSERT INTO users (chat_id, username, first_name, city_slug, categories, deal_mode,
                           min_profit, max_budget, sub_until, is_active, created_at, last_active_at,
                           is_paid, referred_by)
        VALUES (?, ?, ?, 'moskva', ?, 'BOTH', 5000, 150000, ?, 1, ?, ?, ?, ?)
    """, (chat_id, username or "", first_name or "Клиент", ",".join(DEFAULT_CATS),
          sub_until, now, now, is_paid, valid_ref))
    return get_user(chat_id), True


def update_user_field(chat_id, field, value):
    allowed = {"city_slug", "categories", "deal_mode", "min_profit", "max_budget", "sub_until",
               "is_active", "expired_notified", "is_tester"}
    if field not in allowed:
        raise ValueError(field)
    db_exec(f"UPDATE users SET {field} = ? WHERE chat_id = ?", (value, chat_id))


def activate_paid_subscription(target_id, days=30, amount_rub=SUB_PRICE_RUB):
    now = int(time.time())
    row = get_user(target_id)
    if not row:
        return None, 0
    new_until = max(now, int(row.get("sub_until") or 0)) + days * 86400
    db_exec("""
        UPDATE users SET sub_until = ?, is_paid = 1, is_active = 1, expired_notified = 0,
               total_paid_rub = COALESCE(total_paid_rub, 0) + ?,
               payments_count = COALESCE(payments_count, 0) + 1
        WHERE chat_id = ?
    """, (new_until, amount_rub, target_id))

    rewarded = 0
    ref_id = int(row.get("referred_by") or 0)
    if int(row.get("payments_count") or 0) == 0 and ref_id:
        ref = get_user(ref_id)
        if ref:
            db_exec("""
                UPDATE users SET sub_until = ?, referrals_count = COALESCE(referrals_count, 0) + 1,
                       expired_notified = 0 WHERE chat_id = ?
            """, (max(now, int(ref.get("sub_until") or 0)) + REFERRAL_BONUS_DAYS * 86400, ref_id))
            rewarded = ref_id
    return new_until, rewarded


def get_active_recipients():
    return [u for u in db_exec("SELECT * FROM users WHERE is_active = 1", fetch="all") if has_access(u)]


def check_and_notify_expired():
    if TEST_MODE:
        return
    now = int(time.time())
    expired = db_exec(
        "SELECT * FROM users WHERE sub_until <= ? AND COALESCE(expired_notified, 0) = 0 AND chat_id != ?",
        (now, ADMIN_CHAT_ID), fetch="all")
    for u in expired:
        update_user_field(u["chat_id"], "expired_notified", 1)
        tg_send(u["chat_id"],
                f"⏰ <b>Ваш пробный или оплаченный период завершён.</b>\n\n"
                f"Лотов получено: <b>{u.get('deals_received', 0)}</b>.\n"
                f"Продлите подписку ({SUB_PRICE_TEXT}), чтобы продолжать получать выгодные ноутбуки раньше конкурентов:",
                build_payment_menu(u["chat_id"]))


# =====================================================================
# 3. CSV-ЖУРНАЛ И СТАТИСТИКА
# =====================================================================

CSV_HEADER = [
    "Найдено", "Город", "Категория", "Тип", "Модель", "Конфигурация", "Нюансы",
    "Цена", "Рынок", "Предложить", "Прибыль", "ROI %", "Кому отправлено",
    "Ссылка", "Заголовок",
]


def log_deal_csv(d, delivered_to):
    profit = d["direct_profit"] if d["deal_type"] == "BUY_NOW" else d["torg_profit"]
    row = [
        datetime.fromtimestamp(d["created_ts"]).strftime("%Y-%m-%d %H:%M"),
        "Москва", d["category"],
        "Купить сразу" if d["deal_type"] == "BUY_NOW" else "Под торг",
        d["hardware_title"], d["specs_badge"], d["condition_note"],
        d["price"], d["market_price"], d["target_offer"], profit, d["roi_pct"],
        ", ".join(str(x) for x in delivered_to) or "никому",
        d["url"], d["title"],
    ]
    with CSV_LOCK:
        new_file = not os.path.exists(DEALS_CSV)
        with open(DEALS_CSV, "a", newline="", encoding="utf-8-sig") as f:
            w = csv.writer(f, delimiter=";")
            if new_file:
                w.writerow(CSV_HEADER)
            w.writerow(row)


def deals_stats():
    day_ago = int(time.time()) - 86400
    rows = db_exec("SELECT deal_type, COUNT(*) AS n FROM cached_deals WHERE created_ts > ? GROUP BY deal_type",
                   (day_ago,), fetch="all")
    by_type = {r["deal_type"]: r["n"] for r in rows}
    total = (db_exec("SELECT COUNT(*) AS n FROM cached_deals", fetch="one") or {}).get("n", 0)
    return by_type.get("BUY_NOW", 0), by_type.get("TORG", 0), total


# =====================================================================
# 4. ИНТЕРФЕЙС КЛИЕНТА И МЕНЮ ПРОДАЖ
# =====================================================================

def format_duration_since(ts):
    if not ts:
        return "только что"
    diff = max(0, int(time.time()) - int(ts))
    d, h, m = diff // 86400, (diff % 86400) // 3600, (diff % 3600) // 60
    if d:
        return f"{d} дн. {h} ч."
    if h:
        return f"{h} ч. {m} мин."
    return f"{m} мин."


def format_sub_status(user):
    if is_admin(user["chat_id"]):
        return "👑 Владелец сервиса"
    if TEST_MODE:
        return "🧪 Тестер (бесплатно)" if user.get("is_tester") else "⏳ Ожидает одобрения"
    left = int(user.get("sub_until") or 0) - int(time.time())
    paid = int(user.get("is_paid") or 0) == 1
    if left <= 0:
        return "🔴 Подписка истекла" if paid else "🔴 Пробный период истёк"
    d, h, m = left // 86400, (left % 86400) // 3600, (left % 3600) // 60
    return f"💎 Оплачена ({d} дн. {h} ч.)" if paid else f"🎁 Пробный доступ ({h} ч. {m} мин.)"


MODE_LABELS = {"BOTH": "🔥 Оба потока", "BUY_NOW": "🟢 Только «купить сразу»", "TORG": "🟡 Только «под торг»"}


def build_user_main_menu(user):
    kb = [
        [{"text": "🟢 Свежие «купить сразу»", "callback_data": "get_BUY_NOW"},
         {"text": "🟡 Свежие «под торг»", "callback_data": "get_TORG"}],
        [{"text": "💻 Категории ноутбуков", "callback_data": "menu_cats"},
         {"text": "⚙️ Бюджет и мин. маржа", "callback_data": "menu_budget"}],
        [{"text": f"🎯 {MODE_LABELS.get(user['deal_mode'], MODE_LABELS['BOTH'])}", "callback_data": "toggle_mode"},
         {"text": "⏸ Пауза" if user["is_active"] else "▶️ Включить", "callback_data": "toggle_active"}],
        [{"text": f"💳 Подписка ({SUB_PRICE_TEXT})", "callback_data": "menu_sub"},
         {"text": f"🎁 +{REFERRAL_BONUS_DAYS} дн. за друга", "callback_data": "menu_ref"}],
    ]
    if is_admin(user["chat_id"]):
        kb.append([{"text": "👑 Панель управления бизнесом (Админка)", "callback_data": "admin_ALL"}])
    return {"inline_keyboard": kb}


def build_payment_menu(chat_id):
    kb = []
    if PAYMENT_LINK:
        kb.append([{"text": f"💸 Оплатить подписку ({SUB_PRICE_TEXT})", "url": PAYMENT_LINK}])
    kb.append([{"text": f"✅ Я оплатил {SUB_PRICE_RUB} ₽", "callback_data": "claim_paid"}])
    if ADMIN_USERNAME:
        kb.append([{"text": f"💬 Поддержка @{ADMIN_USERNAME}", "url": f"https://t.me/{ADMIN_USERNAME}"}])
    kb.append([{"text": "⬅️ В личный кабинет", "callback_data": "main_menu"}])
    return {"inline_keyboard": kb}


def build_budget_menu(user):
    b, p = int(user.get("max_budget") or 150000), int(user.get("min_profit") or 5000)

    def mark(cond):
        return "✅ " if cond else ""

    return {"inline_keyboard": [
        [{"text": f"{mark(b == 40000)}Бюджет до 40 000 ₽", "callback_data": "setb_40000"},
         {"text": f"{mark(b == 65000)}До 65 000 ₽", "callback_data": "setb_65000"}],
        [{"text": f"{mark(b == 95000)}До 95 000 ₽", "callback_data": "setb_95000"},
         {"text": f"{mark(b >= 150000)}До 150 000 ₽", "callback_data": "setb_150000"}],
        [{"text": f"{mark(p == 5000)}Маржа от 5 000 ₽", "callback_data": "setp_5000"},
         {"text": f"{mark(p == 7000)}от 7 000 ₽", "callback_data": "setp_7000"},
         {"text": f"{mark(p == 10000)}от 10 000 ₽", "callback_data": "setp_10000"}],
        [{"text": "💾 Сохранить и вернуться", "callback_data": "main_menu"}],
    ]}


def build_categories_menu(user):
    selected = set(user_cats(user))
    buttons = [[{"text": f"{'✅' if k in selected else '⬜️'} {label}", "callback_data": f"cat_{k}"}]
               for k, label in CATEGORIES.items()]
    buttons.append([{"text": "💾 Сохранить и вернуться", "callback_data": "main_menu"}])
    return {"inline_keyboard": buttons}


def build_user_status_text(user):
    cats = [CATEGORIES[c] for c in user_cats(user)]
    cats_block = "\n".join(cats) if cats else "не выбраны"
    return (
        "💎 <b>Avito Laptop Sniper PRO — Личный кабинет</b>\n\n"
        f"🔑 <b>Ваш ID:</b> <code>{user['chat_id']}</code>\n"
        f"💳 <b>Доступ:</b> {format_sub_status(user)}\n"
        f"📦 <b>Получено сделок:</b> {user.get('deals_received') or 0}\n"
        f"📍 <b>Регион:</b> Москва (только частники + проверка ТТХ внутри карточки)\n"
        f"💰 <b>Фильтр:</b> бюджет до {fmt(user.get('max_budget') or 150000)} ₽ | "
        f"маржа от {fmt(user.get('min_profit') or 5000)} ₽\n"
        f"📂 <b>Ваши категории:</b>\n{cats_block}\n\n"
        "🟢 <b>Купить сразу</b> — цена уже ниже рынка.\n"
        "🟡 <b>Под торг</b> — выгодно при реальной скидке 2 000–8 000 ₽ (готовые шаблоны сообщений внутри)."
    )


def send_main(chat_id, user):
    tg_send(chat_id, build_user_status_text(user), build_user_main_menu(user))


# =====================================================================
# 5. КОММЕРЧЕСКАЯ АДМИН-ПАНЕЛЬ И КАРТОЧКИ СДЕЛОК
# =====================================================================

def user_label(u):
    uname = f"@{u['username']}" if u.get("username") else "без ника"
    return f"<b>{esc(u.get('first_name') or 'Клиент')}</b> ({esc(uname)}) <code>{u['chat_id']}</code>"


def send_admin_panel(filter_type="ALL"):
    now = int(time.time())
    clients = [u for u in db_exec("SELECT * FROM users ORDER BY created_at DESC", fetch="all")
               if not is_admin(u["chat_id"])]
    buy, torg, total = deals_stats()
    paid = [u for u in clients if int(u.get("is_paid") or 0) == 1 and int(u.get("sub_until") or 0) > now]
    trial = [u for u in clients if int(u.get("is_paid") or 0) == 0 and int(u.get("sub_until") or 0) > now]
    expired = [u for u in clients if int(u.get("sub_until") or 0) <= now]
    revenue = sum(int(u.get("total_paid_rub") or 0) for u in clients)

    mode_str = "🧪 ЗАКРЫТЫЙ ТЕСТ (по одобрению)" if TEST_MODE else f"💳 ПРОДАЖА ПОДПИСОК ({SUB_PRICE_TEXT})"
    excl_str = "🔒 В одни руки (Эксклюзив)" if EXCLUSIVE_DELIVERY else "📢 Всем подписчикам"

    lines = [
        "👑 <b>ПАНЕЛЬ УПРАВЛЕНИЯ БИЗНЕСОМ (v20.0 SaaS)</b>\n",
        f"⚙️ <b>Режим работы:</b> {mode_str}",
        f"📬 <b>Раздача лотов:</b> {excl_str}",
        f"💵 <b>Выручка всего:</b> <b>{fmt(revenue)} ₽</b> (активных подписок: {len(paid)})",
        f"👥 <b>Клиентов:</b> {len(clients)} (пробный: {len(trial)}, истёк: {len(expired)})",
        f"📈 <b>Находок за 24ч:</b> <b>{buy}</b> «сразу» + <b>{torg}</b> «под торг» (всего: {total})\n",
    ]

    shown = paid if filter_type == "PAID" else (trial if filter_type == "TRIAL" else clients)
    lines.append(f"<b>Список клиентов ({len(shown)}):</b>")
    for u in shown[:12]:
        lines.append(f"• {user_label(u)} — {format_sub_status(u)} (лотов: {u.get('deals_received') or 0})")

    lines.append(
        "\n💡 <b>Быстрые команды:</b>\n"
        "• <code>/sub ID 30</code> — выдать подписку на 30 дн.\n"
        "• <code>/trial ID 5</code> — дать тест на 5 часов\n"
        "• <code>/broadcast Текст</code> — рассылка всем клиентам\n"
        "• <code>/export</code> — скачать CSV-таблицу всех сделок"
    )

    kb = [
        [{"text": f"🔄 Режим: {'Включить ПРОДАЖИ 💳' if TEST_MODE else 'Включить ТЕСТ 🧪'}",
          "callback_data": "adm_toggle_mode"}],
        [{"text": f"🔀 Раздача: {'Включить ВСЕМ 📢' if EXCLUSIVE_DELIVERY else 'Включить ЭКСКЛЮЗИВ 🔒'}",
          "callback_data": "adm_toggle_excl"}],
        [{"text": f"📋 Все ({len(clients)})", "callback_data": "admin_ALL"},
         {"text": f"💎 Оплатили ({len(paid)})", "callback_data": "admin_PAID"},
         {"text": f"🎁 Пробный ({len(trial)})", "callback_data": "admin_TRIAL"}],
    ]
    if TEST_MODE:
        waiting = [u for u in clients if not u.get("is_tester")]
        for u in waiting[:4]:
            kb.append([{"text": f"✅ Одобрить тестера: {u.get('first_name') or u['chat_id']}",
                        "callback_data": f"adm_tester_{u['chat_id']}"}])
    kb.append([{"text": "📄 Выгрузить CSV-базу сделок", "callback_data": "admin_export"}])
    kb.append([{"text": "⬅️ Назад в кабинет", "callback_data": "main_menu"}])
    tg_send(ADMIN_CHAT_ID, "\n".join(lines), {"inline_keyboard": kb})


def send_export():
    if not os.path.exists(DEALS_CSV):
        tg_send(ADMIN_CHAT_ID, "Пока нет ни одной находки — таблица пустая.")
        return
    with CSV_LOCK:
        with open(DEALS_CSV, "rb") as f:
            content = f.read()
    name = f"deals_{datetime.now().strftime('%Y-%m-%d_%H%M')}.csv"
    tg_call("sendDocument", {"chat_id": ADMIN_CHAT_ID, "caption": "📊 Полная CSV-база найденных сделок."},
            files={"document": (name, io.BytesIO(content), "text/csv")}, timeout=60)


def deal_card_text(d):
    discount = max(0, d["price"] - d["target_offer"])
    if d["deal_type"] == "BUY_NOW":
        badge = "🟢 <b>КУПИТЬ СРАЗУ — ЦЕНА НИЖЕ РЫНКА</b>"
        profit = d["direct_profit"]
        advice = (f"⚡ Уже на <b>{fmt(profit)} ₽</b> выгоднее рынка! "
                  f"Можно выкупать сразу или попросить символическую скидку {fmt(discount)} ₽ (до {fmt(d['target_offer'])} ₽).")
    else:
        badge = "🟡 <b>ПОД РЕАЛЬНЫЙ ТОРГ</b>"
        profit = d["torg_profit"]
        advice = (f"🔨 Предложите <b>{fmt(d['target_offer'])} ₽</b> (реальная скидка <b>−{fmt(discount)} ₽</b>) "
                  f"→ чистая маржа <b>+{fmt(profit)} ₽</b>.")
    cond = f"⚠️ <b>Нюансы:</b> <i>{esc(d['condition_note'])}</i>\n" if d.get("condition_note") else ""
    return (
        f"{badge}\n"
        f"📍 Москва | {esc(d['views_badge'])}\n"
        f"💻 <b>{esc(d['hardware_title'])}</b>\n"
        f"⚙️ ТТХ: <b>{esc(d['specs_badge'])}</b>\n"
        f"📌 {esc(d['title'])}\n{cond}\n"
        f"💰 Цена продавца: <b>{fmt(d['price'])} ₽</b>\n"
        f"📊 Рыночная оценка: <b>{fmt(d['market_price'])} ₽</b>\n"
        f"💵 Чистая прибыль: <b>+{fmt(profit)} ₽ (ROI +{d['roi_pct']}%)</b>\n\n"
        f"{advice}\n\n"
        f"📋 <b>Шаблон 1 (быстрый выкуп — нажми, чтобы скопировать):</b>\n<code>{esc(d['msg_soft'])}</code>\n\n"
        f"🔧 <b>Шаблон 2 (аргументированный торг):</b>\n<code>{esc(d['msg_hard'])}</code>"
    )


def send_deal_card(chat_id, d):
    res = tg_send(chat_id, deal_card_text(d), {"inline_keyboard": [
        [{"text": f"👉 Открыть объявление на Авито ({fmt(d['price'])} ₽)", "url": d["url"]}]]})
    if tg_ok(res):
        db_exec("UPDATE users SET deals_received = COALESCE(deals_received, 0) + 1, last_deal_at = ? "
                "WHERE chat_id = ?", (int(time.time()), chat_id))
        return True
    return False


def send_recent_deals(user, deal_type):
    if not has_access(user):
        if TEST_MODE:
            tg_send(user["chat_id"], "🧪 Доступ ожидает подтверждения администратором.")
        else:
            tg_send(user["chat_id"], f"🔒 <b>Срок доступа истёк.</b>\n\n{payment_instructions_text(user['chat_id'])}",
                    build_payment_menu(user["chat_id"]))
        return

    cats = user_cats(user)
    params = ["moskva", deal_type, int(user.get("max_budget") or 150000)]
    sql = "SELECT * FROM cached_deals WHERE city_slug = ? AND deal_type = ? AND price <= ? ORDER BY id DESC LIMIT 20"
    min_p = int(user.get("min_profit") or 5000)
    rows = [r for r in db_exec(sql, tuple(params), fetch="all")
            if r["category"] in cats and (r["direct_profit"] if r["deal_type"] == "BUY_NOW" else r["torg_profit"]) >= min_p]

    if not rows:
        tg_send(user["chat_id"], "⚡ Подходящих свежих лотов в кэше пока нет — новые прилетят автоматически!",
                build_user_main_menu(user))
        return
    for d in rows[:5]:
        tg_send(user["chat_id"], deal_card_text(d), {"inline_keyboard": [
            [{"text": f"👉 Открыть на Авито ({fmt(d['price'])} ₽)", "url": d["url"]}]]})
        time.sleep(0.3)


# =====================================================================
# 6. ОБРАБОТКА СООБЩЕНИЙ, ОПЛАТ И КНОПОК
# =====================================================================

def set_tester(target_id, value):
    if not get_user(target_id):
        return
    update_user_field(target_id, "is_tester", 1 if value else 0)
    if value:
        tg_send(ADMIN_CHAT_ID, f"✅ Пользователь <code>{target_id}</code> одобрен.")
        target = get_user(target_id)
        tg_send(target_id, "🎉 Вам открыт доступ! Выгодные ноутбуки по Москве будут приходить сюда.")
        send_main(target_id, target)


def approve_payment(target_id, days=30):
    new_until, rewarded = activate_paid_subscription(target_id, days=days)
    if new_until is None:
        tg_send(ADMIN_CHAT_ID, f"Пользователь <code>{target_id}</code> не найден.")
        return
    tg_send(ADMIN_CHAT_ID, f"✅ Подписка для <code>{target_id}</code> активирована на {days} дн. (+{SUB_PRICE_RUB} ₽).")
    tg_send(target_id, f"🎉 <b>Оплата подтверждена! Доступ открыт на {days} дней.</b>\nУдачной охоты за сделками!")
    if rewarded:
        tg_send(rewarded, f"🎁 Ваш друг оплатил подписку по вашей ссылке — вам начислено <b>+{REFERRAL_BONUS_DAYS} дней</b> бесплатного доступа!")


def handle_admin_command(text):
    parts = text.split()
    cmd = parts[0].split("@")[0].lower() if parts else ""
    arg_id = int(parts[1]) if len(parts) >= 2 and parts[1].lstrip("-").isdigit() else None
    if cmd == "/tester" and arg_id:
        set_tester(arg_id, True)
    elif cmd == "/untester" and arg_id:
        set_tester(arg_id, False)
    elif cmd == "/sub" and arg_id:
        days = int(parts[2]) if len(parts) >= 3 and parts[2].isdigit() else 30
        approve_payment(arg_id, days)
    elif cmd == "/trial" and arg_id:
        hours = int(parts[2]) if len(parts) >= 3 and parts[2].isdigit() else 5
        update_user_field(arg_id, "sub_until", int(time.time()) + hours * 3600)
        update_user_field(arg_id, "expired_notified", 0)
        tg_send(ADMIN_CHAT_ID, f"⏳ Начислено +{hours} ч. теста для <code>{arg_id}</code>.")
        tg_send(arg_id, f"🎁 Вам начислено <b>+{hours} ч.</b> пробного доступа!")
    elif cmd == "/export":
        send_export()
    elif cmd == "/stats":
        buy, torg, total = deals_stats()
        tg_send(ADMIN_CHAT_ID, f"📈 За 24 ч: <b>{buy}</b> «купить сразу», <b>{torg}</b> «под торг» (всего: {total}).")
    elif cmd == "/broadcast" and len(text.split(maxsplit=1)) == 2:
        body = esc(text.split(maxsplit=1)[1])
        sent = 0
        for u in db_exec("SELECT * FROM users", fetch="all"):
            if not is_admin(u["chat_id"]) and tg_ok(tg_send(u["chat_id"], f"📢 <b>Уведомление сервиса:</b>\n\n{body}")):
                sent += 1
            time.sleep(0.15)
        tg_send(ADMIN_CHAT_ID, f"✅ Рассылка доставлена: <b>{sent}</b> чел.")
    else:
        return False
    return True


def handle_message(msg):
    chat_id = msg["chat"]["id"]
    if msg["chat"].get("type") != "private":
        return
    frm = msg.get("from", {})
    text = (msg.get("text") or "").strip()

    referrer_id = 0
    m = re.match(r"^/start ref_(\d+)$", text)
    if m:
        referrer_id = int(m.group(1))

    user, is_new = get_or_create_user(chat_id, frm.get("username", ""), frm.get("first_name", ""), referrer_id)
    if is_new and not is_admin(chat_id):
        if TEST_MODE:
            tg_send(ADMIN_CHAT_ID, f"🔔 Новая заявка в тестеры: {user_label(user)}",
                    {"inline_keyboard": [[{"text": "✅ Одобрить доступ", "callback_data": f"adm_tester_{user['chat_id']}"}]]})
        else:
            tg_send(ADMIN_CHAT_ID, f"🔔 Новый клиент: {user_label(user)} — выдан пробный доступ на {FREE_TRIAL_HOURS} ч.")

    if is_admin(chat_id) and text.startswith("/") and handle_admin_command(text):
        return

    if TEST_MODE and not has_access(user):
        tg_send(chat_id, f"🧪 Сервис в режиме закрытого доступа.\nВаш ID: <code>{chat_id}</code> — заявка отправлена администратору.")
        return
    send_main(chat_id, user)


def handle_callback(cb):
    global TEST_MODE, EXCLUSIVE_DELIVERY
    tg_call("answerCallbackQuery", {"callback_query_id": cb["id"]})
    msg = cb.get("message") or {}
    chat_id = msg.get("chat", {}).get("id")
    if chat_id is None:
        return
    data = cb.get("data", "")
    frm = cb.get("from", {})
    user, _ = get_or_create_user(chat_id, frm.get("username", ""), frm.get("first_name", ""))
    admin = is_admin(chat_id)

    if admin and data == "adm_toggle_mode":
        TEST_MODE = not TEST_MODE
        set_setting("TEST_MODE", "1" if TEST_MODE else "0")
        send_admin_panel("ALL")
        return
    if admin and data == "adm_toggle_excl":
        EXCLUSIVE_DELIVERY = not EXCLUSIVE_DELIVERY
        set_setting("EXCLUSIVE_DELIVERY", "1" if EXCLUSIVE_DELIVERY else "0")
        send_admin_panel("ALL")
        return
    if admin and data.startswith("adm_tester_"):
        set_tester(int(data[len("adm_tester_"):]), True)
        return
    if admin and data.startswith("adm_approve_"):
        approve_payment(int(data[len("adm_approve_"):]))
        return
    if admin and data.startswith("adm_reject_"):
        target = int(data[len("adm_reject_"):])
        tg_send(ADMIN_CHAT_ID, f"❌ Заявка <code>{target}</code> отклонена.")
        tg_send(target, "⚠️ <b>Платёж пока не найден.</b> Пожалуйста, проверьте перевод или напишите в поддержку.")
        return
    if admin and data == "admin_export":
        send_export()
        return
    if admin and data.startswith("admin_"):
        send_admin_panel(data[len("admin_"):])
        return

    if data == "main_menu":
        send_main(chat_id, user)
    elif data == "menu_sub":
        tg_send(chat_id,
                f"💳 <b>Управление подпиской</b>\n\n"
                f"Статус: <b>{format_sub_status(user)}</b>\n\n"
                f"{payment_instructions_text(chat_id)}",
                build_payment_menu(chat_id))
    elif data == "claim_paid":
        tg_send(chat_id, "⏳ <b>Заявка на проверку оплаты отправлена!</b>\nКак только администратор подтвердит перевод, вам придёт уведомление.")
        tg_send(ADMIN_CHAT_ID,
                f"💰 <b>НОВАЯ ЗАЯВКА НА ОПЛАТУ ({SUB_PRICE_TEXT})!</b>\n\n"
                f"Клиент: {user_label(user)}\n"
                f"Получил лотов: {user.get('deals_received') or 0}",
                {"inline_keyboard": [
                    [{"text": "✅ Подтвердить (+30 дней)", "callback_data": f"adm_approve_{chat_id}"}],
                    [{"text": "❌ Платёж не пришёл", "callback_data": f"adm_reject_{chat_id}"}]]})
    elif data == "menu_ref":
        bot_name = BOT_INFO.get("username", "")
        tg_send(chat_id,
                f"🎁 <b>Партнёрская программа</b>\n\n"
                f"Пригласите коллегу по вашей персональной ссылке. Когда он оплатит подписку, вам автоматически начислится <b>+{REFERRAL_BONUS_DAYS} дней</b> бесплатного доступа!\n\n"
                f"Оплативших по вашей ссылке: <b>{user.get('referrals_count') or 0}</b>\n"
                f"Ваша ссылка:\n<code>https://t.me/{esc(bot_name)}?start=ref_{chat_id}</code>",
                build_user_main_menu(user))
    elif data == "menu_cats":
        tg_send(chat_id, "💻 <b>Выберите категории ноутбуков:</b>", build_categories_menu(user))
    elif data.startswith("cat_"):
        key = data[len("cat_"):]
        if key in CATEGORIES:
            current = set(user_cats(user))
            if key in current and len(current) > 1:
                current.remove(key)
            else:
                current.add(key)
            update_user_field(chat_id, "categories", ",".join(sorted(current)))
            tg_call("editMessageReplyMarkup", {"chat_id": chat_id, "message_id": msg["message_id"],
                                               "reply_markup": build_categories_menu(get_user(chat_id))})
    elif data == "menu_budget":
        tg_send(chat_id, "⚙️ <b>Настройка максимального бюджета и минимальной прибыли:</b>", build_budget_menu(user))
    elif data.startswith("setb_") or data.startswith("setp_"):
        val = data[5:]
        if val.isdigit():
            update_user_field(chat_id, "max_budget" if data.startswith("setb_") else "min_profit", int(val))
            tg_call("editMessageReplyMarkup", {"chat_id": chat_id, "message_id": msg["message_id"],
                                               "reply_markup": build_budget_menu(get_user(chat_id))})
    elif data == "toggle_mode":
        order = ["BOTH", "BUY_NOW", "TORG"]
        cur = user["deal_mode"] if user["deal_mode"] in order else "BOTH"
        update_user_field(chat_id, "deal_mode", order[(order.index(cur) + 1) % 3])
        send_main(chat_id, get_user(chat_id))
    elif data == "toggle_active":
        update_user_field(chat_id, "is_active", 0 if user["is_active"] else 1)
        send_main(chat_id, get_user(chat_id))
    elif data in ("get_BUY_NOW", "get_TORG"):
        send_recent_deals(user, data[len("get_"):])


BOT_INFO = {}


def telegram_bot_worker():
    offset = 0
    tg_send(ADMIN_CHAT_ID,
            "💎 <b>Avito Sniper v20.0 (Commercial SaaS Edition) запущен!</b>\n"
            "✅ Алгоритм «Живой покупатель» активен: бот открывает карточки, считывает полную таблицу характеристик и не триггерит баны за пустой F5.\n"
            "✅ Управление продажами подписок доступно прямо в Админ-панели.")
    admin_user, _ = get_or_create_user(ADMIN_CHAT_ID, ADMIN_USERNAME, "Администратор")
    send_main(ADMIN_CHAT_ID, admin_user)

    last_exp_check = 0
    while True:
        try:
            if time.time() - last_exp_check > 60:
                check_and_notify_expired()
                last_exp_check = time.time()

            resp = tg_call("getUpdates", {"offset": offset, "timeout": 25,
                                          "allowed_updates": ["message", "callback_query"]}, timeout=35)
            if not resp or not resp.get("ok"):
                time.sleep(5)
                continue
            for upd in resp.get("result", []):
                offset = upd["update_id"] + 1
                try:
                    if "message" in upd:
                        handle_message(upd["message"])
                    elif "callback_query" in upd:
                        handle_callback(upd["callback_query"])
                except Exception:
                    traceback.print_exc()
        except Exception:
            time.sleep(3)


# =====================================================================
# 7. ТОЧНЫЙ ОЦЕНЩИК С ЧТЕНИЕМ ТАБЛИЦЫ ХАРАКТЕРИСТИК ВНУТРИ КАРТОЧКИ
# =====================================================================

FATAL_DEFECT_WORDS = [
    "коробка от", "пустая коробка", "чехол для", "сумка для", "наклейки",
    "зарядка для", "блок питания", "кулер для", "клавиатура для ноутбука",
    "матрица для", "петли для", "шлейф", "на разбор", "разбор ноутбука", "на запчасти",
    "не включается", "труп", "залит", "без претензий", "аренда", "прокат",
    "скупка", "выкуп", "куплю ноутбук", "куплю макбук", "куплю macbook",
    "запчасти", "разбит экран", "разбита матрица", "полосы на экране",
    "отвал чипа", "артефакты", "сгорела плата", "требует ремонта", "на донора",
    "icloud заблокирован", "заблокирован icloud", "залочен", "mdm", "под пароль",
    "внешняя видеокарта", "egpu", "без видеокарты", "не работает видеокарта",
    "под восстановление", "нет изображения", "не заряжается", "выключается сам", "обмен на бмв",
]

MINOR_NUANCES = [
    ("не держит заряд", "Слабый АКБ", "износа аккумулятора"),
    ("работает от сети", "АКБ под замену", "необходимости замены аккумулятора"),
    ("потерт", "Потёртости корпуса", "косметических следов использования"),
    ("царапин", "Царапины на корпусе", "царапин по корпусу"),
    ("шумит кулер", "Нужна чистка охлаждения", "обслуживания системы охлаждения"),
    ("греется", "Требует ТО (чистки)", "чистки и замены термопасты"),
    ("засвет", "Засвет на экране", "небольшого засвета на матрице"),
    ("без коробки", "Без коробки", "отсутствия комплектной коробки"),
]

COMMERCIAL_MARKERS = [
    "индивидуальный предприниматель", "ооо «", "ооо \"", "огрнип", "реквизиты организации",
    "наш магазин", "в нашем магазине", "гарантия от магазина", "комиссионный магазин",
    "ломбард", "трейд-ин", "trade-in", "trade in", "в наличии более", "большой выбор",
    "смотрите в профиле", "еще больше ноутбуков", "ещё больше ноутбуков", "подбор ноутбука",
    "работаем без выходных", "рассрочка", "в кредит", "скупка и обмен", "оптом и в розницу",
]

SEO_JUNK_CUT_RE = re.compile(
    r"(теги|тэги|tags|для поиска|поисковые запросы|аналог|лучше чем|мощнее чем|быстрее чем|не уступает)[\s\S]*$",
    re.IGNORECASE,
)

HARDWARE_RULES = [
    # --- APPLE MACBOOK ---
    ("Apple MacBook Pro 14/16 (M1/M2/M3/M4 Max)", "MacBook", [r"\bm[1234]\s?max\b"], 115000),
    ("Apple MacBook Pro 14/16 (M1/M2/M3/M4 Pro)", "MacBook",
     [r"\b(14|16)[\s\"'д]*(macbook\s*pro)?[\s\S]{0,25}\bm[1234]\s?pro\b",
      r"\bm[1234]\s?pro\b[\s\S]{0,25}\b(14|16)\b",
      r"\b(a2442|a2485|a2779|a2780|a2992|a2991)\b"], 92000),
    ("Apple MacBook Air/Pro (чип M4)", "MacBook", [r"\bm4\b"], 86000),
    ("Apple MacBook Air/Pro (чип M3)", "MacBook", [r"\bm3\b"], 74000),
    ("Apple MacBook Air/Pro 13/15 (чип M2)", "MacBook", [r"\bm2\b", r"\ba2681\b", r"\ba2941\b"], 56000),
    ("Apple MacBook Air/Pro 13 (чип M1)", "MacBook", [r"\bm1\b", r"\ba233[78]\b"], 43000),
    ("Apple MacBook (Intel 2018–2020)", "MacBook",
     [r"macbook[\s\S]{0,30}\b20(18|19|20)\b", r"\b(a1932|a2179|a2141|a2251|a2289)\b"], 27500),

    # --- ИГРОВЫЕ НОУТБУКИ ---
    ("Игровой ноутбук (RTX 4080 / 4090)", "Gaming", [r"\brtx\s?40[89]0\b"], 128000),
    ("Игровой ноутбук (RTX 4070 / 3080)", "Gaming", [r"\brtx\s?(4070|3080)\b"], 84000),
    ("Игровой ноутбук (RTX 4060)", "Gaming", [r"\brtx\s?4060\b"], 65000),
    ("Игровой ноутбук (RTX 3070 / 3070 Ti)", "Gaming", [r"\brtx\s?3070\b"], 60000),
    ("Игровой ноутбук (RTX 4050)", "Gaming", [r"\brtx\s?4050\b"], 52000),
    ("Игровой ноутбук (RTX 3060 / RX 6600M)", "Gaming", [r"\brtx\s?3060\b", r"\brx\s?6[67]00m?\b"], 49000),
    ("Игровой ноутбук (RTX 3050 / 3050 Ti / 2060)", "Gaming", [r"\brtx\s?(3050|2060)\b"], 39000),
    ("Игровой ноутбук (GTX 1660 Ti / 1650)", "Gaming", [r"\bgtx\s?16[56]0\b", r"\b1660\s?ti\b", r"\b1650\s?ti\b"], 28500),

    # --- СОВРЕМЕННЫЕ ОФИСНЫЕ И УЛЬТРАБУКИ ---
    ("Современный ноутбук (Core Ultra / Core i7 Gen11-14 / Ryzen 7 5000+)", "Office",
     [r"\bcore\s?ultra\s?[579]\b", r"\bi7[\s-]*(1[1234]\d{2,3})\b", r"\bryzen\s?7\s?[5678]\d{3}\b"], 34000),
    ("Современный ноутбук (Core i5 Gen11-14 / Ryzen 5 5000+)", "Office",
     [r"\bi5[\s-]*(1[1234]\d{2,3})\b", r"\bryzen\s?5\s?[5678]\d{3}\b",
      r"\bmagicbook\s?(1[456]|x1[456])\b", r"\bmatebook\s?d?\s?1[456]\b", r"\bzenbook\b"], 25500),
    ("Ноутбук (Core i5/i7 Gen8-10 / Ryzen 5/7 3000-4000)", "Office",
     [r"\bi[57][\s-]*(8|9|10)\d{2,3}\b", r"\bryzen\s?[57]\s?[34]\d{3}\b",
      r"\bthinkpad\s?(t480|t490|t14|e14|l14|x1)\b"], 19500),
]
_COMPILED_RULES = [(n, c, [re.compile(p) for p in ps], v) for n, c, ps, v in HARDWARE_RULES]

OLD_CPU_RE = re.compile(
    r"\b(celeron|pentium|atom|core\s?2\s?duo|dual\s?core|athlon|sempron|a4-|a6-|a8-|a9-|a10-|a12-|e1-|e2-|fx-|xeon)\b"
    r"|\bi[357][\s-]*([234567]\d{3}[a-z]*)\b"
    r"|\bx550[a-z]*\b"
)
LOW_4GB_RAM_RE = re.compile(r"\b[24]\s?(гб|gb)\s?(озу|ram|оператив)|\bоперативная память:\s*[24]\s*гб|\b[24]\s?/\s?(128|256|320|500|512)\b")
MAC_13_OR_BASE_RE = re.compile(r"\b(13\.3|13\s?дюйм|a2338|a2337|a2681|8\s?/\s?256|оперативная память:\s*8\s*гб)\b")
PREMIUM_GAMING_RE = re.compile(r"\b(legion|rog\s?strix|zephyrus|omen|predator|alienware)\b")
BUDGET_GAMING_RE = re.compile(r"\b(gf63|thin\s?15|katana|cyborg|g5\s?ge|g5\s?gd|irbis|maibenben|thunderobot|machcreator|ardor)\b")
ACCESSORY_RE = re.compile(r"\b(геймпад|джойстик|dualsense|диск|игра|игры|подставка|чехол|аккаунт|коробка|зарядка|матрица|клавиатура|аккумулятор|батарея|петли|корпус|разбор)\b")

NEG_BEFORE = ("без ", "нет ", "не ", "не был ", "не была ", "не было ", "никаких ", "ни одной ", "ни одного ")
NEG_AFTER = ("нет", "отсутству")

RAM_32 = re.compile(r"\b32\s?(гб|gb)\b|\bram\s?32\b|\bоперативная память:\s*32\s*гб|\b32\s?/\s?(512|1000|1024|1\s?tb)\b")
RAM_16 = re.compile(r"\b16\s?(гб|gb)\b|\bram\s?16\b|\bоперативная память:\s*16\s*гб|\b16\s?/\s?(256|512|1000|1024|1\s?tb)\b")
SSD_1TB = re.compile(r"\b1\s?(тб|tb)\b|\b1024\s*гб|\bssd\s?1000\b|/\s?(1000|1024)\b")
SSD_512 = re.compile(r"\b512\s?(гб|gb)\b|\bssd\s?512\b|/\s?512\b")


def mentions(text, phrase, check_after=False):
    start = 0
    while True:
        i = text.find(phrase, start)
        if i < 0:
            return False
        before = text[max(0, i - 15):i]
        after = text[i + len(phrase):i + len(phrase) + 12]
        negated = any(before.endswith(n) for n in NEG_BEFORE)
        if check_after and any(n in after for n in NEG_AFTER):
            negated = True
        if not negated:
            return True
        start = i + 1


def is_fatal(text):
    return any(mentions(text, w) for w in FATAL_DEFECT_WORDS)


def is_commercial(text):
    return any(m in text for m in COMMERCIAL_MARKERS)


def match_rule(text_to_search, allowed_cats):
    for name, cat, patterns, value in _COMPILED_RULES:
        if cat in allowed_cats and any(p.search(text_to_search) for p in patterns):
            if "14/16" in name and MAC_13_OR_BASE_RE.search(text_to_search):
                continue
            return name, cat, value
    return None


def evaluate_item(title, description, params_text, allowed_cats):
    """Оценивает лот с учетом официальной таблицы характеристик Авито (params_text)."""
    title_low = title.lower()
    params_low = (params_text or "").lower()
    clean_desc = SEO_JUNK_CUT_RE.sub("", description or "").lower()
    full_clean = f"{title_low} {params_low} {clean_desc}"

    if ACCESSORY_RE.search(title_low):
        return None
    if OLD_CPU_RE.search(full_clean) or LOW_4GB_RAM_RE.search(full_clean):
        return None
    if is_fatal(full_clean) or is_commercial(full_clean):
        return None

    # 1. Ищем модель в заголовке + официальных параметрах Авито
    rule = match_rule(f"{title_low} {params_low}", allowed_cats)
    # 2. Если продавец не заполнил параметры — проверяем первые 250 символов описания
    if not rule:
        rule = match_rule(f"{title_low} {clean_desc[:250]}", allowed_cats)
    if not rule:
        return None

    name, cat, base = rule

    if cat == "Office":
        if match_rule(f"{title_low} {params_low}", {"Gaming", "MacBook"}) or "macbook" in title_low or "rtx" in title_low:
            return None

    specs, bonus = [], 0
    if "14/16" in name:
        if RAM_32.search(full_clean):
            bonus += 6000
            specs.append("RAM 32GB")
        else:
            specs.append("RAM 16GB+")
        if SSD_1TB.search(full_clean):
            bonus += 3000
            specs.append("SSD 1TB")
    else:
        if RAM_32.search(full_clean):
            bonus += 5000
            specs.append("RAM 32GB")
        elif RAM_16.search(full_clean):
            bonus += 2500
            specs.append("RAM 16GB")
        if SSD_1TB.search(full_clean):
            bonus += 2500
            specs.append("SSD 1TB")
        elif SSD_512.search(full_clean):
            bonus += 1000
            specs.append("SSD 512GB")

    if cat == "Gaming":
        if PREMIUM_GAMING_RE.search(title_low):
            bonus += 4000
            specs.append("Top-серия")
        elif BUDGET_GAMING_RE.search(title_low):
            bonus -= 3500
            specs.append("Бюджет-серия")

    nuances = [(note, arg) for key, note, arg in MINOR_NUANCES if mentions(full_clean, key, check_after=True)]
    market = base + bonus
    if nuances:
        market = int(market * 0.87)

    return {
        "hardware_title": name,
        "category": cat,
        "specs_badge": " • ".join(specs) if specs else "базовая конфигурация",
        "condition_note": ", ".join(n for n, _ in nuances[:3]),
        "nuance_args": [a for _, a in nuances[:2]],
        "market_price": market,
    }


def round500(x):
    return int(round(x / 500.0) * 500)


def calc_realistic_discount(price):
    if price <= 25000:
        return max(1500, min(2500, round500(price * 0.09)))
    elif price <= 45000:
        return max(2000, min(4000, round500(price * 0.09)))
    elif price <= 70000:
        return max(3000, min(5500, round500(price * 0.08)))
    elif price <= 100000:
        return max(4000, min(7000, round500(price * 0.08)))
    else:
        return max(5000, min(8000, round500(price * 0.07)))


def classify_deal(price, hw, min_required_profit=5000):
    market = hw["market_price"]
    if price < int(market * 0.48):
        return None

    direct_profit = market - price
    hard_reason = ("С учётом " + " и ".join(hw["nuance_args"]) + ", ") if hw["nuance_args"] else ""

    if direct_profit >= min_required_profit and price <= int(market * 0.88):
        polite_disc = max(1500, min(3500, round500(price * 0.05)))
        target = max(10000, price - polite_disc)
        torg_profit = market - target
        roi = int(direct_profit / max(price, 1) * 100)
        soft = (f"Здравствуйте! Готов забрать сегодня за вашу цену ({fmt(price)} ₽). "
                f"Могу подъехать в удобное время. Актуально?")
        hard = (f"Здравствуйте! {hard_reason}готов забрать сегодня без долгих проверок за {fmt(target)} ₽ "
                f"наличными или переводом. Договоримся?")
        return "BUY_NOW", target, direct_profit, torg_profit, roi, soft, hard

    if price <= int(market * 0.94):
        max_disc = calc_realistic_discount(price)
        target = max(10000, price - max_disc)
        torg_profit = market - target
        roi = int(torg_profit / max(target, 1) * 100)

        if torg_profit >= min_required_profit and roi >= 11:
            soft = (f"Здравствуйте! Если актуально и хочется продать сегодня без суеты — "
                    f"готов подъехать и забрать за {fmt(target)} ₽.")
            hard = (f"Здравствуйте! Ищу ноутбук для себя. {hard_reason}готов предложить {fmt(target)} ₽ "
                    f"и забрать сегодня в удобное вам время. Устроит?")
            return "TORG", target, direct_profit, torg_profit, roi, soft, hard

    return None


def normalize_seller_url(href):
    if not href:
        return None
    clean = href.split("?")[0].strip().rstrip("/")
    m = re.search(r"/(user|brands)/[^/]+", clean)
    return m.group(0).lower() if m else clean.lower()


# =====================================================================
# 8. ПАРСИНГ КАТАЛОГА И ЧТЕНИЕ ВНУТРЕННЕЙ КАРТОЧКИ (HUMAN CLICK-THROUGH)
# =====================================================================

TOO_OLD_DATE_RE = re.compile(
    r"(\b([2-9]|[12]\d)\s*(дня|дней)\b|\bнедел|\bмесяц|\bгод)",
    re.IGNORECASE,
)
REVIEWS_COUNT_RE = re.compile(r"(\d[\d\s]*)\s*отзыв", re.IGNORECASE)


def is_allowed_date(date_str):
    if not date_str:
        return True
    return not bool(TOO_OLD_DATE_RE.search(date_str.strip().lower()))


def has_too_many_reviews(card_text):
    m = REVIEWS_COUNT_RE.search(card_text)
    if not m:
        return False
    raw_num = m.group(1).replace(" ", "").replace("\xa0", "")
    return raw_num.isdigit() and int(raw_num) > MAX_SELLER_REVIEWS


def check_seen_or_price_drop(city_slug, item_id, current_price):
    row = db_exec("SELECT last_price FROM seen_items WHERE city_slug = ? AND item_id = ?",
                  (city_slug, item_id), fetch="one")
    if not row:
        return False, 0
    old_p = int(row.get("last_price") or 0)
    if old_p > 0 and current_price > 0 and (old_p - current_price) >= 2000:
        return False, old_p
    return True, old_p


def mark_seen(city_slug, item_id, price=0):
    db_exec("INSERT OR REPLACE INTO seen_items (city_slug, item_id, created_at, last_price) VALUES (?, ?, ?, ?)",
            (city_slug, item_id, int(time.time()), int(price or 0)))


def seller_recent(city_slug, seller_key):
    cutoff = int(time.time()) - SELLER_DEDUP_DAYS * 86400
    return db_exec("SELECT 1 AS x FROM seen_sellers WHERE city_slug = ? AND seller_key = ? AND created_at > ?",
                   (city_slug, seller_key, cutoff), fetch="one") is not None


def parse_feed_items(page_html, city_slug):
    soup = BeautifulSoup(page_html, "html.parser")
    items = soup.find_all("div", {"data-marker": "item"})
    candidates = []
    skipped_old = 0
    skipped_reseller = 0

    for item in items:
        item_id = item.get("data-item-id")
        if not item_id:
            continue

        title_link = item.find("a", {"data-marker": "item-title"})
        if not title_link:
            continue
        title = title_link.get_text(" ", strip=True)
        href = title_link.get("href", "")
        link = f"https://www.avito.ru{href}" if href.startswith("/") else href

        price_meta = item.find("meta", {"itemprop": "price"})
        content = price_meta.get("content", "") if price_meta else ""
        price = int(content) if content.isdigit() else 0

        already_seen, old_price = check_seen_or_price_drop(city_slug, item_id, price)
        if already_seen:
            continue

        date_el = item.find(attrs={"data-marker": "item-date"})
        date_str = date_el.get_text(" ", strip=True) if date_el else "свежее"

        if old_price == 0 and not is_allowed_date(date_str):
            skipped_old += 1
            mark_seen(city_slug, item_id, price)
            continue

        card_text = item.get_text(" ", strip=True)
        desc_meta = item.find("meta", {"itemprop": "description"})
        description = desc_meta.get("content", "").strip() if desc_meta else ""
        full_lower = f"{title} {description} {card_text}".lower()

        seller_a = item.find("a", href=re.compile(r"/(user|brands)/"))
        seller_href = seller_a.get("href", "") if seller_a else ""

        if ("/brands/" in seller_href or has_too_many_reviews(card_text) or is_commercial(full_lower)):
            skipped_reseller += 1
            mark_seen(city_slug, item_id, price)
            continue

        if price < MIN_ALLOWED_PRICE or price > MAX_ALLOWED_PRICE or is_fatal(full_lower) or OLD_CPU_RE.search(full_lower):
            mark_seen(city_slug, item_id, price)
            continue

        seller_key = normalize_seller_url(seller_href) or f"seller_{item_id}"
        if old_price == 0 and seller_recent(city_slug, seller_key):
            continue

        candidates.append({
            "item_id": item_id,
            "title": title,
            "price": price,
            "old_price": old_price,
            "description": f"{description} {card_text}",
            "params_text": "",
            "url": link,
            "seller_key": seller_key,
            "date_str": date_str,
        })
    return len(items), candidates, skipped_old, skipped_reseller


def inspect_item_page_like_human(page, candidate):
    """Заходит внутрь карточки объявления, как живой покупатель:
    1) Дает антифроду Qrator сигнал реального просмотра объявления (снимает риск бана за F5).
    2) Вытаскивает полную таблицу характеристик (Процессор, ОЗУ, SSD, Видеокарта) и полный текст описания!
    """
    try:
        page.goto(candidate["url"], wait_until="domcontentloaded", timeout=25000)
        time.sleep(random.uniform(1.4, 2.5))
        page.mouse.wheel(0, random.randint(250, 500))
        time.sleep(random.uniform(0.6, 1.2))

        soup = BeautifulSoup(page.content(), "html.parser")
        params_el = soup.find(attrs={"data-marker": "item-view/item-params"})
        desc_el = soup.find(attrs={"data-marker": "item-view/item-description"})

        if params_el:
            candidate["params_text"] = params_el.get_text(" ", strip=True)
        if desc_el:
            candidate["description"] = desc_el.get_text(" ", strip=True)
        return True
    except Exception:
        return False


def deal_matches(user, deal):
    if is_admin(user["chat_id"]):
        return True
    profit = deal["direct_profit"] if deal["deal_type"] == "BUY_NOW" else deal["torg_profit"]
    return (deal["category"] in user_cats(user)
            and deal["price"] <= int(user.get("max_budget") or 150000)
            and profit >= int(user.get("min_profit") or 5000)
            and user["deal_mode"] in ("BOTH", deal["deal_type"]))


def pick_recipients(deal):
    matching = [u for u in get_active_recipients() if deal_matches(u, deal)]
    admin_list = [u for u in matching if is_admin(u["chat_id"])]
    if not admin_list and ADMIN_CHAT_ID:
        adm_user, _ = get_or_create_user(ADMIN_CHAT_ID, ADMIN_USERNAME, "Администратор")
        admin_list = [adm_user]
    clients = [u for u in matching if not is_admin(u["chat_id"])]
    if EXCLUSIVE_DELIVERY and clients:
        clients.sort(key=lambda u: int(u.get("last_deal_at") or 0))
        clients = clients[:1]
    return admin_list + clients


def process_candidates_with_human_clicks(page, city_slug, allowed_cats, candidates):
    sent = 0
    deep_checks = 0
    adm = get_user(ADMIN_CHAT_ID)
    min_req_profit = max(5000, int(adm.get("min_profit") or 5000)) if adm else 5000

    for c in candidates:
        # 1. Сначала пробуем оценить по превью из каталога
        hw = evaluate_item(c["title"], c["description"], c["params_text"], allowed_cats)

        # 2. Если в превью обрезаны характеристики ИЛИ лот выглядит перспективно — заходим внутрь карточки как человек!
        if deep_checks < MAX_DEEP_CHECKS_PER_CYCLE:
            deep_checks += 1
            if inspect_item_page_like_human(page, c):
                hw = evaluate_item(c["title"], c["description"], c["params_text"], allowed_cats)

        verdict = classify_deal(c["price"], hw, min_required_profit=min_req_profit) if hw else None
        if not verdict:
            mark_seen(city_slug, c["item_id"], c["price"])
            continue

        deal_type, target, direct_profit, torg_profit, roi, soft, hard = verdict
        if c.get("old_price"):
            views_badge = f"📉 Снизил с {fmt(c['old_price'])} ₽! • 🕒 {c['date_str']}"
        else:
            views_badge = f"🕒 {c['date_str']}"

        deal = {
            "city_slug": "moskva", "category": hw["category"], "deal_type": deal_type,
            "title": c["title"], "hardware_title": hw["hardware_title"], "specs_badge": hw["specs_badge"],
            "condition_note": hw["condition_note"], "price": c["price"], "market_price": hw["market_price"],
            "target_offer": target, "direct_profit": direct_profit, "torg_profit": torg_profit,
            "roi_pct": roi, "views_badge": views_badge, "url": c["url"],
            "msg_soft": soft, "msg_hard": hard, "created_ts": int(time.time()),
        }
        mark_seen(city_slug, c["item_id"], c["price"])
        db_exec("INSERT OR REPLACE INTO seen_sellers VALUES (?, ?, ?)", (city_slug, c["seller_key"], int(time.time())))
        deal_id = db_exec("""
            INSERT INTO cached_deals (city_slug, category, deal_type, title, hardware_title, specs_badge,
                condition_note, price, market_price, target_offer, direct_profit, torg_profit, roi_pct,
                views_badge, url, msg_soft, msg_hard, created_ts)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, tuple(deal[k] for k in ("city_slug", "category", "deal_type", "title", "hardware_title",
                                     "specs_badge", "condition_note", "price", "market_price", "target_offer",
                                     "direct_profit", "torg_profit", "roi_pct", "views_badge", "url",
                                     "msg_soft", "msg_hard", "created_ts")))

        recipients = pick_recipients(deal)
        delivered = [u["chat_id"] for u in recipients if send_deal_card(u["chat_id"], deal)]
        if EXCLUSIVE_DELIVERY and delivered:
            db_exec("UPDATE cached_deals SET assigned_to = ? WHERE id = ?", (delivered[0], deal_id))
        log_deal_csv(deal, delivered)
        disc = max(0, c["price"] - target)

        if delivered:
            sent += 1
            log(f"   ⚡ ДОСТАВЛЕНО В БОТ [{deal_type}] {hw['hardware_title']} | "
                f"{c['title'][:38]} ({fmt(c['price'])} ₽ → торг {fmt(target)} ₽, -{fmt(disc)} ₽)")
    return sent, deep_checks


# =====================================================================
# 9. НАТИВНЫЙ БРАУЗЕР С АВТО-ПРОКСИ И ПРОХОЖДЕНИЕМ ОДИНОЧНОЙ КНОПКИ
# =====================================================================

SINGLE_CATEGORY_URL = "https://www.avito.ru/moskva/noutbuki?cd=1&s=104&localPriority=1"


def check_proxy_alive(proxy_str):
    if not proxy_str:
        return False
    full_url = proxy_str if "://" in proxy_str else f"http://{proxy_str}"
    proxies = {"http": full_url, "https": full_url}
    try:
        r = requests.get("http://ip-api.com/json/?fields=status,country,city,query", proxies=proxies, timeout=5)
        if r.status_code == 200:
            data = r.json()
            log(f"🛡 Прокси активен: {data.get('query')} ({data.get('city')})")
            return True
    except Exception:
        pass
    return False


def build_chrome_proxy_extension(proxy_str):
    """Создает мини-расширение Chrome для автоматической авторизации прокси по логину и паролю."""
    p = urlparse(proxy_str if "://" in proxy_str else f"http://{proxy_str}")
    if not p.hostname or not p.port:
        return None
    os.makedirs(PROXY_EXT_DIR, exist_ok=True)
    manifest = {
        "version": "1.0.0",
        "manifest_version": 2,
        "name": "Avito Proxy Auth",
        "permissions": ["proxy", "tabs", "unlimitedStorage", "storage", "<all_urls>", "webRequest", "webRequestBlocking"],
        "background": {"scripts": ["background.js"]},
    }
    bg_js = f"""
    var config = {{
        mode: "fixed_servers",
        rules: {{
            singleProxy: {{ scheme: "http", host: "{p.hostname}", port: parseInt({p.port}) }},
            bypassList: ["localhost", "127.0.0.1"]
        }}
    }};
    chrome.proxy.settings.set({{value: config, scope: "regular"}}, function() {{}});
    chrome.webRequest.onAuthRequired.addListener(
        function(details) {{
            return {{ authCredentials: {{ username: "{p.username or ''}", password: "{p.password or ''}" }} }};
        }},
        {{urls: ["<all_urls>"]}},
        ["blocking"]
    );
    """
    with open(os.path.join(PROXY_EXT_DIR, "manifest.json"), "w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2)
    with open(os.path.join(PROXY_EXT_DIR, "background.js"), "w", encoding="utf-8") as f:
        f.write(bg_js)
    return PROXY_EXT_DIR


def find_system_browser_binary():
    for name in ("google-chrome", "google-chrome-stable", "chromium-browser", "chromium", "brave-browser"):
        path = shutil.which(name)
        if path:
            return path
    pw_cache = os.path.expanduser("~/.cache/ms-playwright")
    if os.path.exists(pw_cache):
        for root, _, files in os.walk(pw_cache):
            if "chrome" in files:
                cand = os.path.join(root, "chrome")
                if os.access(cand, os.X_OK):
                    return cand
    return None


def is_cdp_port_open(port=CDP_PORT):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(1.0)
        return s.connect_ex(("127.0.0.1", port)) == 0


def start_native_browser_if_needed():
    if is_cdp_port_open(CDP_PORT):
        log(f"🌐 Обнаружен уже запущенный браузер на порту {CDP_PORT} — подключаюсь к нему!")
        return None

    binary = find_system_browser_binary()
    if not binary:
        return None

    os.makedirs(BROWSER_PROFILE, exist_ok=True)
    cmd = [
        binary,
        f"--remote-debugging-port={CDP_PORT}",
        f"--user-data-dir={BROWSER_PROFILE}",
        "--lang=ru-RU",
        "--no-first-run",
        "--no-default-browser-check",
        "--window-size=1366,768",
    ]

    if AVITO_PROXY and check_proxy_alive(AVITO_PROXY):
        ext_path = build_chrome_proxy_extension(AVITO_PROXY)
        if ext_path:
            cmd.extend([f"--disable-extensions-except={ext_path}", f"--load-extension={ext_path}"])
    elif AVITO_PROXY:
        log("ℹ️ Прокси в config.env сейчас неактивен (0B трафика) — запускаю браузер через твой прямой интернет.")

    cmd.append(SINGLE_CATEGORY_URL)
    log(f"🚀 Запускаю независимый браузер ({os.path.basename(binary)}) без драйвера автоматизации...")
    proc = subprocess.Popen(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    for _ in range(15):
        if is_cdp_port_open(CDP_PORT):
            time.sleep(1.5)
            return proc
        time.sleep(0.5)
    return proc


def is_ip_blocked_page(page):
    try:
        title_low = (page.title() or "").lower()
        if "доступ ограничен" in title_low or "проблем с ip" in title_low:
            return True
        body_low = (page.content() or "")[:4000].lower()
        if "страница не загрузилась из-за проблем с ip" in body_low or "доступ ограничен" in body_low:
            return True
    except Exception:
        pass
    return False


def try_auto_click_verify_button(page):
    """Если Авито показал одиночную кнопку «Пройти проверку» или «Продолжить» — нажимает её сам."""
    for label in ("Пройти проверку", "Продолжить", "Попробовать снова"):
        try:
            btn = page.get_by_text(label, exact=False).first
            if btn.is_visible(timeout=1500):
                box = btn.bounding_box()
                if box:
                    cx = box["x"] + box["width"] / 2 + random.uniform(-8, 8)
                    cy = box["y"] + box["height"] / 2 + random.uniform(-4, 4)
                    page.mouse.move(cx, cy, steps=18)
                    time.sleep(random.uniform(0.3, 0.7))
                    page.mouse.click(cx, cy)
                    log(f"🤖 Авто-клик по кнопке «{label}» выполнен! Жду 4 сек...")
                    time.sleep(4.0)
                    return True
        except Exception:
            continue
    return False


def simulate_organic_browse(page, did_deep_checks):
    """Если в этом круге не было новых кандидатов для клика, раз в 3 круга кликаем в 1 случайное
    объявление и возвращаемся назад, чтобы Авито ВСЕГДА видел живого покупателя!
    """
    try:
        page.mouse.move(random.randint(300, 900), random.randint(220, 520), steps=10)
        for _ in range(2):
            page.mouse.wheel(0, random.randint(280, 520))
            time.sleep(random.uniform(0.4, 0.8))

        if did_deep_checks == 0 and random.random() < 0.35:
            links = page.locator("a[data-marker='item-title']")
            cnt = links.count()
            if cnt > 3:
                idx = random.randint(0, min(cnt - 1, 6))
                href = links.nth(idx).get_attribute("href")
                if href:
                    full_u = f"https://www.avito.ru{href}" if href.startswith("/") else href
                    page.goto(full_u, wait_until="domcontentloaded", timeout=22000)
                    time.sleep(random.uniform(1.8, 3.2))
                    page.go_back(wait_until="domcontentloaded", timeout=22000)
    except Exception:
        pass


def scanner_worker():
    from playwright.sync_api import sync_playwright

    start_native_browser_if_needed()

    with sync_playwright() as p:
        if is_cdp_port_open(CDP_PORT):
            browser = p.chromium.connect_over_cdp(f"http://127.0.0.1:{CDP_PORT}")
            context = browser.contexts[0] if browser.contexts else browser.new_context()
            page = context.pages[0] if context.pages else context.new_page()
            log("✅ Подключен к живому браузеру по CDP (режим «Живой покупатель»)!")
        else:
            context = p.chromium.launch_persistent_context(
                user_data_dir=BROWSER_PROFILE, headless=False, locale="ru-RU", timezone_id="Europe/Moscow"
            )
            page = context.pages[0] if context.pages else context.new_page()

        cycle = 0
        notified_block = False

        while True:
            cycle += 1
            PRIORITY_CITIES.clear()

            recipients = get_active_recipients()
            active_cats = set()
            for u in recipients:
                active_cats.update(user_cats(u))
            if not active_cats:
                active_cats = set(DEFAULT_CATS)

            log(f"===== Круг #{cycle} [Москва • Режим «Живой покупатель» + Чтение ТТХ] =====")

            try:
                page.goto(SINGLE_CATEGORY_URL, wait_until="domcontentloaded", timeout=35000)
                try:
                    page.locator("div[data-marker='item']").first.wait_for(state="attached", timeout=5000)
                except Exception:
                    pass

                if is_ip_blocked_page(page):
                    try_auto_click_verify_button(page)

                if is_ip_blocked_page(page):
                    if not notified_block:
                        notified_block = True
                        tg_send(ADMIN_CHAT_ID,
                                "✋ <b>Авито попросил 1 раз подтвердить вход в открытом окне браузера.</b>\n"
                                "Нажмите кнопку «Пройти проверку» (и по желанию войдите в аккаунт Авито) — после этого с новым алгоритмом кликов баны прекратятся.")
                    log("✋ Ожидание прохождения проверки в окне браузера (окно НЕ закрывается)...")
                    while is_ip_blocked_page(page):
                        try_auto_click_verify_button(page)
                        time.sleep(3.5)
                    notified_block = False
                    log("✅ Проверка пройдена! Сессия чистая.")

                count, candidates, skipped_old, skipped_reseller = parse_feed_items(page.content(), "moskva")
                if count > 0:
                    sent_now, deep_checks = process_candidates_with_human_clicks(page, "moskva", active_cats, candidates)
                    log(f"   📊 В ленте: {count} | Проверено внутри карточек: {deep_checks} "
                        f"| Выгодных отправлено в TG: {sent_now} (старше вчера: {skipped_old}, перекупов: {skipped_reseller})")
                    simulate_organic_browse(page, deep_checks)
                else:
                    log("   ⏳ Карточки подгружаются, пауза 5 сек...")
                    time.sleep(5.0)

            except Exception as e:
                log(f"   ⚠️ Пауза сети ({str(e).splitlines()[0][:55]}), повтор через 8 сек...")
                time.sleep(8.0)

            pause_s = random.uniform(*FEED_REFRESH_RANGE)
            if cycle % 6 == 0:
                pause_s += random.uniform(15.0, 30.0)
            log(f"   ⏱ Следующий обход через {int(pause_s)} сек...")
            INTERRUPT_SLEEP.clear()
            INTERRUPT_SLEEP.wait(timeout=pause_s)


# =====================================================================
# 10. ЗАПУСК
# =====================================================================

def check_config():
    if not BOT_TOKEN or ":" not in BOT_TOKEN or not ADMIN_CHAT_ID:
        print("❌ Проверьте BOT_TOKEN и ADMIN_CHAT_ID в config.env")
        sys.exit(1)
    me = tg_call("getMe", timeout=15)
    if not me or not me.get("ok"):
        print("❌ Нет связи с Telegram API.")
        sys.exit(1)
    BOT_INFO.update(me["result"])


def main():
    print("======================================================================")
    print("💎 Avito Sniper v20.0 (Commercial SaaS Edition — Готовый продукт)")
    print("======================================================================")
    check_config()
    init_db()
    threading.Thread(target=telegram_bot_worker, daemon=True).start()
    scanner_worker()


if __name__ == "__main__":
    main()
