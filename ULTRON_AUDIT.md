# ULTRON_AUDIT.md: B.E.A.I. source of truth

Technical audit of OpenUltron, dated 26 December 2026. The audit changed nothing in the source tree.

## Working rules

1. Read this document before making any code change, and refer to its findings.
2. Do not repeat the audit. Extend or correct this file as new findings are verified.
3. Record every architectural decision in the decision log below.
4. Do not modify the original `ultron/` source files without the owner's explicit approval.
5. Preserve OpenUltron's original implementation and functionality.
6. Keep "read in code", "tests passed" and "run end to end" separate. Never claim a feature works because a README says so.

## Decision log

| Date | Decision or approval | Status |
|---|---|---|
| 2026-12-26 | Keep this file in the repository root as the project reference | Approved |
| 2026-12-26 | Leave original `ultron/` files unmodified unless explicitly approved | In force |
| 2026-12-26 | Import the genuine OpenUltron project on a new branch | **Proposed, not approved** |

## Open questions

- PC operating system, RAM and GPU?
- Which "Voice Studio" product is meant?
- Will an always-on machine hold synced memory?

## Key conclusions

1. **`ultron/` is not the OpenUltron application.** It holds 5 small Python modules, a README, a licence, a packaging file and 5 screenshots. There is no assistant, server, interface, speech or mobile code.
2. **It appears to come from an impostor repository.** The files match `Open-Ultron/OpenUltron` (created 16 December 2026). Its homepage downloads a ZIP containing one unsigned, 115 MB, 32-bit self-extracting `.exe` (7-Zip SFX stub). The genuine project's releases ship no Windows `.exe`. **Treat it as malware.** It was not executed, so its behaviour is unproven. Anyone who ran it should disconnect the PC, run a full antivirus scan, then change passwords and API keys from a clean device.
3. **The genuine project is `codeWithNitish01/OpenUltron`** (Apache 2.0, built on Stanford's OpenJarvis, about 2,400 files). It contains the voice assistant, memory, Android app and PC link.

The five Python files in `ultron/` contain no network, file-writing or process-launching code.

## Scope and confidence

| Source | What was done |
|---|---|
| `sivamoorthy001/BEAI-v1`, commit `d6d0188` | Every code and text file read, screenshots 1 and 2 viewed, diagnostics run, install attempted |
| `codeWithNitish01/OpenUltron`, commit `efb78ed` | Targeted reading of dependencies, routing, memory, voice, authentication and phone link; selected tests run on Linux with Python 3.12 |

The genuine project was **not** audited line by line. The full app was not run, no microphone was used and no phone was paired.

## 1. Architecture

Current `ultron/` folder:

```
cli.py (status | orb)
  |-- omniroute.py   picks a URL from a fixed list (sends nothing)
  |-- orb_state.py   returns numbers from a lookup table (draws nothing)
  '-- voice_id.py    cosine similarity on hard-coded vectors (hears nothing)
  --> prints JSON
```

Genuine OpenUltron:

```
 PC
  Mic -> wake word + faster-whisper --.
  HUD (React; browser speech) --------+--> FastAPI server on 127.0.0.1
  Telegram ---------------------------'          |
                                        ultron_brain.py
                                        |      |        |
                                     tools   memory    model
                                     (PC,   (SQLite,   |-- OmniRoute or one cloud provider
                                     web,    JSONL)    '-- on failure: Ollama (no tools)
                                     mail)
                                          |
                              reply -> Edge TTS or offline OS voice

 PHONE (Android)
  Linked:     app --Tailscale HTTPS + pairing key--> PC server
  Standalone: app --> own cloud keys, or Gemma on the phone
```

### Key files in the genuine project

| Path | Role |
|---|---|
| `src/ultron/server/app.py` | Server assembly and middleware |
| `src/ultron/server/ultron_brain.py` | Model routing, fallback, tools, chat history routes |
| `src/ultron/server/assistant_tools.py` | Remembered facts, reminders |
| `src/ultron/server/auth_middleware.py` | Optional API-key authentication |
| `src/ultron/phone_link.py` | Phone pairing and Tailscale link |
| `src/ultron/memory/` | Automatic fact extraction and JSONL store |
| `src/ultron/ultron_voice.py` | Edge TTS voice and audio effect |
| `src/ultron/ultron_desktop.py` | Tray app, wake word, offline voice |
| `frontend/src/pages/UltronPage.tsx` | HUD and browser speech recognition |
| `frontend/src/lib/phone.ts` | Phone history queue and sync |
| `frontend/src/lib/skills.ts` | Standalone phone memory |

## 2. `ultron/` file by file

| File | What it really does |
|---|---|
| `README.md` | Describes a full assistant that is not in the folder. Links to a `files/openultron_core/` path that does not exist. |
| `LICENSE` | MIT, under a random username. The genuine project is Apache 2.0 with a NOTICE file. |
| `pyproject.toml` | Package `openultron-core` 1.1.0, Python 3.11+, no dependencies. **Installation fails**: setuptools finds both `Screenshots` and `openultron_core` in a flat layout. |
| `openultron_core/__init__.py` | Re-exports names from the three modules below. |
| `openultron_core/cli.py` | Entry point. Prints a status report using made-up voice vectors. Runs with `python -m openultron_core.cli`. |
| `openultron_core/omniroute.py` | Static endpoint list. `healthy` defaults to true and is never checked. `redaction_enabled` is only a flag; no redaction code exists. |
| `openultron_core/orb_state.py` | Maps event names to three numbers. No WebGL. |
| `openultron_core/voice_id.py` | Cosine similarity with a 0.78 threshold. No audio capture or embedding model. |
| `Screenshots/images1-5.png` | Images only. The two viewed show the genuine project's interface. |

Outside `ultron/`, `personality/BEAI_PERSONALITY.md` defines Bee. No code loads it.

## 3. Dependencies and integrations (genuine project)

The current `ultron/` copy needs only Python 3.11+. The rest of this section is the genuine project.

| Item | Version or detail | Needed? |
|---|---|---|
| Python | 3.11 to 3.13 | Mandatory |
| uv, Node.js | Node 22.22+ | Mandatory for the documented PC install |
| Core packages | aiohttp 3.14.4+, httpx 0.27+, openai 1.30+, requests 2.33+, websockets 15+, psutil 5.9+, datasets 5.0.1+, python-telegram-bot 22.8+ and others | Mandatory |
| `server`, `desktop` extras | FastAPI, uvicorn, pydantic, faster-whisper, sounddevice, soundfile, numpy | Mandatory for the voice app |
| `ultron-desktop` extra | openwakeword, edge-tts, pystray, pillow, calendar libraries | Tray app and wake word |
| `browser` extra | playwright, uiautomation (Windows) | Browser and PC control |
| `voice` extra | kokoro, plus espeak-ng | Optional local TTS |
| Ollama | Default model `qwen3.5:2b`, port 11434 | Offline answers |
| OmniRoute | Port 20128 | Optional; a direct provider also works |
| Cloud AI | NVIDIA, OpenRouter, Gemini, OpenAI, Claude, GLM, DeepSeek, custom | One of these, or Ollama |
| Rust toolchain | Builds `openjarvis_rust` | SQLite document search |
| Tailscale | Both devices, same account | Phone link only |
| Internet services | Edge TTS, web search, weather, Gmail, calendar feed, Telegram | Optional by feature |

| Environment variable | Purpose |
|---|---|
| `ULTRON_PROVIDER`, `ULTRON_API_BASE`, `ULTRON_BRAIN_MODEL`, `ULTRON_CLOUD_MODEL` | Model choice |
| `NVIDIA_API_KEY`, `OPENROUTER_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `ZAI_API_KEY`, `DEEPSEEK_API_KEY`, `ULTRON_API_KEY`, `OMNIROUTE_API_KEY` | Only the one for the chosen provider |
| `OMNIROUTE_URL`, `OMNIROUTE_LOCAL_FALLBACK`, `OLLAMA_HOST` | Local services |
| `OPENJARVIS_API_KEY` | Server password; off unless set |
| `ULTRON_VOICE`, `ULTRON_PITCH`, `ULTRON_RATE`, `ULTRON_FX` | Voice |
| `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD`, `GOOGLE_CALENDAR_ICS`, `TELEGRAM_BOT_TOKEN` | Integrations |

**Databases:** no database server. SQLite and JSONL files under `~/.openjarvis`.

**Operating system and hardware:** Windows 10/11 is the main target, with some Linux and macOS code. The phone app is Android arm64. Voice needs a mic and speaker. The project suggests 6 GB or more of phone memory for on-device Gemma (2.5 GB download). No tested PC minimum was found.

## 4. Feature verification

Classes: **Verified** (in code), **Config** (implemented, needs external setup), **Partial**, **Missing**, **Investigate**.

| Advertised feature | Current `ultron/` | Genuine project |
|---|---|---|
| Voice assistant, HUD, server | Missing | Config; not run end to end |
| Wake word, local speech-to-text | Missing | Config; code present, not run |
| Voice ID | Partial (similarity maths only) | Config; tests: 10 passed, 1 skipped |
| Neural orb | Missing (lookup table) | Investigate; seen in screenshots, not run |
| Cloud model routing | Partial (picks a string) | Config; provider tests: 9 passed |
| Offline fallback | Partial (no network calls) | Config; local-model tests: 8 passed |
| Instant PC commands, Pilot | Missing | Investigate |
| Long-term memory | Missing | Verified in code |
| Redaction, spoken confirmations | Missing | Code present, not stress-tested |
| Gmail, calendar, Telegram | Missing | Config; not tested |
| Android app | Missing | Config; not run |
| Phone pairing | Missing | Config; tests: 7 passed |

Owner lock tests: 3 passed. In a combined run, 40 memory and retrieval tests failed (218 passed, 31 skipped) because the `openjarvis_rust` extension was not built.

**Offline fallback behaviour:** there is no connectivity detector. The brain tries the cloud and on an error calls Ollama **without tools**. Offline answers need Ollama installed with the model pulled, and are less capable.

## 5. Mobile access

| Question | Answer |
|---|---|
| How does the phone connect? | `tailscale serve` forwards the PC's private HTTPS address to the local server. A QR code carries the address and pairing key. |
| LAN, internet, tunnel or cloud? | A private encrypted network (tailnet) that works across the internet. No public exposure and no project cloud server. |
| Must the PC and backend stay on? | For linked mode and Telegram, yes. Otherwise the phone works standalone. |
| Full assistant or remote control? | A full assistant interface. Standalone mode lacks some PC features; calendar and Gmail need the PC. |
| Do conversations persist across devices? | Yes for chat history: the phone queues lines and uploads them on reconnect. |
| Does memory persist across devices? | **Only while linked.** Standalone memories (last 50) stay in the phone app's storage and are not merged into the PC's memory. |
| Authentication and encryption? | A pairing key on every off-PC request. Encryption comes from Tailscale. |
| iPhone? | No app. |

### Known issue: likely history data loss

Found by reading code; **not reproduced**. The phone queues up to 400 history lines and `flushQueue` in `phone.ts` sends them in one request. `ultron_history_add` in `ultron_brain.py` stores only the first 200 and returns success, after which the phone deletes the whole queue. A long offline spell (over about 100 exchanges) would lose the newest lines.

## 6. Security and privacy

**Good:** the server is addressed locally by default; Ultron routes check the Origin and Host headers; off-PC requests need the pairing key; keys are compared in constant time; the project says Android keys use the Keystore; analytics is off by default.

**Risks, highest first:**

1. The impostor download described above.
2. No server password by default, so other programs on the PC can call an API that can control the PC.
3. The pairing key is stored as plain text, is shared by all phones and does not expire.
4. Linking copies AI keys to the phone. Unpairing does not remove those copies; replace the keys if a phone is lost.
5. The assistant reads web pages and mail and can act on the PC, so hidden instructions in that content are a risk. Confirmation gates reduce it; they were not tested.
6. Redaction is pattern-based and will not catch everything private. Memories are sent with requests to the cloud model.
7. Keys, chat history and memory are local files; no encryption was seen for history or facts.

**Where data leaves the device:**

- Request text and remembered facts go to the chosen AI provider.
- Reply text goes to Microsoft for the default voice. The tray's "Private voice" setting avoids this.
- The HUD uses the browser's speech recognition when available, which normally sends audio to the browser maker. The project's on-PC speech claim holds for the tray listener, not necessarily the HUD.

## 7. Missing for B.E.A.I.

| Requirement | Existing in genuine project | Gap |
|---|---|---|
| Local inference | Ollama | Pick and test a model for the hardware |
| Cloud AI when appropriate | Several providers | Rules for when to use it |
| Automatic offline fallback | On cloud failure | Tools offline, clearer status, testing |
| Persistent conversation memory | History file | Use and search past chats reliably |
| Long-term personal memory | SQLite facts, plus a separate automatic fact store | Unify; add view, edit, delete and encryption |
| Female voice | Default is a deep male voice with metallic effect | Mostly settings: for example `en-US-AriaNeural`, neutral pitch and rate, `ULTRON_FX=0`. Check offline and phone voices too. |
| Bee personality | Built-in Ultron persona | Load `BEAI_PERSONALITY.md` |
| Voice Studio | Not found in the files examined | An adapter; product not yet identified |
| Speech recognition | faster-whisper, browser, Android | Choose private paths |
| Bumblebee-inspired interface | Orb and humanoid | Design later |
| Independent mobile access | Standalone mode | Full memory and tools without the PC |
| Synchronized memory | Chat history only | Two-way memory sync with conflict handling |
| Privacy and user control | Partial | Export, delete, encryption, a data-flow setting |

## 8. Roadmap (not yet approved)

0. **Safety.** Use nothing from `Open-Ultron`. Scan any PC that ran its download.
1. **Correct the foundation.** On a new branch, import a pinned release or commit of the genuine project with LICENSE and NOTICE intact. Current files stay untouched until the owner decides.
2. **Baseline.** Install it unchanged, build the Rust extension, run all tests and record results here.
3. **Bee.** Apply personality and female voice, by settings first.
4. **Offline.** Test the Ollama fallback with the network off.
5. **Memory.** Design one store with encryption and user controls; fix the history upload limit.
6. **Sync and mobile.** Decide where shared memory lives, then build sync.
7. **Voice Studio.** Add it behind the existing speech interface.
8. **Interface.** Start only after the above is stable.

## 9. Compatibility problems and risks

- **Fast-moving source:** the genuine repo was created on 28 November 2026 and had commits on the audit date. Pin a version and merge updates deliberately.
- **Large central file:** `ultron_brain.py` is about 3,500 lines; careless edits can break many features.
- **Renaming:** changing internal names such as `ultron` or `.openjarvis` could break imports, stored data and phone pairing. Change only user-visible names at first.
- **Free AI tiers and model names** change; do not depend on one.
- **Small local models** are weaker and slower, especially without a good GPU.
- **Independent access and synced memory conflict:** with the PC off, sync needs something else that is always on.
- **Public release:** Ultron and Bumblebee are names tied to others' franchises. Consider original branding.
