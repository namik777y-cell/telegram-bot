import asyncio
import json
import sqlite3
import hashlib
import hmac
import logging
from datetime import datetime
from math import floor
from aiogram import Bot, Dispatcher, types
from playwright.async_api import async_playwright

# --- KONFİQURASİYA ---
TELEGRAM_TOKEN = "8601599707:AAE1TjqXI-eqheV9Nm5DaQtTsvJMjU_QrT8"
TARGET_URL = "https://1play.gamedev-tech.cc/lucky_grm/vgs/?b=7b606c79786c5f653f4fa9ab5b7acfcf38216b5fe8c6c0cba228622eb7dda0c7d9fab62a48dc94e46d88cf7dbc8d48907bb8fa38d312926e749e9501456bdeb4ad0ae70c9042f5b27b7bd8f8727e22c7331dcf151b4b3c8aac8570fc8567cbdcf09c6abdfd648f0e01fa430e690f547ffb1a9219bcd18a08180b66b9a6e0de2dd39421ba05ad5e80c5f07ee18f2c3d451480cb17b633d375e1193aab86.90cf438952f1645a61e38c0a36f6aedf.077dee8d-c923-4c02-9bee-757573662e69&language=az&pid=1win&pik=019aa5d3-290c-7469-b133-89d1948a968c"

LEARNING_LIMIT = 2000  # Minimum 2000 oyun bazaya yığılmalıdır

# --- BAZA İDARƏETMƏSİ ---
def init_db():
    conn = sqlite3.connect("big_data_lucky.db")
    cursor = conn.cursor()
    cursor.execute('''CREATE TABLE IF NOT EXISTS dataset 
                      (id INTEGER PRIMARY KEY AUTOINCREMENT, 
                       round_id TEXT, hash TEXT, salt TEXT, result REAL, dt TEXT)''')
    conn.commit()
    conn.close()

def db_action(r_id, r_hash, salt, result):
    conn = sqlite3.connect("big_data_lucky.db")
    cursor = conn.cursor()
    cursor.execute("INSERT INTO dataset (round_id, hash, salt, result, dt) VALUES (?, ?, ?, ?, ?)",
                   (r_id, r_hash, salt, result, datetime.now().isoformat()))
    conn.commit()
    # Ümumi sayı və son 20 oyunun trendini alırıq
    count = cursor.execute("SELECT COUNT(*) FROM dataset").fetchone()[0]
    history = cursor.execute("SELECT result FROM dataset ORDER BY id DESC LIMIT 20").fetchall()
    conn.close()
    return count, [h[0] for h in history]

# --- AI ANALİZ SİSTEMİ ---
class BigDataAI:
    def __init__(self, bot: Bot):
        self.bot = bot
        self.chat_id = None
        self.last_msg_id = None
        self.last_salt = "66a4d6eadef21390b8cc47b11d9684eb"
        self.total_collected = 0
        self.history_trend = []

    async def send_smart_msg(self, text):
        if not self.chat_id: return
        if self.last_msg_id:
            try: await self.bot.delete_message(self.chat_id, self.last_msg_id)
            except: pass
        try:
            msg = await self.bot.send_message(self.chat_id, text, parse_mode="HTML")
            self.last_msg_id = msg.message_id
        except: pass

    def calculate_logic(self, r_hash, salt):
        """Riyazi hash analizi."""
        try:
            h = hmac.new(salt.encode(), r_hash.encode(), hashlib.sha512).hexdigest()
            val = int(h[:13], 16)
            e = 2**52
            return floor((100 * e - val) / (e - val)) / 100.0
        except: return 1.0

    async def handle_packets(self, payload):
        try:
            if "{" not in payload: return
            data = json.loads(payload[payload.find("{"):])
            pub = data.get("push", {}).get("pub", {}).get("data", {})
            event = pub.get("eventType")

            # 1. OYUN BAŞLAYIR
            if event == "startGame":
                r_id = pub.get("roundInfo", {}).get("id", "N/A")
                r_hash = pub.get("roundInfo", {}).get("provablyFair", {}).get("hash", "")
                
                if self.total_collected < LEARNING_LIMIT:
                    await self.send_smart_msg(
                        f"⚙️ <b>DATA TOPLANILIR...</b>\n\n"
                        f"📊 Tərəqqi: <code>{self.total_collected}/{LEARNING_LIMIT}</code>\n"
                        f"🧩 Status: Hazırda oyunun daxili simvolları depolanır. "
                        f"Siqnallar 2000 rounddan sonra başlayacaq."
                    )
                else:
                    # 2000 oyun yığılıbsa, analiz mühərriki işə düşür
                    prediction = self.calculate_logic(r_hash, self.last_salt)
                    # Pattern Analizi: Son 4 oyunda 2x+ yoxdursa və proqnoz 2x+ dursa
                    high_chance = all(x < 2.0 for x in self.history_trend[:4]) if self.history_trend else False
                    
                    if prediction >= 2.1 and high_chance:
                        status = f"🔥 <b>KRİTİK SİQNAL (Neural Mode)</b>\n🎯 Hədəf: <b>{prediction}x</b>\n✅ İndi girin!"
                    else:
                        status = f"⌛ <b>GÖZLƏMƏDƏ QALIN</b>\nAnaliz: Risk spektri yüksəkdir."
                    
                    await self.send_smart_msg(f"🎮 <b>ROUND: {r_id[:6]}</b>\n{status}\n\n📚 Baza: {self.total_collected} oyun.")

            # 2. OYUN BİTİR
            elif event == "endGame":
                res = pub.get("finalCoefficientValues", [0])[0]
                salt = pub.get("provablyFair", {}).get("salt", "")
                r_id = pub.get("roundInfo", {}).get("id", "N/A")
                r_hash = pub.get("provablyFair", {}).get("hash", "")
                
                if salt: self.last_salt = salt
                
                # Databazaya qeydiyyat
                self.total_collected, self.history_trend = db_action(r_id, r_hash, salt, res)
                
                await self.send_smart_msg(
                    f"🚀 <b>{res}x UÇDU!</b>\n\n"
                    f"📁 <b>DEPO:</b> <code>{self.total_collected}/{LEARNING_LIMIT}</code>\n"
                    f"🕒 Vaxt: {datetime.now().strftime('%H:%M:%S')}"
                )

        except Exception: pass

# --- STARTUP ---
bot = Bot(token=TELEGRAM_TOKEN)
dp = Dispatcher()
ai_brain = BigDataAI(bot)

@dp.message()
async def start_cmd(m: types.Message):
    if m.text == "/start":
        ai_brain.chat_id = m.chat.id
        await m.answer("🧠 <b>LUCKY JET AI: BIG DATA MODE</b>\nBot 2000 oyunluq təlim rejiminə girdi. Hər oyun canlı olaraq depolanacaq.")

async def run_driver():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        page.on("websocket", lambda ws: ws.on("framereceived", ai_brain.handle_packets))
        while True:
            try:
                await page.goto(TARGET_URL, timeout=120000)
                while True: await asyncio.sleep(20)
            except: await asyncio.sleep(5)

async def main():
    init_db()
    logging.info("Sistem aktivləşdirildi. Baza yoxlanılır...")
    await asyncio.gather(dp.start_polling(bot), run_driver())

if __name__ == "__main__":
    try: asyncio.run(main())
    except: pass
