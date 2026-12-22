import os
import io
import sqlite3
import logging
from contextlib import contextmanager

import telebot
from telebot import types
from dotenv import load_dotenv
from openai import OpenAI
from groq import Groq

load_dotenv()
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

BOT_TOKEN = os.getenv("BOT_TOKEN", "").strip()
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY", "").strip()
GROQ_API_KEY = os.getenv("GROQ_API_KEY", "").strip()
DB_PATH = os.getenv("DATABASE_PATH", "danabot_voice.db")
CHAT_MODEL = os.getenv("GROQ_MODEL", "openai/gpt-oss-120b")
STT_MODEL = os.getenv("OPENAI_STT_MODEL", "gpt-4o-mini-transcribe")
TTS_MODEL = os.getenv("OPENAI_TTS_MODEL", "gpt-4o-mini-tts")

if not BOT_TOKEN:
    raise RuntimeError("BOT_TOKEN در متغیرهای محیطی تنظیم نشده است.")
if not OPENAI_API_KEY:
    raise RuntimeError("OPENAI_API_KEY در متغیرهای محیطی تنظیم نشده است.")
if not GROQ_API_KEY:
    raise RuntimeError("GROQ_API_KEY در متغیرهای محیطی تنظیم نشده است.")

bot = telebot.TeleBot(BOT_TOKEN, parse_mode="HTML")
openai_client = OpenAI(api_key=OPENAI_API_KEY)
groq_client = Groq(api_key=GROQ_API_KEY)

VOICES = ["marin", "cedar", "alloy", "nova", "shimmer"]

@contextmanager
def db_connection():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    try:
        yield conn
        conn.commit()
    finally:
        conn.close()

def init_db():
    with db_connection() as db:
        db.execute("""
            CREATE TABLE IF NOT EXISTS users (
                user_id INTEGER PRIMARY KEY,
                voice_input INTEGER NOT NULL DEFAULT 1,
                voice_reply INTEGER NOT NULL DEFAULT 1,
                voice TEXT NOT NULL DEFAULT 'marin',
                speed REAL NOT NULL DEFAULT 1.0
            )
        """)
        db.execute("""
            CREATE TABLE IF NOT EXISTS history (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                role TEXT NOT NULL,
                content TEXT NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        db.execute("CREATE INDEX IF NOT EXISTS idx_history_user ON history(user_id, id)")

def ensure_user(uid):
    with db_connection() as db:
        db.execute("INSERT OR IGNORE INTO users(user_id) VALUES (?)", (uid,))

def get_settings(uid):
    ensure_user(uid)
    with db_connection() as db:
        row = db.execute("SELECT * FROM users WHERE user_id=?", (uid,)).fetchone()
        return dict(row)

def update_setting(uid, key, value):
    if key not in {"voice_input", "voice_reply", "voice", "speed"}:
        raise ValueError("Invalid setting")
    with db_connection() as db:
        db.execute(f"UPDATE users SET {key}=? WHERE user_id=?", (value, uid))

def add_history(uid, role, content):
    with db_connection() as db:
        db.execute("INSERT INTO history(user_id, role, content) VALUES (?, ?, ?)",
                   (uid, role, content))
        db.execute("""
            DELETE FROM history WHERE user_id=? AND id NOT IN
            (SELECT id FROM history WHERE user_id=? ORDER BY id DESC LIMIT 12)
        """, (uid, uid))

def get_history(uid):
    with db_connection() as db:
        rows = db.execute(
            "SELECT role, content FROM history WHERE user_id=? ORDER BY id DESC LIMIT 12",
            (uid,)
        ).fetchall()
        return [{"role": r["role"], "content": r["content"]} for r in reversed(rows)]

def clear_history(uid):
    with db_connection() as db:
        db.execute("DELETE FROM history WHERE user_id=?", (uid,))

def ask_ai(uid, text=None):
    if text:
        add_history(uid, "user", text)
    messages = [{
        "role": "system",
        "content": "تو DANABOT AI هستی؛ دستیار دقیق و فارسی‌زبان. پاسخ‌ها روشن، مفید و متناسب با سؤال باشند."
    }]
    messages.extend(get_history(uid))
    result = groq_client.chat.completions.create(
        model=CHAT_MODEL,
        messages=messages,
        temperature=0.6,
        max_tokens=1200
    )
    answer = (result.choices[0].message.content or "").strip()
    if not answer:
        answer = "پاسخی تولید نشد؛ لطفاً دوباره تلاش کن."
    add_history(uid, "assistant", answer)
    return answer

def transcribe(audio_bytes, filename):
    audio_file = io.BytesIO(audio_bytes)
    audio_file.name = filename or "voice.ogg"
    result = openai_client.audio.transcriptions.create(
        model=STT_MODEL,
        file=audio_file
    )
    return (result.text or "").strip()

def make_speech(text, voice, speed):
    response = openai_client.audio.speech.create(
        model=TTS_MODEL,
        voice=voice,
        input=text[:4000],
        response_format="opus",
        speed=float(speed)
    )
    audio = io.BytesIO(response.read())
    audio.name = "danabot_reply.ogg"
    return audio

def main_keyboard():
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.row("⚙️ تنظیمات صوتی", "🔊 وضعیت صدا")
    kb.row("🧹 پاک‌کردن گفتگو", "ℹ️ راهنما")
    return kb

def settings_text(uid):
    s = get_settings(uid)
    return (
        "⚙️ <b>تنظیمات گفت‌وگوی صوتی</b>\n\n"
        f"دریافت ویس: {'روشن' if s['voice_input'] else 'خاموش'}\n"
        f"پاسخ صوتی: {'روشن' if s['voice_reply'] else 'خاموش'}\n"
        f"صدای پاسخ: <code>{s['voice']}</code>\n"
        f"سرعت صدا: <code>{s['speed']}</code>\n\n"
        "تغییرات به‌صورت دائمی در دیتابیس ذخیره می‌شوند."
    )

def settings_keyboard(uid):
    s = get_settings(uid)
    kb = types.InlineKeyboardMarkup()
    kb.row(types.InlineKeyboardButton(
        f"دریافت ویس: {'روشن' if s['voice_input'] else 'خاموش'}",
        callback_data="toggle_input"
    ))
    kb.row(types.InlineKeyboardButton(
        f"پاسخ صوتی: {'روشن' if s['voice_reply'] else 'خاموش'}",
        callback_data="toggle_reply"
    ))
    kb.row(
        types.InlineKeyboardButton("صدای قبلی", callback_data="voice_prev"),
        types.InlineKeyboardButton("صدای بعدی", callback_data="voice_next")
    )
    kb.row(
        types.InlineKeyboardButton("سرعت کمتر", callback_data="speed_down"),
        types.InlineKeyboardButton("سرعت بیشتر", callback_data="speed_up")
    )
    return kb

@bot.message_handler(commands=["start"])
def start(message):
    ensure_user(message.from_user.id)
    bot.send_message(
        message.chat.id,
        "سلام! من <b>DANABOT AI Voice</b> هستم.\n"
        "پیام متنی یا ویس بفرست. تنظیمات صوتی از منوی پایین در دسترس است.",
        reply_markup=main_keyboard()
    )

@bot.message_handler(commands=["settings"])
def settings_command(message):
    uid = message.from_user.id
    ensure_user(uid)
    bot.send_message(message.chat.id, settings_text(uid), reply_markup=settings_keyboard(uid))

@bot.callback_query_handler(func=lambda c: c.data.startswith(("toggle_", "voice_", "speed_")))
def settings_callback(call):
    uid = call.from_user.id
    s = get_settings(uid)
    if call.data == "toggle_input":
        update_setting(uid, "voice_input", 0 if s["voice_input"] else 1)
    elif call.data == "toggle_reply":
        update_setting(uid, "voice_reply", 0 if s["voice_reply"] else 1)
    elif call.data in ("voice_prev", "voice_next"):
        index = VOICES.index(s["voice"]) if s["voice"] in VOICES else 0
        index = (index + (1 if call.data == "voice_next" else -1)) % len(VOICES)
        update_setting(uid, "voice", VOICES[index])
    elif call.data in ("speed_down", "speed_up"):
        speed = float(s["speed"]) + (0.1 if call.data == "speed_up" else -0.1)
        update_setting(uid, "speed", max(0.75, min(1.25, round(speed, 2))))
    bot.answer_callback_query(call.id, "تنظیمات ذخیره شد.")
    bot.edit_message_text(
        settings_text(uid), call.message.chat.id, call.message.message_id,
        reply_markup=settings_keyboard(uid)
    )

@bot.message_handler(content_types=["voice", "audio"])
def handle_voice(message):
    uid = message.from_user.id
    s = get_settings(uid)
    if not s["voice_input"]:
        bot.reply_to(message, "دریافت ویس خاموش است. از /settings آن را روشن کن.")
        return
    status = bot.reply_to(message, "🎧 در حال پردازش ویس...")
    try:
        media = message.voice if message.content_type == "voice" else message.audio
        info = bot.get_file(media.file_id)
        audio_bytes = bot.download_file(info.file_path)
        transcript = transcribe(audio_bytes, info.file_path.rsplit("/", 1)[-1])
        if not transcript:
            bot.edit_message_text("صدای قابل تشخیصی دریافت نشد.", message.chat.id, status.message_id)
            return
        answer = ask_ai(uid, transcript)
        bot.edit_message_text(
            "🗣️ <b>متن ویس:</b>\n" + telebot.util.escape(transcript) +
            "\n\n💬 <b>پاسخ:</b>\n" + telebot.util.escape(answer),
            message.chat.id, status.message_id
        )
        if s["voice_reply"]:
            bot.send_voice(
                message.chat.id,
                make_speech(answer, s["voice"], s["speed"]),
                reply_to_message_id=message.message_id
            )
    except Exception:
        logging.exception("Voice processing failed")
        bot.edit_message_text(
            "در پردازش ویس خطا رخ داد. کلیدهای API و اعتبار حساب‌ها را بررسی کن.",
            message.chat.id, status.message_id
        )

@bot.message_handler(content_types=["text"])
def handle_text(message):
    uid = message.from_user.id
    ensure_user(uid)
    text = (message.text or "").strip()
    if text in ("⚙️ تنظیمات صوتی", "/settings"):
        bot.send_message(message.chat.id, settings_text(uid), reply_markup=settings_keyboard(uid))
        return
    if text == "🔊 وضعیت صدا":
        bot.send_message(message.chat.id, settings_text(uid), reply_markup=main_keyboard())
        return
    if text == "🧹 پاک‌کردن گفتگو":
        clear_history(uid)
        bot.reply_to(message, "تاریخچه گفتگو پاک شد.", reply_markup=main_keyboard())
        return
    if text == "ℹ️ راهنما":
        bot.reply_to(message, "متن یا ویس بفرست. برای تنظیمات صوتی /settings را اجرا کن.",
                     reply_markup=main_keyboard())
        return
    if text.startswith("/"):
        return
    try:
        answer = ask_ai(uid, text)
        bot.send_message(message.chat.id, answer)
        s = get_settings(uid)
        if s["voice_reply"]:
            bot.send_voice(message.chat.id, make_speech(answer, s["voice"], s["speed"]))
    except Exception:
        logging.exception("Text processing failed")
        bot.reply_to(message, "در پردازش پیام خطا رخ داد. تنظیمات API را بررسی کن.")

if __name__ == "__main__":
    init_db()
    logging.info("DANABOT AI Voice started")
    bot.infinity_polling(skip_pending=True, timeout=30, long_polling_timeout=30)
