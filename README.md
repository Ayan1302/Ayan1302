<!--
  Ayan Mishra — GitHub profile
  Design note: this borrows WinTune's own editorial report-card language:
  warm paper, ink, one calm blue, plain verdicts before detail.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2547c9,100:1d7a46&height=220&section=header&text=Ayan%20Mishra&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Windows%20tools%20that%20show%20their%20work&descAlignY=58&descSize=18" alt="Ayan Mishra — Windows tools that show their work" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=2547C9&center=true&vCenter=true&width=760&lines=Measure+%E2%86%92+decide+%E2%86%92+apply+with+undo;Mom-simple.+Developer-deep.;Linux+sysadmin+building+Windows+tools;No+placebo+tweaks.+Only+evidence." alt="Measure, decide, apply with undo — mom-simple, developer-deep" />

**System Analyst / Linux–Unix System Administrator at Merck India (MGCC, Bengaluru)**

Building in public · beginner's honesty, engineer's receipts

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ayan%20Mishra-0a66c2?style=for-the-badge&labelColor=f4f5f2&logo=linkedin&logoColor=0a66c2)](https://www.linkedin.com/in/ayan-mishra-56b821252/)
[![WinTune](https://img.shields.io/badge/flagship-WinTune-2547c9?style=for-the-badge&labelColor=f4f5f2)](https://github.com/Ayan1302/WinTune)
[![Tests](https://img.shields.io/badge/tests-547-1d7a46?style=for-the-badge&labelColor=f4f5f2)](https://github.com/Ayan1302/WinTune/actions)
[![Licence](https://img.shields.io/badge/licence-MIT-171a17?style=for-the-badge&labelColor=f4f5f2)](https://github.com/Ayan1302/WinTune/blob/main/LICENSE)
[![Profile views](https://komarev.com/ghpvc/?username=Ayan1302&label=profile+views&color=2547c9&style=for-the-badge&labelColor=f4f5f2)](https://github.com/Ayan1302)

</div>

---

## Verdict first

By day I’m a **System Analyst / Linux–Unix System Administrator at Merck
India (MGCC, Bengaluru)** — servers, systems and the discipline of changing
production carefully. WinTune is that same discipline pointed at a home PC:
measure, preview, journal, undo.

Most Windows “optimisers” ask you to trust a promise. I wanted the opposite:
a tool that measures the machine, explains what it found in plain words,
previews every change, writes an undo journal before touching anything, and
then proves whether the change helped.

That tool is **[WinTune](https://github.com/Ayan1302/WinTune)** — not a
debloater, not a registry-tweak pack, and not an FPS promise. It audits
network, memory, storage, processes, boot, battery and app updates; turns the
results into a calm report card; and offers only fixes it can justify and
reverse. Defender, the firewall, Windows Update and Windows services stay on.

I’m still learning Git and GitHub in public. The commit history is part of
the record: small releases, real-hardware bugs, fixes, and tests that grow
every time reality finds an edge case.

## The report card I build to

| Check | Grade | What it means here |
| --- | :---: | --- |
| Evidence before changes | **A** | Latency, jitter, loss, memory pressure, storage and boot history are measured first. |
| Undo | **A** | Preview, journal, apply, verify. Quarantine instead of auto-delete. |
| Plain language | **A−** | “Your Downloads folder has loose files” before any jargon. |
| Developer depth | **B+** | The same engine is available as commands, JSON, journals and profiles. |
| Placebo tweaks | **—** | Deliberately absent: no RAM cleaners, Nagle folklore or magic registry packs. |
| Distribution | **In progress** | Code signing, Winget and a wider first-user test are the honest next gaps. |

## Two readers, one engine

| If you are… | WinTune should feel like… |
| --- | --- |
| **My mom** | Double-click, read the verdict, tap **Preview → Do it → Undo**. No PowerShell, no scary red warnings, nothing irreversible. |
| **A developer like me** | The same fixes as PowerShell/Python commands, structured results, journals, tests and a declarative `wintune.json` profile. |

That split is the product: **powerful enough to inspect, calm enough to hand
to family.**

## Flagship: WinTune

**Current state, honestly:** code **v1.22.2** · **547 tests** · latest
published exe **v1.10.0**. The newest work is in the repository/ZIP path
until the next exe release is tagged, tested and published. The exe is
currently unsigned, so SmartScreen may warn; releases include checksums.

- **Network, because games taught me to care:** gateway and internet latency,
  jitter, packet loss, bufferbloat, DNS timing and Wi-Fi placement — built
  from chasing CS2 and Valorant spikes without blaming the wrong thing.
- **Storage without fear:** organise loose files, find hash-verified exact
  duplicates, quarantine extras, relocate heavy folders, and undo from a
  journal. Cross-drive copies get explicit warnings and progress.
- **A dashboard that behaves like a report card:** short summary, grades,
  calm fix cards, a full fix catalogue, **Fix what’s safe**, and
  before → after proof that admits when a measurement did not improve.
- **History that notices drift:** if DNS changes back or startup creep
  returns, WinTune should say so instead of making you rediscover it.
- **Safety as a feature:** localhost-only dashboard bridge, single-use plans,
  protected-folder refusals, open-file and OneDrive-placeholder checks, and
  no telemetry or uploads.

[![CI](https://github.com/Ayan1302/WinTune/actions/workflows/ci.yml/badge.svg)](https://github.com/Ayan1302/WinTune/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Ayan1302/WinTune/actions/workflows/codeql.yml/badge.svg)](https://github.com/Ayan1302/WinTune/actions/workflows/codeql.yml)
[![Latest release](https://img.shields.io/github/v/release/Ayan1302/WinTune?style=flat-square&labelColor=f4f5f2&color=2547c9)](https://github.com/Ayan1302/WinTune/releases)
[![Stars](https://img.shields.io/github/stars/Ayan1302/WinTune?style=flat-square&labelColor=f4f5f2&color=bd4b0f)](https://github.com/Ayan1302/WinTune)

The earlier prototype lives in
**[WinTune-legacy](https://github.com/Ayan1302/WinTune-legacy)**. I keep it
visible because the rebuild makes more sense when you can see what it learned
from.

## Earlier work — where the habits came from

WinTune is the flagship, not the first attempt. The public trail before it:

- **[NagrikSetu](https://github.com/Ayan1302/NagrikSetu)** — civic problem
  reporting for citizens and authorities: photo/location complaints, tracking,
  categories and an admin dashboard. React + TypeScript + Tailwind, built
  mobile-first. This is where "the non-technical user comes first" started.
- **[CRM](https://github.com/Ayan1302/CRM)** — full-stack CRM portal for
  customers, invoices, inventory and expenses. React/Vite frontend,
  Node/Express backend, MongoDB Atlas, deployed across Netlify and Render.
- **[FaceDetection Attendance](https://github.com/Ayan1302/FaceDetection_Attendance_system)**
  — Python/OpenCV face-recognition attendance with a timer lock against
  early re-scanning. Early proof I like systems that verify, not assume.
- **[Demo](https://github.com/Ayan1302/Demo)** — my first Git repository.
  Kept visible on purpose; everyone starts somewhere.

The thread across all of it: practical problems, real users, and tools that
have to work outside a tutorial.

## Field notes

Things I’m actively learning or testing:

- How much of a “slow PC” is measurable, and how much is folklore.
- Whether a declarative profile can make a fresh Windows laptop feel like
  *your* laptop in one verified pass.
- How to explain administrator permission, SmartScreen and Controlled Folder
  Access without frightening a non-technical user.
- What code signing and Winget require for an independent Windows tool.
- How to earn comparisons with Linux honestly — through reproducibility and
  idle footprint, not slogans.

Away from the terminal: films, late-night R&B, and ranked queues where the
network graph matters more than it probably should.

## Bench — tools I actually use

| Tool | What I use it for |
| --- | --- |
| **PowerShell** | Windows audits, collectors, journal-first apply and undo |
| **Python** | Analysis, dashboard bridge, packaging and testable logic |
| **HTML / CSS / JavaScript** | The single-file WinTune report-card dashboard |
| **Pester + Python tests** | Regression guards for real bugs found on real laptops |
| **GitHub Actions** | CI, CodeQL, Windows exe builds and draft releases |
| **PyInstaller** | Turning the launcher into a double-clickable `WinTune.exe` |
| **Linux / Unix** | Day job: system administration at Merck India (MGCC, Bengaluru) |
| **Windows** | The machine under measurement — event logs, adapters, storage and all |
| **React / TypeScript / Tailwind** | NagrikSetu civic app and CRM frontend |
| **Node / Express / MongoDB** | CRM backend, invoices, inventory and expenses |
| **OpenCV** | Face-recognition attendance experiments |

No borrowed stack, no logo wall. If it is listed here, it is in the work.

## Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Ayan1302&show_icons=true&bg_color=f4f5f2&title_color=2547c9&text_color=171a17&icon_color=1d7a46&border_color=dadcd5" alt="Ayan's GitHub stats" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ayan1302&layout=compact&bg_color=f4f5f2&title_color=2547c9&text_color=171a17&border_color=dadcd5" alt="Ayan's most used languages" height="165" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Ayan1302&background=f4f5f2&stroke=dadcd5&ring=2547c9&fire=bd4b0f&currStreakLabel=2547c9&sideLabels=171a17&dates=565d57" alt="Ayan's contribution streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ayan1302/Ayan1302/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ayan1302/Ayan1302/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/Ayan1302/Ayan1302/output/github-contribution-grid-snake.svg" alt="Ayan's contribution snake" />
</picture>

**Measure first. Change only what the numbers justify. Keep the undo.**

[Try WinTune](https://github.com/Ayan1302/WinTune) ·
[Read the releases](https://github.com/Ayan1302/WinTune/releases) ·
[Open an issue](https://github.com/Ayan1302/WinTune/issues)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1d7a46,100:2547c9&height=120&section=footer&animation=fadeIn" alt="" width="100%" />
