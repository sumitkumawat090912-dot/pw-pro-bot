# 🎓 VIP Study Bot v18.0

> Telegram Study Bot with Extract Mode, Study Mode, TXT→HTML, TXT→VIDEO

## ✨ Features

- 🔐 Login Extractors — ClassPlus, Adda247, RG Vikramjeet, PW, Khan GS, Exampur, KD Campus
- 🆓 Without Login — CareerWill, SelectionWay, StudyIQ, FreeAppx, Free PW, KGS, Unacademy
- 📖 Study Mode — Video Download & Upload directly to Telegram
- 🌐 TXT → HTML Converter
- 📄 HTML → TXT Converter
- 🎬 TXT → VIDEO — Ek ek video + PDF Telegram pe upload
- 👑 Admin Panel — Broadcast, Premium Users, DB Channels

---

## 🚀 Deploy on Heroku

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

### Manual Deploy Steps

**Step 1** — Heroku pe account banao: [heroku.com](https://heroku.com)

**Step 2** — New App banao → Deploy tab → GitHub connect karo → is repo select karo

**Step 3** — Settings tab pe Buildpacks add karo:
```
heroku/python
https://github.com/jonathanong/heroku-buildpack-ffmpeg-latest.git
```

**Step 4** — Deploy Branch click karo

**Step 5** — Resources tab pe:
- `web` dyno → OFF karo
- `worker` dyno → ON karo

---

## 📋 Files

| File | Description |
|------|-------------|
| `vipstudy_bot_v18.py` | Main bot file |
| `Procfile` | Heroku worker config |
| `requirements.txt` | Python dependencies |
| `runtime.txt` | Python version |
| `app.json` | Heroku app config |

---

## ⚙️ Requirements

- Python 3.11+
- ffmpeg (auto install via buildpack)
- yt-dlp

---

## 📦 Install locally

```bash
pip install -r requirements.txt
python vipstudy_bot_v18.py
```

---

_VIP Study Bot ⚡ by sumit-kumawat
