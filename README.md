# cnxot

Two projects in one repo.

## xotswap.py — Telegram bot

A Telegram bot for the XotSwap game, built with python-telegram-bot.

- `/generate` — random gamer usernames
- `/stylize` — rewrite text in stylish Unicode fonts
- `/styles` — list the available text styles
- `/start`, `/help`

Run it:

```bash
pip install python-telegram-bot
python xotswap.py
```

## living_radar/ — WiFi + Bluetooth radar

A FastAPI app that scans nearby WiFi and Bluetooth devices, estimates distance from signal strength (RSSI), and shows a live radar view in the browser, with a side panel for source, signal and motion. If no live scanner is available it runs in a synthetic demo mode.

Run it:

```bash
cd living_radar
pip install -r requirements.txt
python app.py
```

Then open http://localhost:8000

Note: it detects nearby active devices, not people directly. WiFi scanning uses `nmcli`, Bluetooth uses `bluetoothctl`.

## Author

Ravir Scott — https://ravish.cyou
