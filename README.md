# Tsukuyomi-b0mber

threaded OTP bomber for termux. endpoints live in `endpoints.json` — when services patch their APIs, swap in fresh ones and keep moving.

## install (termux)

pkg update && pkg upgrade -y
pkg install python git -y
pip install -r requirements.txt
git clone https://github.com/kstrawboy-dev/Tsukuyomi-b0mber.git
cd Tsukuyomi-b0mber

## usage

python bomber.py

enter a 10-digit indian number, pick cycles and delay, let it run.

## adding endpoints

capture OTP requests from indian apps via Reqable or mitmproxy, then add to `endpoints.json`:

{
  "name": "appname",
  "method": "POST",
  "url": "https://api.example.com/otp",
  "json": {"phone": "{number}"}
}

`{number}` gets replaced with the target at runtime.
