<h1 align="center">Hi, I'm Driver</h1>

<p align="center">
  <a href="https://driver0.dev"><img src="https://img.shields.io/badge/driver0.dev-000000?style=flat&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://linkedin.com/in/drivera0"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

I mostly build backend software: databases, networked systems, and lately distributed systems in Go.

## What I'm building

**[Sightline](https://github.com/Drivera0/sightline)** · Python, OpenCV 5, YOLO11, FastAPI, React, TypeScript<br>
🥈 **2nd place, OpenCV AI Competition 2026, powered by AWS** (520 projects) · 🏆 **Best Use of Technology for Social Good, BCS Hackathon 2026**<br>
Helps search-and-rescue teams find a missing hiker in hundreds of drone photos. A detector ranks the photos, a person confirms every candidate, and a probability map shows where to search next. It never marks an area as cleared on its own. My team of four built the first version at BCS Hackathon 2026, where I owned the detector (recall about 0.86 on 101 test photos) and most of the website. I then extended it solo for the OpenCV competition: the detector runs on OpenCV 5, photos flow through a live cloud pipeline, and an AI agent proposes where drones and ground teams go next, with a search manager approving every move.

**[Pulse](https://github.com/Drivera0/pulse)** · Go, TypeScript, WebRTC, TimescaleDB<br>
Early warning for crowd crushes, using the phones already in the crowd. Instead of watching one phone at a time, it compares the timing of motion between neighbouring phones, which is how it tells a real push apart from dancing or a stadium wave. Built solo at StormHacks 2026. In simulation it handled 1,000 phones at 10,000 messages a second with no dropped connections, and it raised no false red alerts in 600 look-alike runs. It missed 22 of 160 push runs, and those are published next to the ones it caught. The Gemini API only writes the alert briefings; the Go server makes every detection decision. 297 tests run in GitHub Actions.

**[Multi Window](https://github.com/Drivera0/obsidian-multi-window)** · TypeScript, Obsidian API<br>
Open several full windows of the same Obsidian vault, each with its own sidebars and file explorer, so you can spread one vault across monitors. A window can show just one folder and be locked to it, windows can be combined and switched by number like browser tabs, and every window comes back on the same display after a restart. It makes no network requests, and its end-to-end tests drive a real copy of Obsidian through Chrome's DevTools protocol.

**[whorl-touch](https://github.com/Drivera0/whorl-touch-public)** · KiCad, nRF52840, Python<br>
A fingerprint-auth knob module for my NuPhy Air75 V3, with the full design history kept commit by commit. A Python preflight checks the board file before every fab order, after I learned the hard way that AI-written checkers can pass a broken design.

**Smaller projects:** [Places.ai](https://github.com/bcs-fotr/places-ai), a trip planner my team of four built in 24 hours at StormHacks 2025 (I owned the frontend integration, including the drag-and-drop itinerary builder), and a [wedding website template](https://github.com/Drivera0/wedding-website-template) with personal invitations, RSVPs and an admin dashboard.

## Other work I'd like to talk about

- **Networking:** five protocols built from the spec: an iterative DNS resolver in Java, a multithreaded POP3 server in C, a DICT client, a TCP sender with sliding-window flow control, and an IP router with longest-prefix match and NAT.
- **Backend:** a TypeScript/Express query engine and REST API, shipped by a team across four releases with code review and test suites.
- **Databases:** an Oracle SQL schema and Node.js backend, with nested aggregation and relational-division queries.
- **Now learning:** distributed systems in Go and parallel computation in Erlang.

UBC coursework stays off GitHub, but I'm happy to walk through any of it.

## Tools

<p>
  <img src="https://skillicons.dev/icons?i=go,py,ts,js,java,c,cpp,erlang&theme=dark" alt="Languages" />
  <br/>
  <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,react,opencv,postgres,sqlite,supabase,githubactions,linux,git&theme=dark" alt="Tools" />
</p>
