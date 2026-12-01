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

{{LINKS}}

{{STATS}}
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

{{FEATURED}}

Full index: [github.com/kleinpanic?tab=repositories](https://github.com/kleinpanic?tab=repositories) · retired work: [Archived](https://github.com/kleinpanic/Archived)

{{HARDWARE}}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Recently Active

{{RECENT}}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Languages

{{LANGUAGES}}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Hugging Face

{{HUGGINGFACE}}

{{PYPI}}

{{NPM}}

{{NOW}}

{{HIGHLIGHTS}}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kleinpanic/kleinpanic/output/snake-dark.svg" />
    <img alt="kleinpanic contribution graph, eaten by a snake" src="https://raw.githubusercontent.com/kleinpanic/kleinpanic/output/snake.svg" />
  </picture>
</p>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{{LAST_UPDATED}}

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=EA24F7&height=80&section=footer" />
</p>

<p align="center"><a href="https://kleinpanic.com">kleinpanic.com</a> · <a href="https://git.kleinpanic.com">git.kleinpanic.com</a></p>
