# 🌐 Tarjimon Bot — English ↔ O'zbek

Telegram bot: English va O'zbek tillar o'rtasida tarjima qiladi. Claude AI ishlatadi.

---

## ⚙️ O'rnatish va ishga tushirish

### 1. Telegram Bot Token olish

1. Telegramda **@BotFather** ga oching
2. `/newbot` yuboring
3. Bot nomini kiriting (masalan: `MyTranslatorBot`)
4. Username kiriting (masalan: `my_translator_bot`)
5. BotFather sizga **token** beradi — uni saqlang

---

### 2. Anthropic API Key olish

1. https://console.anthropic.com saytiga kiring
2. **API Keys** bo'limiga o'ting
3. **Create Key** bosing va kalitni nusxalang

---

### 3. Loyihani sozlash

```bash
# Papkaga kiring
cd translation_bot

# Virtual muhit yarating (ixtiyoriy, lekin tavsiya etiladi)
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# Kutubxonalarni o'rnating
pip install -r requirements.txt

# .env fayl yarating
cp .env.example .env
```

`.env` faylini oching va tokenlarni kiriting:
```
TELEGRAM_TOKEN=7412345678:AAF...
ANTHROPIC_API_KEY=sk-ant-...
```

---

### 4. Botni ishga tushirish

```bash
python bot.py
```

Konsolda `✅ Bot ishga tushdi!` ko'rsangiz — bot ishlayapti!

---

## 📱 Bot buyruqlari

| Buyruq | Vazifasi |
|--------|----------|
| `/start` | Botni ishga tushirish, yo'nalish tanlash |
| `/lang` | Tarjima yo'nalishini o'zgartirish |
| `/help` | Yordam ko'rsatish |

## 🔄 Tarjima rejimlari

- 🇺🇸 **English → O'zbek** — inglizchani o'zbekchaga
- 🇺🇿 **O'zbek → English** — o'zbekchani inglizchaga
- 🔄 **Avtomatik** — tilni o'zi aniqlab tarjima qiladi

---

## 🚀 Serverda ishlatish (ixtiyoriy)

Botni 24/7 ishlashi uchun serverga joylang.
Arzon variantlar: **Railway**, **Render**, **VPS (5$)**

```bash
# Systemd service (Linux server)
# /etc/systemd/system/tarjimon-bot.service

[Unit]
Description=Tarjimon Telegram Bot
After=network.target

[Service]
WorkingDirectory=/path/to/translation_bot
EnvironmentFile=/path/to/translation_bot/.env
ExecStart=/usr/bin/python3 bot.py
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable tarjimon-bot
sudo systemctl start tarjimon-bot
```
