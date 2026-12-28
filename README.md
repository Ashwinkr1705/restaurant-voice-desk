# 🍽️ Restaurant Voice Desk

**Staff speak one sentence. It becomes a tracked task. Nothing gets forgotten at peak hour.**

A real-time, voice-first task system for small restaurants — designed around one hard constraint: **staff don't use phones during service, because looking at a phone slows work when customers crowd.**

![Status](https://img.shields.io/badge/status-working%20demo-brightgreen)
![Stack](https://img.shields.io/badge/demo-single%20HTML%2FJS-blue)
![Voice](https://img.shields.io/badge/voice-Tamil%20%7C%20Tanglish%20%7C%20English-orange)

---

## The problem — a normal peak evening

My brother runs a small restaurant: 4 kitchen staff, 2 waiters, 1 cashier, and exactly **one computer at the billing counter**. At peak hour, every instruction lives in someone's head or gets shouted across the room:

- *"Table 3, less spicy, no onion!"* — shouted once, forgotten twice.
- *"Paneer mudinjiduchu!"* (Paneer is finished) — but waiters keep taking paneer orders for the next 20 minutes.
- *"Table 5 ready!"* — food sits at the pass while the waiter is three tables away.
- *"Table 2 bill venum"* (Table 2 wants the bill) — the cashier never hears it.

Guest-facing booking bots and phone apps don't fix this. The staff side is the bottleneck, and phones are banned by reality, not by policy.

## The solution

**Fixed voice points, not phones.** One big button + mic + speaker at the kitchen pass and on the waiter path near billing. Press, speak one sentence in Tamil / Tanglish / English, done. The billing computer turns speech into a **live task board** and speaks alerts back.

| Staff says | System does |
|---|---|
| "Table 5 no onion, urgent" | 🔴 Urgent task for Kitchen, timer starts, alert spoken |
| "Paneer mudinjiduchu" | 🟠 Paneer flagged OUT OF STOCK at billing until it's back |
| "Table 5 order ready" | 🟢 Waiter alerted; task waits for one-tap acknowledgement |
| "Table 2 bill venum" | 🧾 Cashier sees bill request with waiting time counting up |
| "Table 4 romba neram wait pandranga" | 🔴 Marked urgent; repeats if ignored for 2 minutes |

**Design rule:** one press + one sentence must be faster than shouting — or staff won't use it.

## ▶️ Run the demo (30 seconds)

No install, no API key.

```bash
git clone https://github.com/Ashwinkr1705/restaurant-voice-desk.git
cd restaurant-voice-desk
# open index.html in Chrome/Edge (voice input), or serve it:
npx serve .
```

1. Press **SPEAK** and say *"Table 5 no onion, urgent"* — or tap any example chip.
2. Watch it land in the right column with table, need, owner, urgency and a live timer.
3. Hit **Load peak-hour demo** to simulate a rush.
4. Acknowledge / Mark Done with one tap. Urgent tasks repeat their spoken alert if ignored for 2 minutes.

> Voice input uses the browser Web Speech API (Chrome/Edge). Typing and example chips work everywhere — the board behaves identically.

## How it works

```
🎙️ Voice point          🧠 Extraction                 📋 Live board            🔊 Voice back
(button + mic)   ──▶   table · need · urgency  ──▶   Urgent / Pending /  ──▶  spoken alert
 Tamil/Tanglish        owner · type                  Done + timers           + 2-min repeat
```

Every utterance is structured into:

```json
{ "table": "Table 5", "need": "No onion", "urgency": "urgent",
  "owner": "Kitchen", "type": "request", "raw": "Table 5 no onion, urgent" }
```

**This demo** runs extraction locally (`extractTask()` in `index.html`) so anyone can try it with zero setup. That function is the deliberate **extension point**:

```js
// Production swap — same JSON out, board/alerts unchanged:
// 1) Whisper API  → Tamil/Tanglish/English speech-to-text
// 2) LLM call     → structured extraction with the schema above
```

## Tech stack

| Layer | Demo (this repo) | Production roadmap |
|---|---|---|
| Voice input | Web Speech API | Fixed voice points (Raspberry Pi / old tablet + USB mic + button), Whisper STT |
| Understanding | Local extraction rules | LLM structured extraction + Tanglish command set from real service |
| Backend | `localStorage` | Node.js + MongoDB, offline-first sync |
| Board | Single HTML/JS live board | Billing-computer board + optional kitchen TV display |
| Alerts | SpeechSynthesis | Speaker announcements, repeat-if-ignored |

## Features in this demo

- 🎙️ Real-time voice → task (Web Speech API), with text fallback
- 🇮🇳 Tamil / Tanglish / English command understanding (*mudinjiduchu*, *bill venum*, *seekiram*, *romba neram wait pandranga*)
- 🔴🟡🟢 Urgent / Pending / Done board with live waiting timers
- 🟠 Out-of-stock flagging that clears when stock is back
- 🔊 Spoken alerts + automatic 2-minute repeat for unacknowledged urgent tasks
- 👆 One-tap acknowledge / done — no menus, no login, no typing
- 💾 Board persists across refresh (`localStorage`)
- 🛡️ Human stays in control — the system records and announces; it never messages customers on its own

## Roadmap

- [x] **Phase 1 — Working demo** (this repo): voice → structured task → live board + alerts
- [ ] **Phase 0 — Peak-hour observation**: record every shout/forgotten instruction in a real service; that list becomes the command set
- [ ] **Phase 2 — Whisper + LLM extraction** behind the same `extractTask()` interface; Node.js + MongoDB backend
- [ ] **Phase 3 — Pilot install**: two voice points + billing board in a real restaurant, run during live service
- [ ] **Phase 4 — Measure**: forgotten special instructions, out-of-stock mistakes, ready-to-pickup time, longest table wait
- [ ] **Later**: day-end peak analytics; same engine for small hotels, salons, clinics — only the words change

Pilot hardware estimate: ₹3,000–₹8,000 total. Pricing idea after a free pilot: ₹499–₹999/month per restaurant — one saved table of six covers the month.

## Why this is different

Competitors build guest-facing booking bots and phone apps for funded chains. Almost nobody builds **staff-side, no-phone, vernacular voice** for the small places that run on shouting and memory. That's the wedge.

## Author

**Ashwinkumar S** — Final-year B.Tech CSE (Data Science), SRM IST · Full-stack, analytics & AI · DAG Solutions
[Portfolio](https://ashwinkr1705.github.io/) · [GitHub](https://github.com/Ashwinkr1705) · [LinkedIn](https://www.linkedin.com/in/ashwin-kumar-s-295444288)

*Built after completing NVIDIA's "AI for All: From Basics to GenAI Practice" — because a certificate is only useful if you build something real with it.*
