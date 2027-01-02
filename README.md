<!--
  Ayan Mishra — GitHub profile
  Linux-first builder. WinTune is one chapter, not the whole book.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:171a17,50:2547c9,100:1d7a46&amp;height=220&amp;section=header&amp;text=Ayan%20Mishra&amp;fontSize=56&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Linux-first%20builder%20%C2%B7%20systems%2C%20tools%20and%20real%20users&amp;descAlignY=58&amp;descSize=18" alt="Ayan Mishra — Linux-first builder" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=18&amp;duration=2800&amp;pause=900&amp;color=1D7A46&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=Linux+is+home.+Windows+is+a+bridge.;Measure+%E2%86%92+decide+%E2%86%92+apply+with+undo;Sysadmin+by+day%2C+builder+by+night;Many+projects.+One+rule%3A+show+your+work." alt="Linux is home. Windows is a bridge." />

**System Analyst / Linux–Unix System Administrator at Merck India (MGCC, Bengaluru)**

Building in public · beginner's honesty, engineer's receipts

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ayan%20Mishra-0a66c2?style=for-the-badge&labelColor=f4f5f2&logo=linkedin&logoColor=0a66c2)](https://www.linkedin.com/in/ayan-mishra-56b821252/)
[![Linux](https://img.shields.io/badge/home-Linux%20%2F%20Unix-171a17?style=for-the-badge&labelColor=f4f5f2&logo=linux&logoColor=171a17)](https://github.com/Ayan1302)
[![Building](https://img.shields.io/badge/building-in%20public-1d7a46?style=for-the-badge&labelColor=f4f5f2)](https://github.com/Ayan1302?tab=repositories)
[![Profile views](https://komarev.com/ghpvc/?username=Ayan1302&label=profile+views&color=2547c9&style=for-the-badge&labelColor=f4f5f2)](https://github.com/Ayan1302)

</div>

---

## Verdict first

I'm a **Linux-first builder** and a **System Analyst / Linux–Unix System
Administrator at Merck India (MGCC, Bengaluru)**. Servers, shells and careful
production changes are my day job; building tools for real people is what I
do with the rest of the terminal time.

My bias is simple: I trust systems I can inspect. Linux taught me that —
plain files, honest logs, reproducible setups, undo when you're wrong. I
carry that discipline into everything I build, including, ironically, a
Windows tool. WinTune is one chapter of that story, not the whole book.
There will be many more projects; this profile is the lab notebook.

I'm still learning Git and GitHub in public. Small releases, real-hardware
bugs, fixes, tests that grow when reality finds an edge case — the commit
history is part of the record.

## How I build

| Principle | What it means in practice |
| --- | --- |
| **Linux is home** | Inspectable systems, plain files, shell-first thinking, reproducibility over magic. |
| **Measure before changing** | Latency, load, storage, boot — numbers first, opinions after. |
| **Undo is a feature** | Preview, journal, apply, verify. Quarantine instead of auto-delete. |
| **Real users first** | If a non-technical person can't use it calmly, it isn't finished. Developer depth stays one click away. |
| **No placebo** | No RAM cleaners, no folklore tweaks, no promises the evidence can't cash. |

## The lab — public projects so far

Equal weight, different lessons. More coming.

### 🐧 Systems &amp; tools

- **[WinTune](https://github.com/Ayan1302/WinTune)** — the bridge project:
  a Linux sysadmin's discipline pointed at a home Windows PC. Declarative,
  reproducible optimisation — measure, decide, apply with undo, watch drift.
  Not a debloater. Calm report-card dashboard anyone can click through,
  commands and journals for developers underneath.
  *Python + PowerShell · 2 stars · code v1.22.2 · 547 tests · latest published exe v1.10.0 (unsigned, checksums included).*
  [![CI](https://github.com/Ayan1302/WinTune/actions/workflows/ci.yml/badge.svg)](https://github.com/Ayan1302/WinTune/actions/workflows/ci.yml)
  [![CodeQL](https://github.com/Ayan1302/WinTune/actions/workflows/codeql.yml/badge.svg)](https://github.com/Ayan1302/WinTune/actions/workflows/codeql.yml)
  [![Stars](https://img.shields.io/github/stars/Ayan1302/WinTune?style=flat-square&labelColor=f4f5f2&color=bd4b0f)](https://github.com/Ayan1302/WinTune)

- **[CVE Prioritiser](https://github.com/Ayan1302/cve-prioritiser)** — your
  server has hundreds of known vulnerabilities; which one do you fix first?
  Scans installed packages (dpkg/rpm, local or over SSH), then ranks every
  CVE by real-world exploit risk: CISA KEV first, then CVSS + EPSS. Shows
  the fixed version for each and alerts when a new KEV entry hits your system.
  *Python, zero dependencies · HTML report · tests + CI.*
  [![Tests](https://github.com/Ayan1302/cve-prioritiser/actions/workflows/tests.yml/badge.svg)](https://github.com/Ayan1302/cve-prioritiser/actions/workflows/tests.yml)

### 👁️ Applied experiments

- **[FaceDetection Attendance](https://github.com/Ayan1302/FaceDetection_Attendance_system)**
  — Python facial-recognition attendance before and after class, with a timer
  lock against early re-scanning. Systems that verify, not assume.
- **[This profile](https://github.com/Ayan1302/Ayan1302)** — the lab
  notebook itself, built in public like everything else here.

Private experiments stay private until they earn a public release — the
public list above is everything a visitor can actually open today.

## What's next

This is a lab, not a monument. Directions I'm actively exploring:

- **More Linux/Unix tooling** — the home turf deserves more of my build time:
  automation, observability, and sysadmin tools with the same evidence-first rules.
- **Declarative setups everywhere** — dotfiles thinking for every machine I touch.
- **Tools for non-technical users** — mom-simple surface, developer-deep engine.
- **Whatever real problem shows up next** — civic, systems, gaming networks,
  or something I haven't met yet.

Open to ideas, issues and collaboration. If a project here sparks something,
open an issue on it — or bring a problem worth measuring.

## Bench — tools I actually use

| Tool | What I use it for |
| --- | --- |
| **Linux / Unix** | Home. Day-job system administration at Merck India (MGCC, Bengaluru) |
| **Bash / shell** | Automation, glue, and thinking in pipelines |
| **Python** | Analysis, tooling, OpenCV experiments, testable logic |
| **PowerShell** | Windows audits and journal-first apply/undo (the bridge) |
| **HTML / CSS / JavaScript** | Single-file dashboards and web UIs |
| **GitHub Actions** | CI, CodeQL, builds and draft releases |
| **OpenCV** | Face-recognition attendance |
| **Windows** | The machine under measurement — respected, not worshipped |

No borrowed stack, no logo wall. If it is listed here, it is in the work.

## Field notes

- How much of a "slow PC" is measurable, and how much is folklore.
- Earning comparisons with Linux honestly — reproducibility and footprint, not slogans.
- Explaining permissions and security warnings without frightening non-technical users.
- Chasing CS2 / Valorant network spikes without blaming the wrong thing.

Away from the terminal: films, late-night R&amp;B, and ranked queues where the
network graph matters more than it probably should.

## Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Ayan1302&amp;show_icons=true&amp;bg_color=f4f5f2&amp;title_color=2547c9&amp;text_color=171a17&amp;icon_color=1d7a46&amp;border_color=dadcd5" alt="Ayan's GitHub stats" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ayan1302&amp;layout=compact&amp;bg_color=f4f5f2&amp;title_color=2547c9&amp;text_color=171a17&amp;border_color=dadcd5" alt="Ayan's most used languages" height="165" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Ayan1302&amp;background=f4f5f2&amp;stroke=dadcd5&amp;ring=2547c9&amp;fire=bd4b0f&amp;currStreakLabel=2547c9&amp;sideLabels=171a17&amp;dates=565d57" alt="Ayan's contribution streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ayan1302/Ayan1302/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ayan1302/Ayan1302/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/Ayan1302/Ayan1302/output/github-contribution-grid-snake.svg" alt="Ayan's contribution snake" />
</picture>

**Linux is home. Measure first. Keep the undo.**

[All repositories](https://github.com/Ayan1302?tab=repositories) ·
[LinkedIn](https://www.linkedin.com/in/ayan-mishra-56b821252/)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1d7a46,50:2547c9,100:171a17&amp;height=120&amp;section=footer&amp;animation=fadeIn" alt="" width="100%" />
