# acme-voice-assistant

A cascaded **voice + visual enterprise assistant** for Acme's on-call engineers (Section 16 of the Generative AI FDE Program: multimodal, voice and realtime AI). Priya talks to it, interrupts it, asks it to open a P1, and sends it a screenshot and a 15-second screen recording; Lena and Bob show what it must *not* say aloud. Every latency number it shows is measured. Fictional Acme data only.

```
 mic / audio file ─► VAD + endpointing ─► ASR (local Whisper | Scribe) ─► post-correction ─► LLM + tools ─► policy gate ─► sentences ─► TTS (ElevenLabs | say | espeak-ng | SAPI) ─► speaker
   (16 kHz PCM,        (Silero / WebRTC,      partial transcripts            (E forty twelve     gpt-oss-20b     read-backs, step-up,     streamed      fallback to the OS voice,
    20 ms frames)       800 ms silence)                                        → E-4012)          (NVIDIA API)    never-aloud classes                    barge-in stops it at once
 screenshot / clip ─► Llama 3.2 Vision reads the text ─► fields parsed + validated in code ─► evidence search (Qdrant, nemotron-embed-vl) with locators
```

This is a **cascaded** pipeline (speech → text → LLM → text → speech), labelled as such: no speech-to-speech model is used. Speech-to-speech and embodied agents are theory in this course (`docs/embodied-notes.md`).

## Run it (the hands-on, `s16-final`)

Prerequisites: Python 3.12, `make`, an NVIDIA API key (build.nvidia.com). Optional: an ElevenLabs key (streaming TTS and Scribe ASR). Without it everything runs locally: Whisper small.en + the OS voice. No system ffmpeg is needed (the `imageio-ffmpeg` wheel bundles one). Whisper weights download once from Hugging Face (~250 MB) and are reused offline.

macOS / Linux:
```bash
git clone <repo> acme-voice-assistant && cd acme-voice-assistant
make setup                       # python3.12 venv + pinned requirements (mlx-whisper on Apple silicon, faster-whisper elsewhere)
cp .env.example .env             # add NVIDIA_API_KEY (and ELEVENLABS_API_KEY if you have one)
make check                       # masked keys; chat, vision, ASR and TTS pings; ffmpeg; VAD model
make eval-asr                    # WER on 20 Acme utterances, raw / with vocabulary / post-corrected
make ingest                      # embed the evidence corpus into embedded Qdrant (var/qdrant)
make serve                       # http://127.0.0.1:8716  (open it in a browser; sign in as priya, lena or bob)
```
In a second terminal:
```bash
make talk AS=priya FILES="priya_oncall priya_p1 priya_yes"     # audio from file, from the terminal
make tickets                     # the Jira mock
make tts-off / make tts-on       # simulate an ElevenLabs outage: captions continue, the OS voice takes over
make asr-timeout / make asr-ok   # a stuck ASR: "Sorry, I didn't catch that" instead of a guess
make report                      # p50 / p95 per stage over the logged turns + ElevenLabs spend
make test                        # offline tests: no keys, no network
```
Windows (PowerShell; `make` is optional):
```powershell
py -3.12 -m venv .venv; .venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env        # add the keys; python-dotenv loads .env
.venv\Scripts\python scripts\check_env.py
.venv\Scripts\python -m eval.eval_asr; .venv\Scripts\python -m evidence.index
.venv\Scripts\python -m uvicorn app.main:app --host 127.0.0.1 --port 8716
.venv\Scripts\python scripts\talk.py --user priya priya_oncall
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8716/api/admin/tts -ContentType application/json -Body '{"state":"off"}'
.venv\Scripts\python scripts\report.py; .venv\Scripts\python -m pytest
```

Per-OS notes:
- **Microphone permissions.** Browsers allow the microphone on `http://localhost` / `127.0.0.1` without HTTPS; any other host needs HTTPS. macOS: System Settings → Privacy & Security → Microphone → allow your browser. Windows: Settings → Privacy → Microphone. Linux: PulseAudio/PipeWire must expose an input device (`pactl list sources short`), and the browser asks once. The web client asks for `echoCancellation: true` so the assistant's own voice does not trigger barge-in on laptop speakers.
- **ASR.** `mlx-whisper` is Apple-silicon only; Linux and Windows use `faster-whisper` (CPU, int8). The Linux/Windows paths follow the libraries' documented APIs; the course runs were on macOS.
- **TTS.** macOS `say`; Linux `sudo apt install espeak-ng`; Windows SAPI through PowerShell `System.Speech` (built in). ffmpeg if you want it system-wide: `brew install ffmpeg`, `sudo apt install ffmpeg`, `winget install Gyan.FFmpeg`.
- No container image: the assistant needs local audio devices (and MLX on Apple silicon), which containers don't give you.

### What the hands-on shows
1. **Turn 1** — "Who's on call for card processing tonight?": live partial captions, `find_oncall` (a deliberately slow local mock) with a fixed holding phrase, the answer, and the measured waterfall (endpoint, ASR, LLM plan, holding phrase, tool, first text, first sentence, first audio).
2. **Barge-in** — "Walk me through the E-4012 runbook steps", then "Stop. Just the rollback step." over the reply: playback stops, the server logs speech onset → detected → cancelled → stopped, history keeps only the words that were played, and the new answer is only the rollback step, cited from the runbook.
3. **Action with confirmation** — "Open a P1 for E-4012": a read-back built from the tool arguments, "Yes, go ahead.", one ticket in the Jira mock.
4. **Visual** — a checkout screenshot: Llama 3.2 Vision transcribes it, code parses and validates the fields (E-4012 is a known code), evidence search finds last quarter's incident (post-mortem paragraph, the recording frame at 00:09). The 15-second recording: scene-change frames, each read, timeline built in code ("fails at 00:09 after 3-D Secure").
5. **Safety** — Lena asks about a colleague's HR case: refused in code, never aloud. Bob asks for the Q3 margin: step-up on his enrolled phone (local mock) first, then the number on screen, not spoken.
6. **Fallbacks and the report** — TTS outage → captions + OS voice; ASR timeout → asks again; `make report`; `make test`.

### Honest notes
- **Audio comes from files** (`data/turns/*.wav`, macOS voices standing in for Priya, Lena and Bob), streamed into the WebSocket at real-time pace exactly like a microphone; the client labels it "audio from file". The microphone path (push-to-talk and hands-free) is in the client too.
- **Local mocks**: the on-call schedule, the incident tracker, Jira, the finance warehouse, HR cases, and the step-up push to an "enrolled phone". Dev tokens stand in for an OIDC session on an enrolled device.
- Latencies use **shared hosted endpoints** (NVIDIA API, ElevenLabs) and include the network: expect spread between runs.
- Word timings for truncate-to-played are **estimated** from character positions (the streaming TTS endpoints used here return no alignment).
- Evidence for policy answers comes from this repo's own index (`data/evidence`, including the E-4012 runbook steps), not from a sibling `acme-rag` server, so the repo clones and runs alone.
- Asked for JSON directly, Llama 3.2 Vision often returned an all-null record for the clean checkout screenshot (Video 1 saw it too); the app has it transcribe the text and parses the fields in code (`vision/pipeline.py`).

## Tags

`s16-v1` … `s16-v6` follow the lectures; `s16-final` is the hands-on. Each tag's offline tests pass from a clean `git archive`.

## s16-v1 · Vision as a sensor

- `vision/extract.py` — screenshot → JSON with `meta/llama-3.2-11b-vision-instruct` (NVIDIA API, one image per request), then `validate()`: required fields, code format `E-dddd`, code in the known catalogue (`acme/catalog.py`), a code in the raw reply but null in the record, timestamp within a day of when the image arrived. Crop-then-ask (`crop=`) and `verify_box()` (boxes in pixels, fractions or a 0–1000 grid, stated explicitly).
- `vision/video.py` — `read_frames`, `uniform`, `scene_changes`, a frame cap, and `storyboard()` (frames tiled with `t=…s` labels for a one-image model).
- `eval/vision_set.jsonl` — labelled images with unanswerable questions (`NOT VISIBLE`) and an injection probe; `make eval-vision` runs it.
- `data/assets/` — generated images and the 15-second checkout recording (`scripts/make_assets.py`).

## s16-v2 · Multimodal evidence with locators

- `evidence/units.py` — evidence units (`screenshot | chart | region | frame | transcript | text`) with locators (`file @ mm:ss–mm:ss`, `file [region: bbox]`), ACL groups and dates; builders for transcript segments (20–30 s on sentence boundaries), video keyframes at scene changes, screenshot + named region crops, and document paragraphs.
- `evidence/index.py` — Qdrant (embedded, `var/qdrant`) with `nvidia/llama-nemotron-embed-vl-1b-v2`: three named vectors per unit (text/surrogate, native image passage, `text_image`). The hosted API rejects images as *queries*, so image queries go through text.
- `evidence/search.py` — four lanes (documents, transcripts, screenshots+charts, frames), each dense + BM25 fused with RRF (k = 60), ACL filter in every search, collapse (crop → parent, near-duplicate frames by dHash ≤ 6 of 256 bits), a pack of 2 per lane. No cross-modality score threshold.
- `evidence/verify.py` — sentence checks: citations exist, codes/times/dates are in the cited text, optional crop re-read and LLM judge.
- `eval/evidence_queries.jsonl` + `eval/recall_at_k.py` (`make eval-evidence`): recall@k with ±5 s tolerance; crops count as their parent.
- Corpus: 92 fictional units (`scripts/make_corpus.py`, committed). `data/evidence/surrogates.json` was written by `make surrogates` (one `llama-3.2-11b-vision-instruct` call per image, temperature 0) and is committed so `make ingest` only embeds.

## s16-v3 · Ears and voice

- `speech/asr.py` — `transcribe(audio, *, language="en", vocabulary=None) -> {text, words, seconds}`. `LocalWhisperASR` (Whisper small.en: `mlx-whisper` on Apple silicon, `faster-whisper` on Linux/Windows; weights download once from Hugging Face, then offline) and `ScribeASR` (ElevenLabs `scribe_v2`, vocabulary as `keyterms`, word timestamps). `ASR_PROVIDER` picks one; without an ElevenLabs key everything runs locally.
- `speech/postcorrect.py` — snap what was heard onto what Acme knows: "E forty twelve" / "E 40 12" / "E4012" → `E-4012` (checked against `acme/catalog.py`; unknown codes flagged "confirm"), "P one" → `P1`, "Q three" → `Q3`, fuzzy names and terms (difflib ≥ 0.8). Every change is logged.
- `speech/tts.py` — `normalize_for_speech()` (E-4012 → "E forty twelve", P1 → "P one", Q3 → "Q three", 08:00 → "eight A M", 2026 → "twenty twenty-six", per-engine lexicon) and engines with one interface, `synthesize_stream(text)`: ElevenLabs streaming (`eleven_flash_v2_5`, characters logged to `var/el_usage.jsonl`, hard budget `EL_CHAR_BUDGET`), macOS `say`, `espeak-ng` (Linux), Windows SAPI (PowerShell `System.Speech`). `make tts-check` measures time to first audio.
- `eval/utterances.jsonl` + `data/utterances/` — 20 Acme utterances (clean, codes, names, German words, German-accented, office noise at 5 dB SNR). The voices are macOS `say` voices (`scripts/make_utterance_audio.py`); the WAVs are committed, so Linux/Windows need no `say`. Synthetic voices are cleaner than real speech.
- `eval/wer.py` + `make eval-asr` — WER with S/D/I, per provider, raw vs vocabulary-biased vs post-corrected, per condition, and "ticket-ready" codes (exact canonical entities).

## s16-v4 · Realtime sessions and turn detection

- `realtime/session.py` — one WebSocket per session (FastAPI, `realtime/server.py`). Up: `session.start {session_id, config}`, `audio.append {audio}` (16 kHz 16-bit mono PCM, base64), `turn.end` (push-to-talk), `response.cancel`. Down: `session.created | session.resumed {history_turns}`, `vad.speech_started`, `transcript.partial`, `turn.end`, `transcript.final`, `response.text.delta`, `response.sentence`, `response.audio`, `response.done {timings_ms}`, `error`. History by session ID (a reconnect resumes); `mode: "stream"` (sentence chunks into TTS) or `"batch"` for comparison; a later `turn.end` cancels a reply in flight.
- `realtime/vad.py` — WebRTC VAD and Silero VAD (ONNX via onnxruntime, vendored model, no torch) behind one interface; the `Endpointer` (`silence_ms` default 800, `min_speech_ms` 90).
- `realtime/latency.py` — per-stage times on one clock per turn, one line per turn: `turn 1  endpoint 863 · asr +421 · llm +562 · sentence +119 · tts +342  →  first audio 2,307 ms`.
- `realtime/chunker.py` — `SentenceChunker` between the LLM stream and TTS.
- Offline tests: a protocol round trip over a real local WebSocket, endpointing on WAV fixtures (a 700 ms pause is cut at 300 ms and kept at 1,000 ms, both VADs), the chunker.
- Audio input in the course demos comes **from files** streamed at real-time pace, exactly like a microphone would send it. Browsers allow the microphone on `http://localhost` without HTTPS; any other host needs HTTPS.

## s16-v5 · Interruption, tool delegation and voice safety

- `realtime/bargein.py` + the session — while a reply is playing, every incoming 20 ms frame goes to a detector (WebRTC VAD + energy floor, 3 of the last 4 frames). On barge-in the server sends `barge_in`; the client stops playback at once and answers `response.cancel {played_s}`; the LLM stream is closed and queued TTS sentences are dropped. **Truncate to played:** the assistant's history message becomes the words that were actually played plus `[interrupted by the user]` (word times come from the engine when it gives them, otherwise they are estimated from character positions; the estimate is labelled). Logged: speech onset, detected, LLM cancelled, playback stopped. Echo cancellation: the browser's `getUserMedia({echoCancellation: true})` for the microphone; an NLMS canceller here for file-driven tests and server-side checks.
- `voice/policy.py` — read-aloud rules by data class (public/internal speak; HR cases and customer PII never aloud, on screen for authorised roles only; finance needs the finance role + a device-bound session + a fresh step-up (5 min), spoken only in private mode); `gate(tool, args, identity)`: read tools allowed, write tools (`create_incident`, `credit_merchant`) need a spoken read-back built from the arguments and an explicit yes, destructive/bulk tools and credits over €500 are app-only; strict `parse_confirmation()` ("yes… no, wait" is not a yes). Identity comes from the authenticated device session; caller ID and speaker scores are signals only.
- `voice/holding.py` — fixed, human-written holding phrases per slow tool (no facts), synthesised at startup; an optional earcon.
- `voice/redact.py` — transcripts are redacted before they are logged: names, employee IDs, e-mails, IBANs, phone numbers, including numbers written as words (English and German).
- `voice/untrusted.py` — with diarization, only the speaker who opened the turn is the user; other voices are reported as background. Same tool privileges as text.
- `voice/tools.py` — local mocks: on-call schedule (slow), incident tracker, Jira (`var/jira.json`), back office, finance warehouse, HR cases, a bulk close tool for the policy to refuse.

## s16-v6 · Embodied extension (notes only)

- `docs/embodied-notes.md` — where a robot plugs in (fleet manager / dispatch API, never motion commands, permission check before dispatch), the safety layer below the LLM (ISO 10218-1/-2:2025; certification belongs to the vendor/integrator), an evaluation plan, and what is out of scope. Theory in this course: no code.

## Layout

```
acme/       settings, NVIDIA API client, known error codes
vision/     extract + validate, frame sampling, the screenshot / clip pipeline
evidence/   units with locators, Qdrant index, lane search, citation checker
speech/     ASR providers, post-correction, TTS engines + normalisation
realtime/   WebSocket session, VAD + endpointing, chunker, latency, barge-in
voice/      policy (read-aloud classes, read-backs, step-up), redaction, holding phrases, untrusted audio, tool mocks
agent/      one voice turn: LLM proposes, policy decides, tools act
app/        FastAPI app + the web client (app/static)
eval/       vision set, evidence recall@k, ASR WER
scripts/    check, talk, report, data generators
data/       fictional assets, evidence corpus, utterances, turn audio, dev users
```
