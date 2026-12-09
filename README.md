# OT Pocket Study

A 10-minutes-a-day study app for **OT / ICS industrial cybersecurity**, built for evenings when you're too tired for a long study session. Available in **English and Turkish** (switch with the button in the top-right corner).

**Live app:** https://burakgorkemyucel.github.io/ot-pocket-study/

## Why

Studying after work fails for two reasons: you're tired, and you don't know where to start. This app removes both: it picks today's lesson for you, keeps each session to about 10 minutes, and turns your phone time into study time.

It also takes a position on AI: **learn what AI can't do for you** (mental models, subnetting, judging what's "normal" in a capture, OT safety priorities), and **use AI for what it already does well** (syntax, scaffolding, translation, practice data), as a tutor, not an answer machine.

## What's inside

| Section | What it does |
|---|---|
| **Today** | Today's lesson, weekly 5-hour goal shown as a water-tank gauge, day streak, a 5-minute "too tired" option |
| **Lessons** | 18 micro-lessons (networking fundamentals → Wireshark → segmentation). Each has 5 steps: explain, try it yourself, explain it in your own words, mini quiz, how to use AI here |
| **Subnet** | Unlimited random subnetting drills (mask, network, broadcast, host range, host count) |
| **Review** | Spaced-repetition flashcards from the lessons you've finished |
| **Plan** | A 12-month roadmap (networking → systems → Python → PLC/SCADA → IEC 62443 → portfolio), each task tagged *learn it yourself*, *AI-assisted* or *build / evidence* |
| **AI** | What to learn yourself vs. leave to AI, six rules, and a copy-ready prompt library (Socratic tutor, Feynman critique, hints-only, lab partner…) |

## Privacy

- No account, no server, no tracking. Progress and notes are stored only in your own browser (`localStorage`).
- To move progress to another device, use **Plan → Move your progress to another device** (copy/paste a backup code).
- The lessons only use fictional or lab examples. Never put your employer's IPs, topology, logs or code into an AI tool or a public repository.

## Run it

It's a single self-contained `index.html` with no build step and no dependencies. Open it in a browser, or host it on GitHub Pages:

1. Upload `index.html` to a public repository.
2. **Settings → Pages → Branch: `main` / `(root)` → Save.**
3. Open the link on your phone and add it to your home screen.

## Roadmap

- [x] Months 1–2: networking fundamentals and Wireshark
- [ ] Month 3: Linux, Windows and virtualisation
- [ ] Month 4: Python and Git
- [ ] Months 5–12: PLC/SCADA, industrial protocols, virtual PLC lab, IEC 62443, risk analysis

## Disclaimer

For learning only. Practise only on systems you own or have written permission to test, preferably an isolated lab. Never run scans or tests on production OT systems.

---

*Türkçe:* Bu uygulama OT/ICS siber güvenlik öğrenmek için günde 10 dakikalık mikro dersler sunar. Sağ üstteki **TR** butonuyla Türkçeye geçebilirsin. İlerleme sadece kendi tarayıcında saklanır.
