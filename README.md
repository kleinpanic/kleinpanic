<!-- ═══════════════════════════════════════════════════════════════════
     README.md is GENERATED from this template + profile.yml.
     Do not edit README.md directly. Regenerate with:
       pip install -r scripts/requirements.txt
       python3 scripts/generate_readme.py            # live (GITHUB_TOKEN optional)
       python3 scripts/generate_readme.py --fixtures tests/fixtures   # offline
     Lint + test:
       ruff check scripts/ tests/ && python3 -m unittest discover -s tests -v
     CI runs lint + tests on every PR and on pushes touching this file /
     profile.yml / scripts/ / tests/; it regenerates only on main (weekly,
     on manual dispatch, and on those pushes).
     ═══════════════════════════════════════════════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=EA24F7&height=100&section=header&text=kleinpanic&fontColor=ffffff&fontSize=40&fontAlignY=38&desc=systems+%7C+terminal+%7C+open+source&descAlignY=60&descSize=16" />
</p>

<div align="center">
<pre>
  _  ___     _      ___           _    
 | |/ / |___(_)_ _ | _ \__ _ _ _ (_)__ 
 | ' <| / -_) | ' \|  _/ _` | ' \| / _|
 |_|\_\_\___|_|_||_|_| \__,_|_||_|_\__|
</pre>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=2000&pause=100&multiline=true&width=700&height=125&color=EA24F7&lines=Linux+%7C+Debian+%7C+Arch+%7C+Neovim+%7C+DWM;C+%7C+Python+%7C+TypeScript+%7C+Rust+%7C+Bash;Systems+%C2%B7+Networking+%C2%B7+Terminal+Tools;Homelab+%C2%B7+PowerEdge+R630+%C2%B7+DGX+Spark+%C2%B7+WireGuard;DRM+Hater+%C2%B7+Privacy-First+%C2%B7+Self-Hosted" />

<p>
  <a href="https://kleinpanic.com"><img src="https://img.shields.io/badge/web-kleinpanic.com-EA24F7?style=flat-square&logo=firefox&logoColor=white" /></a>
  <a href="https://git.kleinpanic.com"><img src="https://img.shields.io/badge/git-git.kleinpanic.com-609926?style=flat-square&logo=gitea&logoColor=white" /></a>
  <a href="https://github.com/kleinpanic"><img src="https://img.shields.io/badge/github-kleinpanic-181717?style=flat-square&logo=github&logoColor=white" /></a>
  <a href="https://huggingface.co/kleinpanic93"><img src="https://img.shields.io/badge/huggingface-kleinpanic93-FF9D00?style=flat-square&logo=huggingface&logoColor=white" /></a>
  <a href="https://pypi.org/user/kleinpanic/"><img src="https://img.shields.io/badge/pypi-kleinpanic-3776AB?style=flat-square&logo=pypi&logoColor=white" /></a>
</p>

<pre>
┌─ kleinpanic ─────────────────────────────────────────┐
│  68 repos  ·  12 followers  ·  27★  ·  2 forks       │
└──────────────────────────────────────────────────────┘
</pre>
</div>

```
┌─────────────────────────────────────────────────────────────┐
│  Systems tinkerer. Linux developer. Terminal-first.         │
│  I write things that talk to hardware, run in the terminal, │
│  or solve a problem I couldn't find a good solution for.    │
│  Privacy-first. Self-hosted where it makes sense. No DRM.   │
└─────────────────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Setup

```
┌──────────────────┬──────────────────────────────────────────────────────┐
│  OS              │  Debian 13 (Trixie)  ·  Arch Linux                   │
│  WM              │  DWM                                                 │
│  Editor          │  Neovim                                              │
│  Shell           │  Zsh                                                 │
│  Terminal        │  st                                                  │
├──────────────────┼──────────────────────────────────────────────────────┤
│  Workstations    │  Dell Inspiron (x2)  ·  MacBook Pro                  │
│  Server          │  Dell PowerEdge R630                                 │
│  AI              │  NVIDIA DGX Spark                                    │
│  SBCs            │  Raspberry Pi 5  ·  Raspberry Pi 4                   │
│  Edge            │  DigitalOcean droplet                                │
└──────────────────┴──────────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Homelab

Everything I run, I run myself. One rack server behind a hardened edge, plus an AI box and a few Pis.

```
                 ┌───────────────────────────────┐        
 internet ─────> │  edge VPS  ·  Debian 13       │        
                 │  HAProxy  ·  CrowdSec  ·  TLS │        
                 └───────────────┬───────────────┘        
                                 │  WireGuard             
                 ┌───────────────┴───────────────┐        
                 │  PowerEdge R630  ·  Arch      │        
                 │  Gitea · Jellyfin · Minecraft │        
                 │  notes wiki · Netdata         │        
                 └───────┬───────────────┬───────┘        
                         │               │                
        ┌────────────────┴───┐   ┌───────┴───────────────┐
        │  DGX Spark         │   │  Raspberry Pi 5 / 4   │
        │  local LLMs · RAG  │   │  alarm-pi · Ai-Pi-Cam │
        └────────────────────┘   └───────────────────────┘
        power: 2× CyberPower UPS on NUT → ups-orchestrator
```

<p align="center">
  <a href="https://kleinpanic.com"><img src="https://img.shields.io/badge/web-kleinpanic.com-EA24F7?style=for-the-badge&logo=firefox&logoColor=white" /></a>
  &nbsp;
  <a href="https://git.kleinpanic.com"><img src="https://img.shields.io/badge/git-git.kleinpanic.com-609926?style=for-the-badge&logo=gitea&logoColor=white" /></a>
</p>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## [kleinpanic.com](https://kleinpanic.com)

The site is `w3m`, `lynx`, and `curl` compliant.

```bash
curl https://kleinpanic.com        # browse from the terminal
curl https://kleinpanic.com/ip     # check your public IP
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,py,bash,ts,js,swift,java,rust,arduino&perline=9&theme=dark" />
  <br/>
  <img src="https://skillicons.dev/icons?i=linux,debian,arch,neovim,git,docker,nginx,githubactions,raspberrypi&perline=9&theme=dark" />
  <br/>
  <img src="https://skillicons.dev/icons?i=sqlite,mongodb,fastapi,flask,tailwind,astro,github,cmake&perline=8&theme=dark" />
</p>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Featured Projects

| Repo | About | Lang | ★ |
| --- | --- | --- | --- |
| [fblogin](https://github.com/kleinpanic/fblogin) | fblogin is a lightweight, framebuffer-based login manager for Debian. It replaces tty1 with… | C | 2 |
| [toralizer](https://github.com/kleinpanic/toralizer) | Toralizer is a small, LD_PRELOAD-based tool that intercepts a program’s outgoing network… | C | 1 |
| [obd-dashboard](https://github.com/kleinpanic/obd-dashboard) | Real-time web dashboard for OBD-II vehicle data | Python | 3 |
| [memory-spark](https://github.com/kleinpanic/memory-spark) | 15-stage RAG pipeline with dynamic reranker gating, RRF fusion, and asymmetric embeddings.… | TypeScript | 1 |
| [datahall](https://github.com/kleinpanic/datahall) | An interactive educational museum of database internals — storage engines, concurrency… | TypeScript | 0 |
| [xcode-mcp-suite](https://github.com/kleinpanic/xcode-mcp-suite) | SDK, CLI, and MCP proxy for Xcode's agentic coding bridge (xcrun mcpbridge) — Xcode 26.3+ | TypeScript | 1 |
| [GSD-OC](https://github.com/kleinpanic/GSD-OC) | GSD lifecycle orchestration as a native OpenClaw plugin — enforced… | TypeScript | 1 |
| [lumos](https://github.com/kleinpanic/lumos) | Linux CLI for backlight brightness: sysfs laptop panels, experimental external monitors | C | 1 |

Full index: [github.com/kleinpanic?tab=repositories](https://github.com/kleinpanic?tab=repositories) · retired work: [Archived](https://github.com/kleinpanic/Archived)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Hardware & Firmware

| Repo | About | Lang | ★ |
| --- | --- | --- | --- |
| [NMMiner-ESP32-Series](https://github.com/kleinpanic/NMMiner-ESP32-Series) | PanicMiner: touchscreen firmware for the ESP32 Cheap Yellow Display miner, plus recovery tools | C | 0 |
| [Monoprice-MP10-V72-Y-Boundary-Firmware-Patch](https://github.com/kleinpanic/Monoprice-MP10-V72-Y-Boundary-Firmware-Patch) | Patched v72 firmware that keeps the MP10's bed from slamming past its Y limit in calibration | C | 1 |
| [Ai-Pi-Cam](https://github.com/kleinpanic/Ai-Pi-Cam) | Pi 4 + camera as an offline AI camera: TFLite detection, live MJPEG stream, no cloud | Python | 0 |
| [alarm-pi](https://github.com/kleinpanic/alarm-pi) | Headless Raspberry Pi alarm clock with a CLI and a Tailwind LAN web UI (live dismiss/snooze… | Python | 0 |
| [ups-orchestrator](https://github.com/kleinpanic/ups-orchestrator) | NUT-driven UPS power-event monitor with beautiful per-UPS Discord embeds (homelab, dual… | Python | 0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Recently Active

| Repo | About | Last push |
| --- | --- | --- |
| [fdm-material-atlas](https://github.com/kleinpanic/fdm-material-atlas) | Interactive FDM/FFF material selector and technical reference atlas | 2026-12-28 |
| [ghost-pipeline](https://github.com/kleinpanic/ghost-pipeline) | iMessage drafting agent — drafts replies in Klein's voice, sends only after an owner… | 2026-12-27 |
| [CS3704-Canvas-Project](https://github.com/kleinpanic/CS3704-Canvas-Project) | CS3704 Canvas Project - team-maintained Canvas TUI and shared-core architecture repo | 2026-12-27 |
| [GSD-OC](https://github.com/kleinpanic/GSD-OC) | GSD lifecycle orchestration as a native OpenClaw plugin — enforced… | 2026-12-27 |
| [FleaMarketAI](https://github.com/kleinpanic/FleaMarketAI) | AI API key discovery and validation tool — scans public GitHub repos/gists for leaked… | 2026-12-26 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Languages

**Python** 24 · **C** 15 · **TypeScript** 9 · **Shell** 8 · **JavaScript** 4 · **HTML** 2  
<sub>62 owned repos with a detected primary language</sub>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Hugging Face

Everything under [huggingface.co/kleinpanic93](https://huggingface.co/kleinpanic93), refreshed weekly.

**Models**

| Model | Downloads | Likes |
| --- | --- | --- |
| [Nemotron-Terminal-32B-NVFP4](https://huggingface.co/kleinpanic93/Nemotron-Terminal-32B-NVFP4) | 56 | 1 |
| [Qwen3-Coder-30B-A3B-Instruct-NVFP4](https://huggingface.co/kleinpanic93/Qwen3-Coder-30B-A3B-Instruct-NVFP4) | 114 | 1 |
| [Qwen4-35B-A3B-Uncensored-NVFP4](https://huggingface.co/kleinpanic93/Qwen4-35B-A3B-Uncensored-NVFP4) | 253 | 0 |
| [Qwen4-35B-A3B-NVFP4](https://huggingface.co/kleinpanic93/Qwen4-35B-A3B-NVFP4) | 177 | 0 |
| [Qwen4-35B-A3B-abliterated-NVFP4](https://huggingface.co/kleinpanic93/Qwen4-35B-A3B-abliterated-NVFP4) | 30 | 0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Currently

- PanicMiner: custom touchscreen firmware for an ESP32 CYD miner
- datahall: an interactive museum of database internals
- fdm-material-atlas: a 3D-printing material selector and reference
- memory-spark: 15-stage RAG pipeline on the DGX Spark

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Things I've built that I actually use

<details>
<summary><kbd>obdc</kbd> — car computer for any OBD-II vehicle (CLI + live web dashboard)</summary>
<br/>

```bash
$ obdc server start     # mobile-first dashboard on :9000, 4 Hz WebSocket push
$ obdc get RPM          # read a single sensor
$ obdc dtc              # diagnostic trouble codes
$ obdc db export --csv  # every logged drive, fully offline
```

</details>

<details>
<summary><kbd>alarm</kbd> — headless Raspberry Pi alarm clock you can snooze from your phone</summary>
<br/>

```bash
$ alarm add --label "Gym" --time 06:30 --days mon,wed,fri --irritable
$ alarm next
$ alarm snooze --minutes 10   # or tap snooze on the LAN web UI
$ alarm skip 1 tomorrow
```

</details>

<details>
<summary><kbd>toralizer</kbd> — transparent Tor proxy for any program</summary>
<br/>

```bash
$ toralize curl https://check.torproject.org/api/ip
# → routes curl's TCP connects through Tor's SOCKS5 port via LD_PRELOAD
# → no app config needed, works on anything dynamically linked

$ toralize wget https://example.com/somefile.zip
```

</details>

<details>
<summary><kbd>lumos</kbd> — Linux backlight control (laptop panel, external monitors experimental)</summary>
<br/>

```bash
$ lumos -s 70             # set laptop backlight to 70% via sysfs
$ lumos -a down -n        # step down, no popup (for keybindings)
$ lumos -r                # show current brightness
$ lumos -x HDMI-1 -s 70   # external monitor (experimental)
```

</details>

<details>
<summary><kbd>quicknotes</kbd> — terminal sticky notes with VimWiki integration</summary>
<br/>

```bash
$ quicknotes add "fix the lumos external-monitor edge case"
$ quicknotes ls
  [0] fix the lumos external-monitor edge case
  [1] read more about libsodium streams

$ quicknotes nb     # opens a VimWiki scratchpad in Neovim
```

</details>

<details>
<summary><kbd>OSLA</kbd> — offline LICENSE generator</summary>
<br/>

```bash
$ osla mit                # write ./LICENSE from the MIT template
$ osla --list             # list licenses and their aliases
$ osla -D gpl-3.0         # short description of a license
$ osla apache --stdout    # print Apache-2.0 instead of writing it
```

</details>

<details>
<summary><kbd>bx</kbd> — encrypted, resumable backups over SSH</summary>
<br/>

```bash
$ bx client sync /home/klein user@server:/backups
# → BLAKE3 hashed, libsodium encrypted, zstd compressed
# → resumable, SQLite manifest, deduped

$ bx server start   # run as a backup receive daemon
```

</details>

<details>
<summary><kbd>fblogin</kbd> — framebuffer display manager</summary>
<br/>

```text
# Replaces getty entirely — runs directly on /dev/fb0
# PAM auth + fprintd fingerprint support
# No X11, no Wayland, no display server needed at boot
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kleinpanic/kleinpanic/output/snake-dark.svg" />
    <img alt="kleinpanic contribution graph, eaten by a snake" src="https://raw.githubusercontent.com/kleinpanic/kleinpanic/output/snake.svg" />
  </picture>
</p>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

<p align="center"><sub>Last refreshed 2026-12-28 · generated from <a href="profile.yml">profile.yml</a> + live GitHub / Hugging Face data by <a href="scripts/generate_readme.py">scripts/generate_readme.py</a></sub></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=EA24F7&height=80&section=footer" />
</p>

<p align="center"><a href="https://kleinpanic.com">kleinpanic.com</a> · <a href="https://git.kleinpanic.com">git.kleinpanic.com</a></p>
