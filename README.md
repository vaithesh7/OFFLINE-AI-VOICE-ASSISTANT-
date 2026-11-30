# OFFLINE-AI-VOICE-ASSISTANT-
an offline ai assistant with voice commands enabling app navigations,basic commands etc 
cp ~/voice.py ~/voice_backup2.py

cat > ~/voice.py << 'EOF'
import subprocess, json, os, re, sys, time, threading
import difflib, datetime, random, shutil, math

HOME = os.path.expanduser("~")
AUTO = len(sys.argv) > 1 and sys.argv[1] == "auto"

ASSISTANT_NAME = "Edith"
WAKE = ("edith", "edit", "edyth", "e d i t h", "edits")

NOTES = f"{HOME}/notes.txt"
LOG = f"{HOME}/voice_log.txt"

# App names and Android launch methods

LAUNCH = {
    "whatsapp": ("view", "whatsapp://send"),
    "instagram": ("package", [
        "com.instagram.android"
    ]),
    "spotify": ("package", [
        "com.spotify.music"
    ]),
    "camera": ("package", [
        "com.android.camera",
        "com.vivo.camera"
    ]),
    "calculator": ("package", [
        "com.vivo.calculator",
        "com.android.calculator2",
        "com.google.android.calculator",
        "com.android.calculator"
    ]),
    "clock": ("package", [
        "com.android.deskclock",
        "com.vivo.deskclock",
        "com.google.android.deskclock"
    ]),
    "contacts": ("package", [
        "com.android.contacts",
        "com.google.android.contacts",
        "com.vivo.contacts"
    ]),
    "calendar": ("package", [
        "com.android.calendar",
        "com.google.android.calendar"
    ]),
    "chrome": ("package", [
        "com.android.chrome"
    ]),
    "browser": ("view", "https://www.google.com"),
    "google": ("view", "https://www.google.com"),
    "gmail": ("package", [
        "com.google.android.gm"
    ]),
    "mail": ("view", "mailto:"),
    "email": ("view", "mailto:"),
    "youtube": ("package", [
        "com.google.android.youtube"
    ]),
    "maps": ("package", [
        "com.google.android.apps.maps"
    ]),
    "telegram": ("package", [
        "org.telegram.messenger"
    ]),
    "facebook": ("package", [
        "com.facebook.katana"
    ]),
    "phone": ("package", [
        "com.android.dialer",
        "com.google.android.dialer"
    ]),
    "dialer": ("package", [
        "com.android.dialer",
        "com.google.android.dialer"
    ]),
    "messages": ("package", [
        "com.google.android.apps.messaging",
        "com.android.mms"
    ]),
    "gallery": ("package", [
        "com.android.gallery3d",
        "com.vivo.gallery"
    ]),
    "album": ("package", [
        "com.android.gallery3d",
        "com.vivo.gallery"
    ]),
    "play store": ("package", [
        "com.android.vending"
    ]),
}

SETTINGS = {
    "wifi": "android.settings.WIFI_SETTINGS",
    "bluetooth": "android.settings.BLUETOOTH_SETTINGS",
    "display": "android.settings.DISPLAY_SETTINGS",
    "sound": "android.settings.SOUND_SETTINGS",
    "location": "android.settings.LOCATION_SOURCE_SETTINGS",
    "battery": "android.intent.action.POWER_USAGE_SUMMARY",
    "airplane": "android.settings.AIRPLANE_MODE_SETTINGS",
}

NUM = {
    "zero": 0, "one": 1, "two": 2, "three": 3,
    "four": 4, "five": 5, "six": 6, "seven": 7,
    "eight": 8, "nine": 9, "ten": 10,
    "eleven": 11, "twelve": 12, "thirteen": 13,
    "fourteen": 14, "fifteen": 15, "sixteen": 16,
    "seventeen": 17, "eighteen": 18, "nineteen": 19,
    "twenty": 20, "thirty": 30, "forty": 40,
    "fifty": 50, "sixty": 60, "seventy": 70,
    "eighty": 80, "ninety": 90, "hundred": 100
}

JOKES = [
    "Why do programmers prefer dark mode? Because light attracts bugs.",
    "There are ten kinds of people: those who understand binary and those who do not.",
    "I would tell you a UDP joke, but you might not get it."
]

FACTS = [
    "The first computer bug was a real moth found in a relay in 1947.",
    "Python is named after Monty Python, not the snake.",
    "The word robot comes from a Czech word meaning forced labour."
]

HELP_TEXT = """
========== E.D.I.T.H. COMMANDS ==========

INFO:
What is the time
What is the date
What day is it
Battery
Storage
Where am I

APPS:
Open WhatsApp
Open Instagram
Open Spotify
Open Camera
Open Calculator
Open Clock
Open Contacts
Open Chrome
Open Gmail
Open YouTube
Open Maps
Open Telegram
Open Gallery
Open Play Store

DEVICE:
Torch on/off
Volume up/down/mute/max
Brightness fifty
Open wifi settings
Open bluetooth settings
Take a photo

MATH:
Five plus three
Ten minus four
Six times seven
Twenty divided by four
Square root of 81
Five squared
Ten percent of two hundred

TIME:
Set a timer for two minutes
Remind me in five minutes to drink water

NOTES:
Take a note buy milk
Read my notes
Read clipboard

PEOPLE:
Call contact
Text contact saying hello

FUN:
Tell me a joke
Tell me a fact
Flip a coin
Roll a dice
Say hello

=========================================
"""


# ---------- BASIC HELPERS ----------

def run(cmd, timeout=None):
    try:
        r = subprocess.run(
            cmd, capture_output=True,
            text=True, timeout=timeout
        )
        return r.returncode, (r.stdout or "").strip(), (r.stderr or "").strip()

    except subprocess.TimeoutExpired:
        return 1, "", "timeout"

    except OSError as e:
        return 127, "", str(e)


def say(msg):
    print("E.D.I.T.H.:", msg)
    run(["termux-tts-speak", msg], timeout=40)


def listen():
    code, out, err = run(
        ["termux-speech-to-text"], timeout=30
    )

    if code != 0 and err:
        print("(Mic error:", err, ")")

    t = out.lower()

    symbols = [
        (r"(?<=\d)\s*\+\s*(?=\d)", " plus "),
        (r"(?<=\d)\s*-\s*(?=\d)", " minus "),
        (r"(?<=\d)\s*[x\u00d7*]\s*(?=\d)", " times "),
        (r"(?<=\d)\s*[/\u00f7]\s*(?=\d)", " divided by "),
        (r"\s*%", " percent ")
    ]

    for pat, rep in symbols:
        t = re.sub(pat, rep, t)

    t = re.sub(r"[^a-z0-9 ]", " ", t)
    return " ".join(t.split())


def strip_wake(text):
    words = text.split()

    for i, w in enumerate(words[:3]):
        if difflib.get_close_matches(
            w, WAKE, n=1, cutoff=0.7
        ):
            return " ".join(words[i+1:]), True

    return text, False


def to_int(s):
    m = re.search(r"\d+", s)

    if m:
        return int(m.group())

    total = 0
    found = False

    for w in s.split():
        if w in NUM:
            found = True

            if NUM[w] == 100 and total:
                total *= 100
            else:
                total += NUM[w]

    return total if found else None


def unit(u):
    if u.startswith("hour"):
        return 3600
    if u.startswith("min"):
        return 60
    return 1


def normalize(t):
    replacements = [
        (r"\bwhat s\b|\bwhats is\b", "what is"),
        (r"\bwi fi\b|\bwife i\b", "wifi"),
        (r"\bwhats app\b|\bwhat s app\b", "whatsapp"),
        (r"\byou tube\b", "youtube"),
        (r"\bg mail\b|\be mail\b", "gmail"),
        (r"\binsta\b|\binsta gram\b", "instagram"),
        (r"\bflash light\b", "flashlight"),
        (r"\b(touch|tourch|tortch) (on|off)\b", r"torch \2"),
        (r"\be d i t h\b", "edith")
    ]

    for pattern, replacement in replacements:
        t = re.sub(pattern, replacement, t)

    return t


# ---------- MATH UNDERSTANDING ----------

def parse_math(t):
    t = re.sub(
        r"^(what is|calculate|compute|find)\s+",
        "", t
    ).strip()

    m = re.search(r"(.+?) percent of (.+)", t)

    if m:
        a, b = to_int(m.group(1)), to_int(m.group(2))
        if a is not None and b is not None:
            return ("percent", a, b)

    m = re.search(r"square root of (.+)", t)

    if m:
        a = to_int(m.group(1))
        if a is not None:
            return ("sqrt", a, 0)

    m = re.search(r"(.+?) squared", t)

    if m:
        a = to_int(m.group(1))
        if a is not None:
            return ("squared", a, 0)

    m = re.search(
        r"(.+?) to the power (?:of )?(.+)", t
    )

    if m:
        a, b = to_int(m.group(1)), to_int(m.group(2))
        if a is not None and b is not None:
            return ("power", a, b)

    patterns = [
        (r"\b(?:add|sum of)\s+(.+?)\s+(?:and|to)\s+(.+)", "plus"),
        (r"\bsubtract\s+(.+?)\s+from\s+(.+)", "minus"),
        (r"\bmultiply\s+(.+?)\s+(?:by|and|with)\s+(.+)", "times"),
        (r"\bdivide\s+(.+?)\s+by\s+(.+)", "divided by")
    ]

    for pattern, op in patterns:
        m = re.search(pattern, t)

        if m:
            a = to_int(m.group(1))
            b = to_int(m.group(2))

            if a is not None and b is not None:
                if op == "minus":
                    return (op, b, a)
                return (op, a, b)

    m = re.search(
        r"(.+?)\s+(plus|minus|times|multiplied by|divided by)\s+(.+)",
        t
    )

    if m:
        a = to_int(m.group(1))
        b = to_int(m.group(3))

        if a is not None and b is not None:
            return (m.group(2), a, b)

    return None


# ---------- COMMAND UNDERSTANDING ----------

def parse(t):
    t = normalize(t)

    if re.search(
        r"\b(stop listening|exit|quit|shut down|goodbye)\b", t
    ):
        return "exit", None

    if re.search(r"\b(help|what can you do|commands)\b", t):
        return "help", None

    m = re.match(r"(?:say|repeat|speak) (.+)", t)

    if m:
        return "say", m.group(1)

    m = re.search(
        r"\b(wifi|bluetooth|display|sound|location|battery|airplane) settings?\b",
        t
    )

    if m:
        return "settings", m.group(1)

    if re.search(r"\b(torch|flashlight|flash)\b", t) or re.search(
        r"\blight (on|off)\b", t
    ):
        return "torch", not bool(
            re.search(r"\b(off|disable|close|stop)\b", t)
        )

    m = re.search(
        r"remind me in (.+?) (second|seconds|minute|minutes|hour|hours)\s*(?:to|that)?\s*(.*)",
        t
    )

    if m:
        n = to_int(m.group(1))
        if n:
            return "remind", (
                n * unit(m.group(2)),
                m.group(3) or "your reminder"
            )

    m = re.search(
        r"timer (?:for )?(.+?) (second|seconds|minute|minutes|hour|hours)",
        t
    )

    if m:
        n = to_int(m.group(1))
        if n:
            return "timer", n * unit(m.group(2))

    if "coin" in t:
        return "coin", None

    if re.search(r"\b(roll|dice|die)\b", t):
        return "dice", None

    if "what day" in t:
        return "day", None

    if re.search(r"\b(date|today)\b", t):
        return "date", None

    if "time" in t:
        return "time", None

    if "battery" in t or "charging" in t:
        return "battery", None

    if re.search(r"\b(storage|free space)\b", t):
        return "storage", None

    if "volume" in t or re.search(r"\b(louder|quieter)\b", t):
        n = to_int(t)

        if re.search(r"\b(max|full)\b", t):
            return "volume", ("pct", 100)

        if "mute" in t:
            return "volume", ("pct", 0)

        if re.search(r"\b(up|increase|raise|louder)\b", t):
            return "volume", ("delta", 2)

        if re.search(r"\b(down|decrease|lower|reduce|quieter)\b", t):
            return "volume", ("delta", -2)

        if n is not None:
            return "volume", ("pct", min(n, 100))

    if "brightness" in t:
        n = to_int(t)

        if n is not None:
            return "brightness", min(n, 100)

        if re.search(r"\b(up|increase|max)\b", t):
            return "brightness", 90

        if re.search(r"\b(down|decrease|dim|low)\b", t):
            return "brightness", 20

    if "wifi" in t:
        if re.search(r"\b(off|disable)\b", t):
            return "wifi", False

        if re.search(r"\b(on|enable)\b", t):
            return "wifi", True

    if re.search(r"\b(take|click) (a )?(photo|picture|selfie)\b", t):
        return "photo", None

    if "vibrate" in t:
        return "vibrate", None

    if "clipboard" in t:
        return "clipboard", None

    if re.search(r"\b(read|show|my) (my )?notes\b", t):
        return "readnotes", None

    m = re.match(
        r"(?:take a note|make a note|note down|note|remember)(?: that)? (.+)",
        t
    )

    if m:
        return "note", m.group(1)

    m = re.match(
        r"(?:send )?(?:a )?(?:text|message|sms) (?:to )?(.+?) (?:saying|that says|say) (.+)",
        t
    )

    if m:
        return "sms", (m.group(1), m.group(2))

    mm = parse_math(t)

    if mm:
        return "math", mm

    if "joke" in t:
        return "joke", None

    if "fact" in t:
        return "fact", None

    if re.search(r"\bwhere am i\b|\bmy location\b", t):
        return "location", None

    if re.search(r"\b(who are you|your name)\b", t):
        return "hello", None

    if re.match(r"(hi|hello|hey)\b", t):
        return "hello", None

    m = re.match(r"(call|dial|phone) (.+)", t)

    if m:
        return "call", m.group(2)

    m = re.match(r"(open|launch|start|run) (.+)", t)

    if m:
        return "open", m.group(2)

    return "unknown", None


# ---------- DEVICE CONTROLS ----------

def set_volume(kind, val):
    code, out, err = run(["termux-volume"], timeout=10)

    if code != 0 or not out:
        return f"Volume control failed. {err}"[:120]

    try:
        streams = json.loads(out)
    except ValueError:
        return "Volume control is not supported"

    m = next(
        (s for s in streams if s["stream"] == "music"),
        None
    )

    if not m:
        return "No music stream found"

    mx = m["max_volume"]

    v = round(val * mx / 100) if kind == "pct" else m["volume"] + val
    v = max(0, min(mx, v))

    run(["termux-volume", "music", str(v)])

    return f"Volume {round(v * 100 / mx)} percent"


def launch_settings(action):
    code, out, err = run([
        "am", "start", "--user", "0", "-a", action
    ], timeout=10)

    return code == 0 and "Error" not in out + err


# ---------- APP LAUNCHER ----------

def find_app(name):
    name = re.sub(
        r"\b(the|app|application|please|for me|alone)\b",
        "", name
    ).strip()

    name = name.strip()

    keys = {k.replace(" ", ""): k for k in LAUNCH}

    cleaned = name.replace(" ", "")

    if cleaned in keys:
        return keys[cleaned]

    hit = difflib.get_close_matches(
        cleaned, list(keys), n=1, cutoff=0.72
    )

    return keys[hit[0]] if hit else None


def launch_package(packages):
    for package in packages:

        # Try the Android launcher activity
        code, out, err = run([
            "monkey", "-p", package,
            "-c", "android.intent.category.LAUNCHER", "1"
        ], timeout=12)

        combined = (out + " " + err).lower()

        if code == 0 and "no activities found" not in combined:
            if "error" not in combined:
                return True

        # Alternative Android launch method
        code, out, err = run([
            "am", "start",
            "-a", "android.intent.action.MAIN",
            "-c", "android.intent.category.LAUNCHER",
            "-p", package
        ], timeout=10)

        if code == 0 and "Error" not in out + err:
            return True

    return False


def open_app(name):
    kind, val = LAUNCH[name]

    if kind == "package":
        if launch_package(val):
            return True

        # Camera fallback
        if name == "camera":
            code, out, err = run([
                "am", "start", "-a",
                "android.media.action.IMAGE_CAPTURE"
            ], timeout=10)

            return code == 0 and "Error" not in out + err

        return False

    if kind == "view":
        attempts = [
            [
                "am", "start", "--user", "0",
                "-a", "android.intent.action.VIEW",
                "-d", val
            ],
            ["termux-open-url", val]
        ]

        for cmd in attempts:
            code, out, err = run(cmd, timeout=10)

            if code == 0 and "Error" not in out + err:
                return True

    return False


# ---------- CONTACTS ----------

def find_contact(name):
    code, out, err = run(
        ["termux-contact-list"], timeout=15
    )

    try:
        contacts = [
            c for c in json.loads(out)
            if c.get("number")
        ]
    except (ValueError, TypeError):
        return None, None, "I cannot read contacts. Check permission."

    names = [c["name"].lower() for c in contacts]

    hit = difflib.get_close_matches(
        name.lower(), names, n=1, cutoff=0.6
    )

    if not hit:
        return None, None, f"No contact named {name}"

    index = names.index(hit[0])

    return (
        hit[0],
        contacts[index]["number"],
        None
    )


# ---------- TIMERS ----------

def start_later(secs, msg):
    def fire():
        run(["termux-vibrate", "-d", "1500"])
        say(msg)

    threading.Timer(secs, fire).start()


# ---------- COMMAND EXECUTION ----------

def act(cmd, arg):
    now = datetime.datetime.now()

    if cmd == "help":
        print(HELP_TEXT)
        return "Here are my available commands."

    if cmd == "hello":
        return "Hello. I am Edith, your personal voice assistant."

    if cmd == "say":
        return arg

    if cmd == "time":
        return "It is " + now.strftime("%I:%M %p")

    if cmd == "date":
        return "Today is " + now.strftime("%A, %d %B %Y")

    if cmd == "day":
        return "Today is " + now.strftime("%A")

    if cmd == "joke":
        return random.choice(JOKES)

    if cmd == "fact":
        return random.choice(FACTS)

    if cmd == "coin":
        return "It is " + random.choice(["heads", "tails"])

    if cmd == "dice":
        return f"You rolled a {random.randint(1, 6)}"

    if cmd == "torch":
        code, out, err = run(
            ["termux-torch", "on" if arg else "off"],
            timeout=10
        )

        if code != 0:
            return f"Torch failed. {err or out}"[:120]

        return "Torch on" if arg else "Torch off"

    if cmd == "battery":
        code, out, err = run(
            ["termux-battery-status"], timeout=10
        )

        if code != 0 or not out:
            return f"Battery check failed. {err}"[:120]

        try:
            b = json.loads(out)
            status = str(
                b.get("status", "unknown")
            ).lower().replace("_", " ")

            return (
                f"Battery is {b['percentage']} percent, {status}"
            )
        except (ValueError, KeyError):
            return "Could not read battery information"

    if cmd == "storage":
        free = shutil.disk_usage(HOME).free / 1e9
        return f"{free:.1f} gigabytes of storage are free"

    if cmd == "volume":
        return set_volume(*arg)

    if cmd == "brightness":
        code, out, err = run([
            "termux-brightness",
            str(arg * 255 // 100)
        ], timeout=10)

        if code != 0:
            return f"Brightness failed. {err or out}"[:120]

        return f"Brightness {arg} percent"

    if cmd == "wifi":
        code, out, err = run([
            "termux-wifi-enable",
            "true" if arg else "false"
        ], timeout=10)

        if code != 0:
            return f"Wifi control failed. {err or out}"[:120]

        return "Wifi on" if arg else "Wifi off"

    if cmd == "settings":
        if launch_settings(SETTINGS[arg]):
            return f"Opening {arg} settings"

        return f"Could not open {arg} settings"

    if cmd == "photo":
        filename = f"{HOME}/photo{int(time.time())}.jpg"

        code, out, err = run([
            "termux-camera-photo",
            "-c", "0", filename
        ], timeout=20)

        return (
            "Photo saved"
            if code == 0
            else f"Photo failed. {err}"[:120]
        )

    if cmd == "vibrate":
        run(["termux-vibrate", "-d", "500"])
        return "Vibrating"

    if cmd == "clipboard":
        code, out, err = run(
            ["termux-clipboard-get"], timeout=10
        )

        return (
            "Clipboard says: " + out[:200]
            if out else "The clipboard is empty"
        )

    if cmd == "timer":
        start_later(arg, "Timer finished")
        return f"Timer set for {arg} seconds"

    if cmd == "remind":
        secs, msg = arg
        start_later(secs, f"Reminder: {msg}")
        return f"I will remind you in {secs} seconds"

    if cmd == "note":
        with open(NOTES, "a") as f:
            f.write(
                f"{now:%Y-%m-%d %H:%M}  {arg}\n"
            )

        return "Note saved"

    if cmd == "readnotes":
        if not os.path.exists(NOTES):
            return "You have no notes"

        with open(NOTES) as f:
            lines = f.read().strip().splitlines()[-3:]

        return "Your latest notes: " + ". ".join(
            line[18:] for line in lines
        )

    if cmd == "math":
        op, a, b = arg

        try:
            if op == "plus":
                r = a + b
            elif op == "minus":
                r = a - b
            elif op in ("times", "multiplied by"):
                r = a * b
            elif op == "divided by":
                r = a / b
            elif op == "percent":
                r = a * b / 100
            elif op == "sqrt":
                r = math.sqrt(a)
            elif op == "squared":
                r = a * a
            elif op == "power":
                if abs(b) > 20:
                    return "That power is too big"
                r = a ** b
            else:
                return "I could not do that math"

        except ZeroDivisionError:
            return "I cannot divide by zero"

        except (ValueError, OverflowError):
            return "I cannot calculate that"

        r = int(r) if float(r).is_integer() else round(r, 2)

        return f"The answer is {r}"

    if cmd == "location":
        code, out, err = run([
            "termux-location", "-p", "gps", "-r", "once"
        ], timeout=35)

        try:
            d = json.loads(out)

            return (
                f"Latitude {d['latitude']:.4f}, "
                f"longitude {d['longitude']:.4f}"
            )

        except Exception:
            return "Could not get a location fix. Try near a window."

    if cmd == "call":
        n, num, e = find_contact(arg)

        if e:
            return e

        run(["termux-telephony-call", num])
        return f"Calling {n}"

    if cmd == "sms":
        who, body = arg
        n, num, e = find_contact(who)

        if e:
            return e

        say(f"Send to {n}: {body}. Say yes to confirm.")

        if "yes" in listen().split():
            code, out, err = run([
                "termux-sms-send", "-n", num, body
            ], timeout=20)

            return (
                "Message sent"
                if code == 0
                else f"Could not send. {err}"[:100]
            )

        return "Cancelled"

    if cmd == "open":
        name = find_app(arg)

        if not name:
            return f"I do not know the app {arg}"

        if open_app(name):
            return f"Opening {name}"

        return (
            f"Could not open {name}. "
            "The app may have a different Android package name."
        )

    return "Sorry, I did not understand"


# ---------- COMMAND LOGGING ----------

def log(heard, cmd, reply):
    try:
        with open(LOG, "a") as f:
            f.write(
                f"{datetime.datetime.now():%Y-%m-%d %H:%M:%S} "
                f"| {heard} | {cmd} | {reply}\n"
            )
    except OSError:
        pass


# ---------- MAIN E.D.I.T.H. ----------

def main():
    run(["termux-wake-lock"])

    print("\n================================")
    print("       E.D.I.T.H. ONLINE")
    print("   Electronic Digital Assistant")
    print("================================")

    print(
        "Mode:",
        "AUTO - say Edith first"
        if AUTO else
        "PUSH - press Enter and speak"
    )

    say("Edith is ready")

    while True:

        if not AUTO:
            try:
                input(
                    "\nPress ENTER, wait for mic popup, then speak: "
                )
            except (KeyboardInterrupt, EOFError):
                break

        text = listen()

        if not text:
            print("Nothing heard")
            continue

        print("Heard:", text)

        cmd_text, woke = strip_wake(text)

        if AUTO and not woke:
            continue

        if AUTO and not cmd_text:
            say("Yes?")
            cmd_text, _ = strip_wake(listen())

        try:
            cmd, arg = parse(cmd_text)

            if cmd == "exit":
                say("Goodbye")
                break

            reply = act(cmd, arg)

        except Exception as e:
            cmd = "error"
            reply = "That command crashed"
            print("ERROR:", repr(e))

        log(cmd_text, cmd, reply)
        say(reply)


if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\nE.D.I.T.H. offline.")
EOF

python ~/voice.py