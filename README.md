<!-- ══════════════════════════════════════════════════════ -->
<!-- HEADER                                                  -->
<!-- ══════════════════════════════════════════════════════ -->

<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/header.svg?v=3" width="100%" alt="Hi, I'm Donghyun — Curious by nature · Creative by choice · Builder at heart" />

<!-- ══════════════════════════════════════════════════════ -->
<!-- INTRO                                                   -->
<!-- ══════════════════════════════════════════════════════ -->

<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/hello.svg?v=3" width="100%" alt="Hi, I'm Donghyun! I'm a curious quokka with too many ideas. I like turning &quot;what if?&quot; into something people can actually use, and I'm happiest with an unfamiliar problem and a playful experiment." />

<!-- ══════════════════════════════════════════════════════ -->
<!-- FOCUS                                                   -->
<!-- ══════════════════════════════════════════════════════ -->

<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-focus.svg" width="100%" alt="⚡ Focus" />

`Last updated Dec 2026`

- 🧩 **Open Source Contributor** — Fixing bugs I run into in the tools I use, from a reproducible failure to the root cause and a regression test. Merged in [REA](https://github.com/morluto/rea/pull/23962), [edge-tts](https://github.com/rany2/edge-tts/pull/566) and [kiwipiepy](https://github.com/bab2min/kiwipiepy/pull/251), with more under review in [PGlite](https://github.com/electric-sql/pglite/pull/1335), [pytest-recording](https://github.com/kiwicom/pytest-recording/pull/246) and others.

- 📱 **App Developer** — Building and shipping apps, from bird health to traditional Korean games you play by tossing an AirPod: [Perch Care](https://apps.apple.com/us/app/perch-care-parrot-health-log/id6758549078), [YutToss (윷팟)](https://apps.apple.com/us/app/yuttoss/id6851927627) and [more on the App Store](https://apps.apple.com/us/developer/donghyun-lim/id1873565423).

- 🏦 **Undergraduate Researcher @ Hanyang × [EY Han Young](https://www.ey.com/ko_kr)** — Designing an agent that derives **as-is business processes** from enterprise documents: document understanding, structured process extraction, BPMN-oriented modeling and human-in-the-loop review.

- ☁️ **Founding Core Team @ [AWS Student Builders Group, Hanyang University](https://asbg-hyu.vercel.app/)** — Building Hanyang's student cloud community from its first cohort, with weekly study sessions and hands-on AWS workshops.

<!-- ══════════════════════════════════════════════════════ -->
<!-- OPEN SOURCE CONTRIBUTIONS                               -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-oss.svg" width="95%" align="absmiddle" alt="🧩 Open Source Contributions — REA · edge-tts · kiwipiepy" /></summary>
<br/>

I send fixes to tools I hit problems with in my own projects. Development is AI-assisted; each fix comes with a reproduction and tests.

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/rea.png" height="32" align="center" alt="" /> REA — Disabled analyzers no longer run in Ghidra sessions

`Merged · Dec 2026` · `Reverse-engineering toolkit for coding agents`

- **Traced** a scheduling-order bug: Ghidra checks whether an analyzer is enabled when it *queues* work, so analyzers the user had turned off still ran on caller-supplied functions while being reported as disabled
- **Fixed** the launch order so every analyzer setting applies before the function seeds
- **Verified** on a 300-function fixture against two Ghidra versions and added two regression checks that fail on the old order

<p>
<a href="https://github.com/morluto/rea/pull/23962"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-1.svg" height="26" width="105" alt="PR #23962" /></a>
<a href="https://github.com/morluto/rea"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-2.svg" height="26" width="114" alt="500k+ Stars" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-3.svg" height="26" width="114" alt="Binary Analysis" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-4.svg" height="26" width="149" alt="Root-Cause Analysis" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-5.svg" height="26" width="143" alt="Regression Testing" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-6.svg" height="26" width="56" alt="Ghidra" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/rea-7.svg" height="26" width="89" alt="TypeScript" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/edge-tts.png" height="32" align="center" alt="" /> edge-tts — Blank text no longer passes as a successful job

`Merged · Dec 2026` · `Released in 7.4.3` · `Python text-to-speech library & CLI`

- **Diagnosed** why empty or whitespace-only text exited with code 0 and a 0-byte MP3: the "no audio" check only ran after a request had been sent
- **Moved** the failure into the streaming API, so the async API, sync API, `save()` and CLI all report it the same way
- **Added** regression cases for empty, whitespace and control-character input; the full suite passes on Python 3.9 – 3.14

<p>
<a href="https://github.com/rany2/edge-tts/pull/566"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-1.svg" height="26" width="88" alt="PR #566" /></a>
<a href="https://github.com/rany2/edge-tts"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-2.svg" height="26" width="102" alt="13k+ Stars" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-3.svg" height="26" width="134" alt="Speech Synthesis" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-4.svg" height="26" width="108" alt="Error Handling" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-5.svg" height="26" width="143" alt="Regression Testing" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-6.svg" height="26" width="62" alt="Python" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/edgetts-7.svg" height="26" width="59" alt="pytest" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/kiwipiepy.png" height="32" align="center" alt="" /> kiwipiepy — Correct morpheme positions for custom words

`Merged · Dec 2026` · `Python API for the Kiwi Korean morphological analyzer`

- **Corrected** the span calculation for user-registered words, where a particle could be matched inside the noun before it (`신한은행은`)
- **Extended** the existing test to check the form and span of both tokens
- **Triaged** an unrelated CI failure to a dependency release and showed it also broke another open PR, which unblocked the merge

<p>
<a href="https://github.com/bab2min/kiwipiepy/pull/251"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kiwi-1.svg" height="26" width="85" alt="PR #251" /></a>
<a href="https://github.com/bab2min/kiwipiepy"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kiwi-2.svg" height="26" width="106" alt="400+ Stars" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kiwi-3.svg" height="26" width="91" alt="Korean NLP" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kiwi-4.svg" height="26" width="149" alt="Root-Cause Analysis" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kiwi-5.svg" height="26" width="76" alt="CI Triage" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kiwi-6.svg" height="26" width="62" alt="Python" />
</p>

---

### 🔎 Under review

| Project | Contribution | PR |
|:--------|:-------------|:--:|
| **[REA](https://github.com/morluto/rea)** | Place stack arguments by Apple's arm64 rules when a function signature is applied in Ghidra | [#25735](https://github.com/morluto/rea/pull/25735) |
| **[PGlite](https://github.com/electric-sql/pglite)** | Create missing parent folders for a file-system data directory instead of failing on start | [#1335](https://github.com/electric-sql/pglite/pull/1335) |
| **[pytest-recording](https://github.com/kiwicom/pytest-recording)** | Replay cassettes that contain VCR.py metadata | [#246](https://github.com/kiwicom/pytest-recording/pull/246) |
| **[korcen.ts](https://github.com/Tanat05/korcen.ts)** | Catch a missed Korean profanity, and stop flagging ordinary phrases once spaces are removed | [#20](https://github.com/Tanat05/korcen.ts/pull/20)&nbsp;·&nbsp;[#21](https://github.com/Tanat05/korcen.ts/pull/21) |

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- APPS                                                    -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-apps.svg" width="95%" align="absmiddle" alt="📱 Apps — YutToss · Perch Care · Bus Gala · Zen Panda Sudoku · Purrdoku" /></summary>
<br/>

Apps published on my App Store account. **[See them all →](https://apps.apple.com/us/developer/donghyun-lim/id1873565423)**

<table>
  <tr>
    <td width="96" align="center"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/apps/yuttoss.png" width="72" alt="YutToss (윷팟) icon" /></td>
    <td><b>YutToss (윷팟)</b> &nbsp;<sub>Games · iOS 18+ · 10 languages</sub><br/>Traditional Korean throwing games played with real motion: shake the iPhone, or toss your AirPods onto a pillow and let their motion sensors read the throw. Built with Swift, SwiftUI and RealityKit.<br/><br/><a href="https://apps.apple.com/us/app/yuttoss/id6851927627"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-yuttoss-1.svg" height="20" width="76" alt="App Store" /></a> <a href="https://github.com/Happ11quokka/yutpot"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-yuttoss-2.svg" height="20" width="50" alt="Repo" /></a></td>
  </tr>
  <tr>
    <td width="96" align="center"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/apps/perch-care.png" width="72" alt="Perch Care icon" /></td>
    <td><b>Perch Care</b> &nbsp;<sub>Health &amp; Fitness · iOS · 3 languages</sub><br/>Daily health log for pet birds: weight, food and notes, trends against the bird's own normal, offline sync, and an AI advisor grounded in avian-care references. Built with Flutter and FastAPI.<br/><br/><a href="https://apps.apple.com/us/app/perch-care-parrot-health-log/id6758549078"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-perch-1.svg" height="20" width="76" alt="App Store" /></a> <a href="https://github.com/Happ11quokka/perch_care"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-perch-2.svg" height="20" width="50" alt="Repo" /></a> <a href="https://perch.ai.kr/ko"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-perch-3.svg" height="20" width="54" alt="Website" /></a></td>
  </tr>
  <tr>
    <td width="96" align="center"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/apps/bus-gala.png" width="72" alt="Bus Gala icon" /></td>
    <td><b>Bus Gala</b> &nbsp;<sub>Games · iOS</sub><br/>Colour-matching dispatch puzzle: work out which bus leaves first across 150 boarding-yard levels.<br/><br/><a href="https://apps.apple.com/us/app/bus-gala/id6845381111"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-busgala-1.svg" height="20" width="76" alt="App Store" /></a></td>
  </tr>
  <tr>
    <td width="96" align="center"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/apps/zen-panda-sudoku.png" width="72" alt="Zen Panda Sudoku icon" /></td>
    <td><b>Zen Panda Sudoku</b> &nbsp;<sub>Games · iOS · 19 languages</sub><br/>Region logic puzzle with four difficulty tracks, a daily challenge and hints that explain the next deduction.<br/><br/><a href="https://apps.apple.com/us/app/zen-panda-sudoku/id6825605363"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-zenpanda-1.svg" height="20" width="76" alt="App Store" /></a></td>
  </tr>
  <tr>
    <td width="96" align="center"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/apps/purrdoku.png" width="72" alt="Purrdoku icon" /></td>
    <td><b>Purrdoku</b> &nbsp;<sub>Games · iOS · 19 languages</sub><br/>Cosy one-cat-per-row logic puzzle with growing boards, special hard levels and a daily puzzle.<br/><br/><a href="https://apps.apple.com/us/app/purrdoku/id6828069463"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/app-purrdoku-1.svg" height="20" width="76" alt="App Store" /></a></td>
  </tr>
</table>

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- FEATURED WORK                                           -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-work.svg?v=2" width="95%" align="absmiddle" alt="🌟 Featured Work — Rolling Paper · AgentHan · Perch · As-Is Process Agent · Capstone · KIROTHON Store · Ulog · dAIso · HARU · more" /></summary>
<br/>

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/pen-line.svg" height="32" align="center" alt="" /> A New Year in One Line (한 줄로 그리는 새해) — Interactive 3D rolling paper

`Solo project` · `Design, frontend, backend & deployment` · `Dec 2026` · `Entry for the Youth Public AX Supporters campaign`

- **Designed** an online rolling paper where each one-line suggestion takes a fixed place on a six-panel Korean folding screen: text up close, a painting from afar, inside a walkable 3D hanok village
- **Built** the frontend in TypeScript and Three.js without a UI framework, with distance-based rendering and a separate non-3D writing flow that holds up at 280 px width and 200% text size
- **Developed** the Hono + PostgreSQL backend: duplicate-safe submission, automatic screening for personal data and abuse, reporting and an admin view
- **Verified** with 597 passing browser tests and 420 layout tests; only a build that passes can be deployed

<p>
<a href="https://github.com/Happ11quokka/group_card"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-1.svg" height="26" width="65" alt="Repo" /></a>
<a href="https://saehae-hanjul.up.railway.app/"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-2.svg" height="26" width="42" alt="Live" /></a>
<a href="https://saehae-hanjul.up.railway.app/demo/"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-3.svg" height="26" width="51" alt="Demo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-4.svg" height="26" width="111" alt="Interactive 3D" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-5.svg" height="26" width="98" alt="Accessibility" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-6.svg" height="26" width="93" alt="E2E Testing" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-7.svg" height="26" width="73" alt="Three.js" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-8.svg" height="26" width="89" alt="TypeScript" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-9.svg" height="26" width="48" alt="Hono" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/groupcard-10.svg" height="26" width="91" alt="PostgreSQL" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/agenthan-ncp.png" height="32" align="center" alt="" /> AgentHan — AI assistant for small-business owners · 🏆 2nd Prize

`NAVER Cloud AI Bootcamp Innovation Challenger · KIAT President's Award` · `Sep – Nov 2026` · `Team of 4 · Voice ordering, RAG, deployment`

- **Built** a real-time phone-ordering agent with streaming speech recognition and synthesis, an order state machine, server-side turn detection and barge-in; first audio in **1.6–2.2 s** after the caller stops speaking
- **Designed** one store-knowledge search shared by the chat assistant and the phone line, fusing rules, lexical and vector retrieval; **Recall@1 0.80** on unseen questions
- **Deployed** the service (REST, WebSocket, SSE) on NAVER Cloud with Docker Compose, HTTPS and managed PostgreSQL

<p>
<a href="https://github.com/Happ11quokka/AgentHan"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-1.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-2.svg" height="26" width="97" alt="Voice Agent" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-3.svg" height="26" width="116" alt="Turn Detection" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-4.svg" height="26" width="108" alt="Hybrid Search" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-5.svg" height="26" width="65" alt="FastAPI" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-6.svg" height="26" width="92" alt="WebSocket" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-7.svg" height="26" width="76" alt="pgvector" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/agenthan-8.svg" height="26" width="62" alt="Docker" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/perch.png" height="32" align="center" alt="" /> Perch — AI health companion for pet birds <img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/perch-logo.svg" alt="Perch" />

`Founder` · `Mar 2025 – Dec 2026`

- **Founded and shipped** a health-management app in Korean, English and Chinese, reaching **680+ sign-ups**; backed by Hanyang University's Startup Support Center and the Saehaeam Foundation
- **Engineered** an offline-first Flutter client with queued sync and layered caching on a FastAPI + PostgreSQL backend
- **Developed** an AI advisor and photo check-up that answer from the bird's own records and a knowledge base of 30+ species and 50+ diseases
- **Prototyped** a smart perch scale (ESP32-C3, custom 44 × 44 mm PCB) that weighs a bird when it lands

<p>
<a href="https://github.com/Happ11quokka/perch_care"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-1.svg" height="26" width="65" alt="Repo" /></a>
<a href="https://apps.apple.com/us/app/perch-care-parrot-health-log/id6758549078"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-2.svg" height="26" width="99" alt="App Store" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-3.svg" height="26" width="94" alt="Offline-First" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-4.svg" height="26" width="41" alt="RAG" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-5.svg" height="26" width="122" alt="Vision Check-up" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-6.svg" height="26" width="37" alt="IoT" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-7.svg" height="26" width="60" alt="Flutter" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-8.svg" height="26" width="65" alt="FastAPI" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-9.svg" height="26" width="91" alt="PostgreSQL" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/perch-10.svg" height="26" width="77" alt="ESP32-C3" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/ey.png" height="32" align="center" alt="" /> As-Is Process Agent — From enterprise manuals to process models <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/ey-logo-white.svg"><img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/ey-logo.svg" alt="EY" /></picture>

`Undergraduate Researcher` · `Hanyang University × EY Han Young industry–academia PoC` · `Sep 2026 – Present`

- **Designing** an agent that drafts as-is business processes from procedure manuals, work consultants otherwise rebuild by hand
- **Structuring** scanned documents into traceable clauses, then extracting activities, roles, decisions and documents into a process graph that cites its source, oriented toward BPMN-style diagrams
- **Building** for closed networks: local inference, schema-constrained output and human review at each judgment point

<p>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-1.svg" height="26" width="101" alt="Document AI" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-2.svg" height="26" width="162" alt="Structured Extraction" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-3.svg" height="26" width="131" alt="Process Modeling" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-4.svg" height="26" width="141" alt="Human-in-the-Loop" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-5.svg" height="26" width="119" alt="On-Premise LLM" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-6.svg" height="26" width="73" alt="Pydantic" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/eyasis-7.svg" height="26" width="48" alt="vLLM" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/hyu-agentic-rag.png" height="32" align="center" alt="" /> Retrieval Latency Hiding in Agentic RAG — Capstone research <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hanyang-white.png"><img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hanyang-blue.png" alt="Hanyang University" /></picture>

`Hanyang University CSE` · `2026` · `Team of 2 · Advised by Prof. Hunjun Lee`

- **Investigated** whether a small draft model can predict a larger model's next search and run it early, overlapping retrieval with generation
- **Built** disk-scale retrieval over ~29.5M Wikipedia vectors on SSD and HDD backends; correct predictions (14–16%) hid ~350 s of search time with identical results
- **Found** that end-to-end time still got **6–18% slower** on a single machine, and traced it to GPU bandwidth contention and disk I/O from missed prefetches

<p>
<a href="https://github.com/Happ11quokka/agentic-rag"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-1.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-2.svg" height="26" width="97" alt="Agentic RAG" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-3.svg" height="26" width="155" alt="Speculative Retrieval" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-4.svg" height="26" width="160" alt="Performance Profiling" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-5.svg" height="26" width="59" alt="Qdrant" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-6.svg" height="26" width="112" alt="Milvus DiskANN" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/capstone-7.svg" height="26" width="76" alt="llama.cpp" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/aws-kirothon.png" height="32" align="center" alt="" /> KIROTHON Store — Project archive & team matching · 🏆 Excellence Award <img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/aws-logo.png?v=2" alt="AWS" />

`AWS KIROTHON` · `Mar 2026` · `Team of 2 · AI agent & frontend`

- **Delivered** a working prototype in a one-day hackathon: project archive, event board, team recruiting and a chat concierge
- **Drove** the build from specs (requirements → design → tasks) and covered the domain logic with property-based tests
- **Designed** the AWS serverless architecture for hosting, APIs, auth, storage and managed inference

<p>
<a href="https://github.com/Happ11quokka/hackathon-store"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-1.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-2.svg" height="26" width="187" alt="Spec-Driven Development" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-3.svg" height="26" width="101" alt="AI Concierge" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-4.svg" height="26" width="134" alt="Serverless Design" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-5.svg" height="26" width="63" alt="Next.js" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-6.svg" height="26" width="89" alt="TypeScript" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kirothon-7.svg" height="26" width="46" alt="AWS" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/kakao-ulog.png" height="32" align="center" alt="" /> Ulog — Emotion tracking through KakaoTalk <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/kakaoimpact-white.svg"><img align="right" height="20" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/kakaoimpact-dark.svg" alt="Kakao Impact" /></picture>

`Backend & AI Engineer` · `Team of 4` · `Mentored by Kakao Impact Foundation`

- **Owned** the backend of a chatbot that turns a daily feeling into an "Emotion Gem" shown in a companion web app
- **Raised** emotion-classification accuracy from **41.7% to 97.3%** with a two-stage classify-and-review pipeline
- **Engineered** async webhook handling within the messenger's 5-second limit, plus live updates and usage analytics on Redis

<p>
<a href="https://github.com/Happ11quokka/kakao_impact"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-1.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-2.svg" height="26" width="131" alt="LLM Classification" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-3.svg" height="26" width="131" alt="Async Webhooks" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-4.svg" height="26" width="107" alt="Live Analytics" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-5.svg" height="26" width="65" alt="FastAPI" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-6.svg" height="26" width="91" alt="PostgreSQL" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-7.svg" height="26" width="50" alt="Redis" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/ulog-8.svg" height="26" width="39" alt="SSE" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/hyundai-daiso.png" height="32" align="center" alt="" /> dAIso — Semiconductor defect-analysis agent · 🏆 Grand Prize <img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hyundai-ngv-logo.svg" alt="Hyundai NGV" />

`Hanyang × Hyundai NGV HYPER AI Competition` · `Jan 2026` · `Team of 2 · Agent design & development`

- **Designed** a two-stage inspection agent: detect the defect region first, then reason about it with a vision-language model
- **Implemented** confidence-based rechecks that rerun uncertain cases through image-preprocessing tools
- **Combined** the results of each stage by weighted voting into the final verdict

<p>
<a href="https://github.com/Happ11quokka/hyu-ngv-manufacturing-ai-agent"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-1.svg" height="26" width="65" alt="Repo" /></a>
<a href="https://huggingface.co/spaces/promise42da/dAIso"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-2.svg" height="26" width="51" alt="Demo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-3.svg" height="26" width="167" alt="Vision-Language Agent" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-4.svg" height="26" width="129" alt="Defect Detection" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-5.svg" height="26" width="126" alt="Weighted Voting" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-6.svg" height="26" width="62" alt="Python" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/daiso-7.svg" height="26" width="65" alt="OpenCV" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/lg-haru.png" height="32" align="center" alt="" /> HARU — Smart home that adapts to fatigue <img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/lg-electronics-logo.svg" alt="LG Electronics" />

`Hanyang × LG Electronics IC-PBL` · `Sep – Dec 2025` · `Team of 4 · iOS app & UI/UX`

- **Built** the iOS and watchOS apps, streaming heart-rate and activity data from the watch and turning it into a four-level fatigue state
- **Integrated** location context and AI appliance suggestions that run only after the user approves them
- **Demonstrated** the final prototype to LG Electronics

<p>
<a href="https://github.com/Happ11quokka/SWE-G04-SPACE"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-1.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-2.svg" height="26" width="112" alt="Health Sensing" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-3.svg" height="26" width="95" alt="Smart Home" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-4.svg" height="26" width="122" alt="Human Approval" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-5.svg" height="26" width="63" alt="SwiftUI" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-6.svg" height="26" width="73" alt="watchOS" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-7.svg" height="26" width="74" alt="HealthKit" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/haru-8.svg" height="26" width="65" alt="FastAPI" />
</p>

<details>
<summary><b>📦 More projects</b></summary>
<br/>

| Project | What it is | Keywords & link |
|:--------|:-----------|:----------------|
| **Mirae Asset AI Festival** | Disclosure Q&A agent over 4,204 filings from 70 companies: facts come from SQL tables, and RAG handles only the narrative questions | <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/mirae-1.svg" height="20" width="96" alt="SQL Facts + RAG" /> |
| **LG Aimers 8th** | Compressed a 1.2B language model by quantization and served it for efficient inference | <a href="https://github.com/Happ11quokka/lg-aimers8-llm-compression"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/aimers-1.svg" height="20" width="50" alt="Repo" /></a> <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/aimers-2.svg" height="20" width="74" alt="Quantization" /> <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/aimers-3.svg" height="20" width="73" alt="LLM Serving" /> |
| **Motor Sticker Detection** | Quality-inspection agent that finds stickers on motor photos and grades defects; presented to Korean government officials | <a href="https://github.com/Happ11quokka/motor-sticker-detection"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/motor-1.svg" height="20" width="50" alt="Repo" /></a> <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/motor-2.svg" height="20" width="111" alt="Vision-Language QC" /> <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/motor-3.svg" height="20" width="99" alt="Defect Detection" /> |
| **Kople Game** | Real-time, hint-based matching game for offline community parties | <a href="https://github.com/Happ11quokka/koplegame"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kople-1.svg" height="20" width="50" alt="Repo" /></a> <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kople-2.svg" height="20" width="88" alt="Real-Time PWA" /> |

</details>

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- EXPERIENCE                                              -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-experience.svg?v=3" width="95%" align="absmiddle" alt="💼 Experience — Samsung Global Research · GROVA Technology · HCC Lab · Quant Analytics Lab" /></summary>
<br/>

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/sgr.png" height="32" align="center" alt="" /> Samsung Global Research — FDE & AX Advisor <img align="right" height="22" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/sgr-logo.png" alt="Samsung Global Research" />

`Part-time via Centrogics` · `Sep – Dec 2026`

- **Advised** research groups on adopting AI in their daily work, from finding the problem and checking feasibility to building the tool, across hospital logistics, financial-market mailings and receipt processing
- **Engineered** a presentation agent that separates model reasoning from deterministic rendering, with one schema for both prompting and validation and automated visual checks for overflow and clipping
- **Redesigned** a Japanese translation workflow into translate → rewrite → independent review, and proposed a context optimization estimated to cut glossary input tokens by **~80%**

<p>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/sgr-1.svg" height="26" width="106" alt="AX Consulting" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/sgr-2.svg" height="26" width="93" alt="Agent Skills" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/sgr-3.svg" height="26" width="190" alt="Schema-Driven Generation" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/sgr-4.svg" height="26" width="153" alt="Context Optimization" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/sgr-5.svg" height="26" width="62" alt="Python" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/sgr-6.svg" height="26" width="85" alt="Playwright" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/profita.png" height="32" align="center" alt="" /> GROVA Technology (HK) — AI Engineer Intern <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/profita-white.png"><img align="right" height="34" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/profita-dark.png" alt="Profita by GROVA Technology" /></picture>

`AdTech · Profita` · `Jan – Oct 2026`

- **Engineered** a custom TypeScript agent harness for multi-stage ad workflows, with fixed execution order, budget and tool checks on every model turn, and isolation of untrusted input
- **Developed** the creative pipeline from research and strategy to image, video, voice and playable-ad production, with automated QC, retries and export to ad platforms
- **Built** the client studio and operator console with approval gates, live agent maps and streaming; cut gallery queries from **86 to 11** per request
- **Presented** the architecture and live multi-agent runs to investors in Shanghai

<p>
<a href="https://www.aiprofita.com"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-1.svg" height="26" width="60" alt="Profita" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-2.svg" height="26" width="112" alt="Agent Harness" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-3.svg" height="26" width="147" alt="Multi-Agent Pipeline" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-4.svg" height="26" width="141" alt="Human-in-the-Loop" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-5.svg" height="26" width="128" alt="Generative Media" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-6.svg" height="26" width="89" alt="TypeScript" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-7.svg" height="26" width="53" alt="React" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/grova-8.svg" height="26" width="39" alt="SSE" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/hcc.png" height="32" align="center" alt="" /> Hanyang University HCC Lab — Undergraduate Researcher <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hccl-white.png"><img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hccl-blue.png" alt="Hanyang HCC Lab" /></picture>

`Human-Centered Computing Lab` · `Summer internship Jul – Aug 2026` · `HY_UP research practicum Sep – Dec 2026`

- **Designed** a semantic labeling pipeline for industrial images that reads panel context, finds look-alike objects from a single example and propagates labels in batches for human review
- **Developed** a natural-language-to-robot pipeline that recognizes the state of a CNC control panel and plans the button sequence with goal-conditioned A*, built for two real panels
- **Compared** rule-based, cloud and local approaches to instruction understanding for offline use
- **Presented** the labeling work at KDMS 2026 as first author

<p>
<a href="https://hcc.hanyang.ac.kr/"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-1.svg" height="26" width="37" alt="Lab" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-2.svg" height="26" width="103" alt="Multimodal AI" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-3.svg" height="26" width="134" alt="Semantic Labeling" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-4.svg" height="26" width="150" alt="Robot Task Planning" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-5.svg" height="26" width="141" alt="Human-in-the-Loop" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-6.svg" height="26" width="83" alt="LangGraph" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/hcc-7.svg" height="26" width="62" alt="Python" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/hanyang-quant.png" height="32" align="center" alt="" /> Hanyang Quant Analytics Lab — Undergraduate Research Intern <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hanyang-business-white.png"><img align="right" height="36" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hanyang-business-blue.png" alt="Hanyang University Business School" /></picture>

`Hanyang University Business School` · `Mar – Jul 2025`

- **Built** a sentiment pipeline over **~500K** Korean business news articles, mapping each one to its listed stock and daily prices
- **Designed and backtested** a daily-rebalanced long-short strategy across four news-publication windows
- **Co-authored** the resulting paper, presented at APAF 2025, as second author

<p>
<a href="https://github.com/Happ11quokka/StockNewsEstimator"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/quant-1.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/quant-2.svg" height="26" width="99" alt="Financial NLP" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/quant-3.svg" height="26" width="161" alt="Quantitative Research" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/quant-4.svg" height="26" width="94" alt="Backtesting" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/quant-5.svg" height="26" width="62" alt="Python" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/quant-6.svg" height="26" width="61" alt="pandas" />
</p>

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- TECH STACK                                              -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-stack.svg?v=2" width="95%" align="absmiddle" alt="🛠️ Tech Stack — 12 domains" /></summary>
<br/>

<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/stack.svg?v=2" width="100%" alt="Tech Stack — Agent Engineering: Agent Orchestration, Multi-Agent, Agent Harness, Tool Calling, Context Engineering, Human-in-the-Loop, Guardrails, Evals &amp; Tracing, MCP, LangGraph / LLM · RAG · Vector Search: Agentic RAG, Hybrid Search, Embeddings, Reranking, Structured Output, LLM Serving, Quantization, pgvector, Qdrant, Milvus, vLLM / Multimodal · Vision: Vision-Language Agents, Document AI · OCR, Object Detection, Segmentation, Visual Prompting, Semantic Labeling, Image &amp; Video Generation, OpenCV / Speech · Voice AI: Voice Agents, Streaming STT · TTS, Turn Detection · VAD, Barge-in, Real-Time Audio, ONNX Runtime / Machine Learning: NLP Classification, Experiment Design, Backtesting, PyTorch, Transformers, XGBoost, pandas / Mobile: Offline-First, Motion &amp; Health Sensors, App Store Release, Flutter, Swift · SwiftUI, RealityKit, watchOS, Unity / Frontend: Interactive 3D, Accessibility, Real-Time UI, PWA, TypeScript, React, Next.js, Three.js, Tailwind CSS, Vite / Backend: REST · WebSocket · SSE, Async Processing, Caching &amp; Queues, Python, FastAPI, Node.js, Hono, PostgreSQL, Redis / Cloud · DevOps: CI/CD Pipelines, Release Gates, Monorepo Tooling, AWS, NAVER Cloud, Docker, GitHub Actions, pnpm, Railway, Vercel, Caddy / QA: E2E &amp; Integration, Regression Testing, Property-Based Testing, Smoke Testing, Root-Cause Analysis, Playwright, Vitest, pytest, ESLint / Hardware: IoT Sensing, PCB Prototyping, ESP32-C3, ESP-IDF, KiCad / Tools · Etc.: Spec-Driven Development, Git, Claude Code, Codex, Kiro, Ghidra, FFmpeg, Figma, draw.io" />

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- RESEARCH                                                -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-research.svg" width="95%" align="absmiddle" alt="📄 Research — KDMS 2026 · APAF 2025" /></summary>
<br/>

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/hcc.png" height="32" align="center" alt="" /> Multimodal Context Mining for Semantic Labeling of Industrial Images <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hccl-white.png"><img align="right" height="40" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hccl-blue.png" alt="Hanyang HCC Lab" /></picture>

`KDMS 2026 · Poster` · `First author` · `Hanyang University HCC Lab`

- **Problem** — objects on industrial control panels look identical but mean different things, so labeling has to go by meaning, not shape
- **Method** — turned panel text into meaning-based prompts for a segmentation model, then matched look-alikes from one example and propagated labels across the batch
- **Outcome** — after the first image, the annotator confirms labels instead of drawing them

<p>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kdms-1.svg" height="26" width="145" alt="Multimodal Learning" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kdms-2.svg" height="26" width="134" alt="Semantic Labeling" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kdms-3.svg" height="26" width="125" alt="Visual Prompting" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/kdms-4.svg" height="26" width="141" alt="Human-in-the-Loop" />
</p>

---

### <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/hanyang-quant.png" height="32" align="center" alt="" /> Can ChatGPT Forecast Returns in the Korean Stock Market? <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hanyang-business-white.png"><img align="right" height="36" src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/hanyang-business-blue.png" alt="Hanyang University Business School" /></picture>

`APAF 2025` · `Second author` · `Hanyang Quant Analytics Lab` · *Multi-Dimensional Evidence from News-Based Long-Short Strategies*

- **Problem** — can a language model's reading of the news work as a trading signal in Korean equities?
- **Method** — scored ~500K articles (2022.01 – 2025.03), joined them to daily prices and backtested a market-neutral long-short portfolio by publication window
- **Result** — **+11.91%** cumulative backtest return with a Sharpe ratio of 0.38, against **−14.43%** for KOSPI over the same period

<p>
<a href="https://www.kafe2023.org/bbs/reference/254"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/apaf-1.svg" height="26" width="86" alt="APAF 2025" /></a>
<a href="https://github.com/Happ11quokka/StockNewsEstimator"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/apaf-2.svg" height="26" width="65" alt="Repo" /></a>
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/apaf-3.svg" height="26" width="99" alt="Financial NLP" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/apaf-4.svg" height="26" width="141" alt="Sentiment Analysis" />
<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/chips/apaf-5.svg" height="26" width="94" alt="Backtesting" />
</p>

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- GYM CHALLENGE                                           -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-gym.svg" width="95%" align="absmiddle" alt="🏅 Gym Challenge (도장깨기)" /></summary>
<br/>

<div align="center">

<sub><i>Every gym I've walked into so far, numbered in the order I showed up.</i></sub>

![Badges](https://img.shields.io/badge/Badges-17-002856?style=for-the-badge)
![In Progress](https://img.shields.io/badge/In_Progress-2-2F7BD6?style=for-the-badge)
![Cleared](https://img.shields.io/badge/Cleared-12-2DA44E?style=for-the-badge)
![Trophies](https://img.shields.io/badge/Trophies-3-C9971C?style=for-the-badge)

</div>

<p align="center">
  <a href="https://apps.apple.com/us/app/%ED%8D%BC%EC%B9%98%EC%BC%80%EC%96%B4/id6758549078?l=ko"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/01-perch.svg?v=2" width="180" alt="No.01 Perch — Founder · App &amp; Smart Scale" /></a>
  <a href="https://github.com/Happ11quokka/StockNewsEstimator"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/02-hanyang-quant.svg" width="180" alt="No.02 Hanyang Quant Lab — Research Intern · APAF 2025" /></a>
  <a href="https://kr-newsroom.nexon.com/press-center/3399289"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/03-nexon.svg" width="180" alt="No.03 Nexon HelloMate — Coding Mentor" /></a>
  <a href="https://github.com/Happ11quokka/SWE-G04-SPACE"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/04-lg-haru.svg" width="180" alt="No.04 HARU × LG Electronics — IC-PBL · iOS / watchOS" /></a>
</p>

<p align="center">
  <a href="https://github.com/Happ11quokka/koplegame"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/05-kople.svg" width="180" alt="No.05 Kople Game — Real-time PWA Game" /></a>
  <a href="https://github.com/Happ11quokka/hyu-ngv-manufacturing-ai-agent"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/06-hyundai-daiso.svg" width="180" alt="No.06 dAIso × Hyundai NGV — Manufacturing AI Agent" /></a>
  <a href="https://www.aiprofita.com"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/07-profita.svg?v=2" width="180" alt="No.07 GROVA Technology — AI Engineer · Profita" /></a>
  <a href="https://github.com/Happ11quokka/lg-aimers8-llm-compression"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/08-lg-aimers.svg" width="180" alt="No.08 LG Aimers 8th — LLM Compression" /></a>
</p>

<p align="center">
  <a href="https://github.com/Happ11quokka/hackathon-store"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/09-aws-kirothon.svg" width="180" alt="No.09 AWS KIROTHON — Kiro Hackathon" /></a>
  <a href="https://github.com/Happ11quokka/agentic-rag"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/10-hyu-agentic-rag.svg" width="180" alt="No.10 Capstone · Agentic RAG — Speculative Retrieval" /></a>
  <a href="https://github.com/Happ11quokka/kakao_impact"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/11-kakao-ulog.svg" width="180" alt="No.11 Ulog × Kakao Impact — Backend &amp; AI" /></a>
  <a href="https://hcc.hanyang.ac.kr/"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/12-hcc.svg?v=2" width="180" alt="No.12 Hanyang HCC Lab — Undergraduate Researcher" /></a>
</p>

<p align="center">
  <a href="https://www.credly.com/badges/99ddc943-1d93-48bc-8511-415eb236ccd4"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/13-asbg.svg" width="180" alt="No.13 ASBG @ HYU — AWS Builders · Core Team" /></a>
  <a href="https://www.samsungsgr.com"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/14-sgr.svg?v=2" width="180" alt="No.14 Samsung Global Research — FDE &amp; AX Advisor" /></a>
  <a href="https://www.ey.com/ko_kr"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/15-ey.svg" width="180" alt="No.15 Hanyang × EY Han Young — Undergraduate Researcher" /></a>
  <a href="https://www.mois.go.kr"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/16-mois.svg?v=2" width="180" alt="No.16 Korea MOIS — Youth Public AX Supporter" /></a>
</p>

<p align="center">
  <a href="https://github.com/Happ11quokka/AgentHan"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/badges/cards/17-agenthan-ncp.svg" width="180" alt="No.17 AgentHan × NAVER Cloud — AI Phone Order · RAG · NCP" /></a>
</p>

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- AWARDS & ACTIVITIES                                     -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-awards.svg" width="95%" align="absmiddle" alt="🏆 Awards — NAVER Cloud · Hyundai NGV · AWS KIROTHON · FORIF · HySpark · more" /></summary>
<br/>

- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/trophy.svg" height="14" align="top" alt=""> &nbsp;**2nd Prize · KIAT President's Award (한국산업기술진흥원장상)** — AI Bootcamp Innovation Challenger 2026, NAVER Cloud track · [AgentHan](https://github.com/Happ11quokka/AgentHan) · `Nov 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/trophy.svg" height="14" align="top" alt=""> &nbsp;**Excellence Award** — [AWS KIROTHON Hackathon](https://n.news.naver.com/article/025/0003514864?sid=102) · `Mar 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/trophy.svg" height="14" align="top" alt=""> &nbsp;**Grand Prize** — [Hyundai NGV HYPER AI Hackathon](https://www.beyondpost.co.kr/view.php?ud=20260205175252753192e75d13a3_30) · `Jan 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/trophy.svg" height="14" align="top" alt=""> &nbsp;**1st Place** — [FORIF Programming Club Ideathon](https://forif.org/announcement/34) · `Dec 2025`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/medal.svg" height="14" align="top" alt=""> &nbsp;**3rd Place** — [HySpark Startup Club Demo Day](https://hyspark.career.greetinghr.com/ko/main) · `Jul 2025`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/medal.svg" height="14" align="top" alt=""> &nbsp;**Excellence Award** — [Hanyang University Startup Academy](https://startup.hanyang.ac.kr/) · `Dec 2024`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/medal.svg" height="14" align="top" alt=""> &nbsp;**2nd Place** — [HUCC Cryptography Competition](https://sites.google.com/view/hucc/%ED%95%9C%EC%96%91%EC%95%94%ED%98%B8%EA%B3%B5%EB%AA%A8%EC%A0%84) (Hanyang University Cryptography Club) · `Oct 2024`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/medal.svg" height="14" align="top" alt=""> &nbsp;**Gold Medal** — WorldQuant BRAIN Consultant

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-activities.svg" width="95%" align="absmiddle" alt="🚀 Activities & Leadership — ASBG at HYU · Public AX Supporters · LG Aimers · Nexon HelloMate" /></summary>
<br/>

- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/cloud.svg" height="14" align="top" alt=""> &nbsp;**Founding Core Team** — [ASBG at HYU](https://asbg-hyu.vercel.app/#recruiting) (AWS Student Builders Group), weekly cloud study & hands-on workshops · `Aug 2026 – Present`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/landmark.svg" height="14" align="top" alt=""> &nbsp;**Youth Public AX Supporter** — [Ministry of the Interior and Safety](https://www.mois.go.kr) × NIA, built *Youth Money Map (청년머니맵)* and [an interactive rolling paper](https://github.com/Happ11quokka/group_card) · `Sep – Dec 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/trending-up.svg" height="14" align="top" alt=""> &nbsp;**Consultant** — WorldQuant BRAIN · IQC Stage 1 top 20%
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/cpu.svg" height="14" align="top" alt=""> &nbsp;**Participant** — [LG Aimers 8th cohort](https://www.lgaimers.ai/) · LG AI Research · `Jan – Feb 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/heart-handshake.svg" height="14" align="top" alt=""> &nbsp;**Coding Mentor** — [Nexon Foundation HelloMate](https://kr-newsroom.nexon.com/press-center/3399289) · `Sep 2025 – Jan 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/rocket.svg" height="14" align="top" alt=""> &nbsp;**Member** — [HySpark Startup Club](https://hyspark.career.greetinghr.com/ko/main) (3rd cohort) · `2024 – 2025`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/rocket.svg" height="14" align="top" alt=""> &nbsp;**Member** — [Hanyang Startup Academy](https://startup.hanyang.ac.kr/) (21st cohort) · `Sep – Dec 2024`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/shield.svg" height="14" align="top" alt=""> &nbsp;**Member** — [ICEWALL Security Club](https://github.com/hyu-icewall) · `Mar – Sep 2022`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/house.svg" height="14" align="top" alt=""> &nbsp;**Activity Director** — [Habitat for Humanity](https://www.habitat.or.kr/business/education) · `Sep 2021 – Dec 2022`

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- LATEST BLOG POSTS                                       -->
<!-- ══════════════════════════════════════════════════════ -->

<details>
<summary><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-blog.svg" width="95%" align="absmiddle" alt="📝 Latest Blog Posts — hpyquokka.tistory.com" /></summary>
<br/>

<!-- BLOG-POST-LIST:START -->
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/pen-line.svg" height="14" align="top" alt=""> &nbsp;[**[청년 공공AX 서포터즈] 1차 활동 후기: OT부터 공공 GitLab**](https://hpyquokka.tistory.com/entry/%EC%B2%AD%EB%85%84-%EA%B3%B5%EA%B3%B5AX-%EC%84%9C%ED%8F%AC%ED%84%B0%EC%A6%88-1%EC%B0%A8-%ED%99%9C%EB%8F%99-%ED%9B%84%EA%B8%B0-OT%EB%B6%80%ED%84%B0-%EA%B3%B5%EA%B3%B5-GitLab) · `대외활동` · `Sep 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/pen-line.svg" height="14" align="top" alt=""> &nbsp;[**Perch 4편. 운영·관측 — "장애가 나도 답변은 나가야 한다"**](https://hpyquokka.tistory.com/entry/Perch-4%ED%8E%B8-%EC%9A%B4%EC%98%81%C2%B7%EA%B4%80%EC%B8%A1-%E2%80%94-%EC%9E%A5%EC%95%A0%EA%B0%80-%EB%82%98%EB%8F%84-%EB%8B%B5%EB%B3%80%EC%9D%80-%EB%82%98%EA%B0%80%EC%95%BC-%ED%95%9C%EB%8B%A4) · `창업` · `May 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/pen-line.svg" height="14" align="top" alt=""> &nbsp;[**Perch 3편. Vision 헬스체크 — "사진 한 장이 진단을 자처하지 않게 하는 법"**](https://hpyquokka.tistory.com/entry/Perch-3%ED%8E%B8-Vision-%ED%97%AC%EC%8A%A4%EC%B2%B4%ED%81%AC-%E2%80%94-%EC%82%AC%EC%A7%84-%ED%95%9C-%EC%9E%A5%EC%9D%B4-%EC%A7%84%EB%8B%A8%EC%9D%84-%EC%9E%90%EC%B2%98%ED%95%98%EC%A7%80-%EC%95%8A%EA%B2%8C-%ED%95%98%EB%8A%94-%EB%B2%95) · `창업` · `May 2026`
- <img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/pen-line.svg" height="14" align="top" alt=""> &nbsp;[**초거대 언어 모델(LLM) 압축 — Compressing Large Language Models**](https://hpyquokka.tistory.com/entry/CLLM) · `LG Aimers` · `Jan 2026`
<!-- BLOG-POST-LIST:END -->

<a href="https://hpyquokka.tistory.com/"><img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/icons/lucide/arrow-right.svg" height="14" align="top" alt=""> &nbsp;More on hpyquokka.tistory.com</a>

</details>

<!-- ══════════════════════════════════════════════════════ -->
<!-- CONTACT                                                 -->
<!-- ══════════════════════════════════════════════════════ -->

<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/title-say-hi.svg" width="100%" alt="👋 Say hi" />

Always up for a conversation about ideas, engineering, or something wonderfully unexpected.

<div align="center">

[![Email](https://img.shields.io/badge/Email-limdongxian1207%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:limdongxian1207@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-donghyun--lim-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/donghyun-lim-b13289338/)
[![Tistory](https://img.shields.io/badge/Blog-hpyquokka.tistory-000000?style=for-the-badge&logo=tistory&logoColor=white)](https://hpyquokka.tistory.com/)

</div>

<!-- ══════════════════════════════════════════════════════ -->
<!-- FOOTER                                                  -->
<!-- ══════════════════════════════════════════════════════ -->

<div align="center">

![visitors](https://visitor-badge.laobi.icu/badge?page_id=Happ11quokka.Happ11quokka&left_color=002856&right_color=1c5fa8)

</div>

<img src="https://raw.githubusercontent.com/Happ11quokka/Happ11quokka/main/assets/pixel/footer.svg" width="100%" alt="Thanks for stopping by!" />
