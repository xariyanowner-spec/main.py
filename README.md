import os
import threading
from flask import Flask
import telebot
from telebot.types import InlineKeyboardMarkup, InlineKeyboardButton

TOKEN = os.getenv("9224408680:AAFQV912tvzY6FOXZcI6P4cg4feQIcWo-y4")

if not TOKEN:
    raise ValueError("BOT_TOKEN is missing!")

bot = telebot.TeleBot(TOKEN)
app = Flask(__name__)

def main_menu():
    kb = InlineKeyboardMarkup(row_width=2)
    kb.add(
        InlineKeyboardButton("🏆 Guild Glory", callback_data="glory"),
        InlineKeyboardButton("👥 Members", callback_data="members"),
        InlineKeyboardButton("🧮 Glory Calculator", callback_data="calculator"),
        InlineKeyboardButton("🔎 Player UID Search", callback_data="uid"),
        InlineKeyboardButton("🥇 Leaderboard", callback_data="leaderboard"),
        InlineKeyboardButton("📊 Daily Report", callback_data="report"),
        InlineKeyboardButton("🔔 Notifications", callback_data="notifications"),
        InlineKeyboardButton("⚙️ Settings", callback_data="settings")
    )
    return kb

@bot.message_handler(commands=['start'])
def start(message):
    bot.send_message(
        message.chat.id,
        "🔥 Welcome to FF GUILD GLORY BOT!\n\n"
        "Free Fire Guild Management System\n\n"
        "Choose an option below:",
        reply_markup=main_menu()
    )

@bot.callback_query_handler(func=lambda call: True)
def button_handler(call):
    options = {
        "glory": "🏆 Guild Glory Tracker\n\nComing soon!",
        "members": "👥 Guild Members\n\nMember management coming soon!",
        "calculator": "🧮 Glory Calculator\n\nSend /calc followed by two numbers.",
        "uid": "🔎 Player UID Search\n\nUID search coming soon!",
        "leaderboard": "🥇 Guild Leaderboard\n\nLeaderboard coming soon!",
        "report": "📊 Daily Report\n\nDaily report coming soon!",
        "notifications": "🔔 Notifications\n\nNotification settings coming soon!",
        "settings": "⚙️ Settings\n\nBot settings coming soon!"
    }

    bot.answer_callback_query(call.id)
    bot.send_message(
        call.message.chat.id,
        options.get(call.data, "Unknown option."),
        reply_markup=main_menu()
    )

@bot.message_handler(commands=['calc'])
def calculate(message):
    try:
        parts = message.text.split()
        a = int(parts[1])
        b = int(parts[2])
        bot.reply_to(message, f"🏆 Total Glory: {a + b}")
    except:
        bot.reply_to(message, "Use: /calc 100 200")

@app.route("/")
def home():
    return "FF GUILD GLORY BOT is running!"

def run_bot():
    bot.infinity_polling(skip_pending=True)

if __name__ == "__main__":
    threading.Thread(target=run_bot, daemon=True).start()
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 10000)))
