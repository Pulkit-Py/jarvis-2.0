# Jarvis 2.0

A voice assistant for Windows, written in Python. It listens through your microphone, replies aloud and handles everyday tasks.

## Voice commands

Include one of these phrases in what you say:

| Say | What it does |
|---|---|
| `search ...` | Reads a one-sentence Wikipedia summary |
| `open example.com` | Opens a `.com` website in Chrome |
| `calculate 5 multiply 4` | Does simple arithmetic |
| `play music` | Plays a random song from your music folder |
| `the time` | Tells the time |
| `latest news` | Reads Google News headlines |
| `send mail` | Sends an email through Gmail |
| `stock price` | Gets an NSE stock's average price |
| `show fuel price` | Shows petrol prices in India |
| `astro sign` | Finds your zodiac sign |
| `phone number` | Shows a number's region and carrier |
| `get my ip`, `available wi-fi` | Shows network details |
| `computer details`, `system information` | Shows system details |
| `job for me` | Lists the latest Sarkari Result jobs |
| `stop` | Exits |

It also answers small talk such as "hello" and "how are you".

## Setup

You need Windows, Google Chrome, a microphone and an internet connection.

```bash
git clone https://github.com/Pulkit-Py/jarvis-2.0.git
cd jarvis-2.0
pip install SpeechRecognition pyaudio pyttsx3 wikipedia beautifulsoup4 lxml texttable requests pandas nsetools phonenumbers
```

1. Create `password.txt` in the project folder. Jarvis won't start without it, but it can be empty if you don't need email.
2. To send email, put a [Gmail app password](https://support.google.com/accounts/answer/185833) in `password.txt` and your address in the `pulkit` dictionary in `main.py`. **Never commit either one.**
3. Set `music_dir` in `main.py` to your music folder.
4. Start it:

```bash
python main.py
```

## Project files

| File | Purpose |
|---|---|
| `main.py` | Main loop and commands |
| `speech.py` | Speech to text |
| `speek.py` | Text to speech |
| `chatbot.py`, `nltk.py` | Small talk |
| `wish.py` | Greeting |

## Limitations

This project dates from 2020. The news, fuel, stock, jobs and COVID commands rely on outside websites and may stop working when those sites change.

## Author

[Pulkit Saini](https://github.com/Pulkit-Py) · [YouTube](https://www.youtube.com/pulkitpy)
