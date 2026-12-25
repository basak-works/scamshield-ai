# 🛡️ ScamShield AI — Stop the scam before you tap

**Paste a suspicious message. Get an explainable 0–100 risk verdict, the exact highlighted evidence, and a one-tap family warning card. Plus an “AI or Real?” checker for text, images and video. 100% on-device, offline, free, in English · বাংলা · हिन्दी.**

Built by **Rajesh Basak** (BSc Computer Science, Ranaghat College) for **SLAY HACKS 2026**.

## The problem
Every day, families — especially parents and elders on a single low-end phone — receive WhatsApp/SMS messages that look official: *“Your bank account will be blocked today, update KYC, share OTP.”* Job scams, lottery fraud, delivery-fee traps, electricity-cut threats, and now AI voice clones of children begging for urgent money. One tap, one OTP, and a lifetime of savings is gone. Existing help arrives *after* the money leaves. ScamShield intervenes in the 10 seconds **before** the tap.

## What it does
### 🛡️ Scam Check
- **Trilingual red-flag NLP** — 14 manipulation-pattern families (OTP/PIN theft, urgency/panic, account-block threats, advance fees, UPI push, secrecy demands, too-good rewards, impersonation, data harvesting, remote-access apps, family-emergency/voice-clone, job/investment bait…) detected in **English, Bengali and Hindi**, script and romanised.
- **Lookalike-link forensics** — brand-in-domain tricks (`sbi-kyc-verify.xyz`), raw-IP links, punycode, shorteners, high-abuse TLDs, bait paths, hyphen/deep-subdomain patterns.
- **Explainable risk gauge (0–100, capped at 97 — never fake certainty)** — every point listed with the exact phrase that triggered it, highlighted in the original message.
- **Safe next steps + family warning** — plain-language actions, cybercrime helpline (1930 / cybercrime.gov.in), a beautiful 1200×630 share card and one-tap WhatsApp warning text.
- **Scam pattern library** — 8 labelled real-style examples (fictional details): bank KYC, job, lottery, delivery, family voice-clone, electricity, Bengali KYC, and a genuine bank alert so families learn what *safe* looks like.
- **Voice input, drag-&-drop .txt, local history, trilingual UI, offline PWA** — messages never leave the device.

### 🤖 AI or Real?
- **Text stylometry** — sentence-length burstiness (CV), type-token vocabulary diversity, repeated openings, flat punctuation, formal-register density, and 15 AI-phrase patterns across EN/BN/HI (“delve into”, “আজকের আধুনিক যুগে”, “आज के आधुनिक दौर में”…).
- **Image forensics** — EXIF/camera metadata presence, AI-generator tags (Midjourney, DALL·E, Stable Diffusion, C2PA…), PNG text chunks, generator-typical dimensions, canvas noise/edge/colour statistics. Works for photos, screenshots, signatures and document scans.
- **Video checks (lightweight)** — container/encoder strings, duration/resolution, sampled-frame brightness/noise consistency; graceful handling of unsupported files.
- **Honest by design** — probability-style estimate with every signal explained, shareable result card, and clear “estimate, not proof” limits in the UI.

## AI implementation (no API keys, fully on-device)
| Component | Technique |
|---|---|
| Scam phrase detection | Weighted multi-pattern NLP rule engine, 3 languages, evidence-span highlighting |
| URL analysis | Structural heuristics: brand embedding, TLD risk, punycode/IP/shortener, bait lexicon |
| Risk model | Transparent additive scoring with safe-signal offsets; capped below certainty |
| Text authenticity | Burstiness (sentence-length CV), TTR, repetition, register & phrase-pattern stylometry |
| Image authenticity | Metadata string forensics + canvas Laplacian-noise / edge-density / colour-bucket statistics |
| Video authenticity | Container-string scan + sampled-frame statistical consistency |

Deterministic, explainable, private — **responsible AI for people who cannot afford cloud tools and should never upload a bank message to a server.**

## Try it
Open `index.html` (or the live demo), tap **“10-second live demo”**, then explore the scam library and the **AI or Real?** tab. Add `?demo=1&ex=kyc` / `?view=ai` for deep links. No build step, no dependencies, no sign-up — one self-contained file, works offline.

## Tech stack
Vanilla HTML5/CSS3/JavaScript, Canvas 2D (statistics + share cards), Web Speech API, File API, localStorage, inline PWA manifest. No frameworks, no external assets, no copyrighted material; all examples are original and fictional.

## Tested
Headless Chromium desktop + mobile; all 8 scam examples verdict correctly (genuine alert passes safe — no false positive); AI-style vs human-style text separated; smooth 1024×1024 generated-style image flagged, noisy photo passed; video metadata/frame path exercised; empty/huge (50k chars, ~6 ms)/unsupported-file edge cases handled; zero console errors.

## Honest limits
Pattern/statistical detection can be evaded and metadata is often stripped by forwarding. Scores are **risk estimates to prompt verification**, never proof and never a verdict on a person.

## Roadmap
Screenshot OCR ingestion · regional-language expansion · community scam-pattern updates · elder-mode extra-large UI · bank-verified sender registry.

## Licence
Original hackathon project by Rajesh Basak. Free to learn from; please credit if reused.
