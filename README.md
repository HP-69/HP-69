<div align="center">

<!-- OPEN AURORA HERO (ASPIRING SOFTWARE ENGINEER) -->
<img src="assets/hero-banner.svg" alt="Hard Patel — Aspiring Software Engineer" width="100%" />

<br />

<!-- SOCIAL BADGES WITH OFFICIAL LOGOS (NO EMAIL) -->
<p align="center">
  <a href="https://github.com/HP-69">
    <img src="https://img.shields.io/badge/GitHub-@HP--69-38bdf8?style=for-the-badge&logo=github&logoColor=f8fafc&labelColor=0f172a" alt="GitHub @HP-69" />
  </a>
  &nbsp;&nbsp;
  <a href="https://codeforces.com/profile/Megatronus69">
    <img src="https://img.shields.io/badge/Codeforces-@Megatronus69-fbbf24?style=for-the-badge&logo=codeforces&logoColor=f8fafc&labelColor=0f172a" alt="Codeforces @Megatronus69" />
  </a>
</p>

<!-- ANCHOR NAV -->
<p align="center">
  <sub>
    <a href="#projects"><strong>Projects</strong></a>
    &nbsp;·&nbsp;
    <a href="#tech-stack"><strong>Tech Stack</strong></a>
    &nbsp;·&nbsp;
    <a href="#github-stats"><strong>GitHub Stats</strong></a>
    &nbsp;·&nbsp;
    <a href="#competitive-programming"><strong>Competitive Programming</strong></a>
  </sub>
</p>

</div>

<br />

<!-- SECTION 01: CONTRIBUTION HEATMAP SNAKE (TOP) -->
<a id="heatmap-snake"></a>
<p align="center">
  <img src="assets/header-01-snake.svg" alt="01 Contribution Heatmap & Snake" width="100%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HP-69/HP-69/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/HP-69/HP-69/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/HP-69/HP-69/output/github-contribution-grid-snake-dark.svg" alt="HP-69 Contribution Heatmap Snake" width="100%" />
  </picture>
</p>

<br />

<!-- SECTION 02: PROJECTS & ANIMATED WORKFLOWS -->
<a id="projects"></a>
<p align="center">
  <img src="assets/header-02-projects.svg" alt="02 Projects & Animated Workflows" width="100%" />
</p>

<!-- P4: ROUNDONE -->
<p align="center">
  <a href="https://github.com/HP-69/RoundOne">
    <img src="assets/projects/p4-header.svg" alt="RoundOne — Real-Time AI Voice Interviewer" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Next.js_16-0f172a?style=flat-square&logo=nextdotjs&logoColor=f8fafc" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=3178c6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/LangGraph-0f172a?style=flat-square&logo=langchain&logoColor=a78bfa" alt="LangGraph" />
  <img src="https://img.shields.io/badge/OpenAI_Realtime-0f172a?style=flat-square&logo=webrtc&logoColor=fb7185" alt="OpenAI Realtime WebRTC" />
  <img src="https://img.shields.io/badge/Deepgram-0f172a?style=flat-square&logo=deepgram&logoColor=38bdf8" alt="Deepgram Nova-3" />
  <img src="https://img.shields.io/badge/PostgreSQL-0f172a?style=flat-square&logo=postgresql&logoColor=34d399" alt="PostgreSQL" />
</p>

<p align="center">
  <img src="assets/workflows/roundone.svg" alt="RoundOne Real Code Flow" width="100%" />
</p>

- Real-time AI voice interviewer combining **OpenAI Realtime WebRTC** calls (with a server-side sideband conductor), **Deepgram Nova-3** streaming STT via 30s server-minted tokens, and **GitHub** repo/README context ingestion.
- Powered by a **LangGraph `StateGraph`** with a 3-rung adaptive depth ladder, single-call turn evaluation with **Gemini → Groq** failover, verbatim quote verification (`locateQuote()`), and **PostgreSQL + Prisma 7** optimistic transactions.

<br />

<!-- P1: STREAMLOG -->
<p align="center">
  <a href="https://github.com/HP-69/StreamLog">
    <img src="assets/projects/p1-header.svg" alt="StreamLog — Persistent Event Streaming Broker" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/C%2B%2B23-0f172a?style=flat-square&logo=cplusplus&logoColor=38bdf8" alt="C++23" />
  <img src="https://img.shields.io/badge/TCP_Sockets-0f172a?style=flat-square&logo=gnubash&logoColor=a78bfa" alt="TCP Sockets" />
  <img src="https://img.shields.io/badge/CRC--32-0f172a?style=flat-square&logo=shield&logoColor=fb7185" alt="CRC-32" />
  <img src="https://img.shields.io/badge/Zero_Deps-0f172a?style=flat-square&logo=cplusplus&logoColor=34d399" alt="Zero Dependencies" />
</p>

<p align="center">
  <img src="assets/workflows/streamlog.svg" alt="StreamLog Real Code Flow" width="100%" />
</p>

- Single-node persistent event streaming broker built in **pure C++23** using raw TCP sockets, files, and threads with **zero runtime dependencies**.
- Organizes topics into partitioned append-only 10 MB segment logs with a **sparse in-memory index**, **CRC-32** torn-write recovery, a background 1s flusher thread, and consumer group offsets saved via atomic file replace.

<br />

<!-- P5: OPENROOM -->
<p align="center">
  <a href="https://github.com/HP-69/OpenRoom">
    <img src="assets/projects/p5-header.svg" alt="OpenRoom — Peer-to-Peer Video & Voice Calling" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React_19-0f172a?style=flat-square&logo=react&logoColor=61dafb" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=3178c6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-0f172a?style=flat-square&logo=vite&logoColor=a78bfa" alt="Vite" />
  <img src="https://img.shields.io/badge/Express_5-0f172a?style=flat-square&logo=express&logoColor=f8fafc" alt="Express 5" />
  <img src="https://img.shields.io/badge/Socket.IO-0f172a?style=flat-square&logo=socketdotio&logoColor=f8fafc" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/WebRTC-0f172a?style=flat-square&logo=webrtc&logoColor=34d399" alt="WebRTC" />
</p>

<p align="center">
  <img src="assets/workflows/openroom.svg" alt="OpenRoom Real Code Flow" width="100%" />
</p>

- Zero-signup Zoom-style group video & voice calling app with **screen sharing**, live room chat, raised hands, emoji reactions, active-speaker highlight, and automatic reconnect.
- **Express 5** manages 6-char in-memory rooms (cap 8, 5m empty TTL) and **Socket.IO** relays WebRTC handshakes while audio, video, and screen tracks flow directly **peer-to-peer** using `sender.replaceTrack()`.

<br />

<!-- P6: PATCHWORK -->
<p align="center">
  <a href="https://github.com/HP-69/PatchWork">
    <img src="assets/projects/p6-header.svg" alt="PatchWork — CRDT Collaborative Markdown & Code Editor" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=3178c6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js_16-0f172a?style=flat-square&logo=nextdotjs&logoColor=f8fafc" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/CodeMirror_6-0f172a?style=flat-square&logo=codemirror&logoColor=fbbf24" alt="CodeMirror 6" />
  <img src="https://img.shields.io/badge/WebSocket-0f172a?style=flat-square&logo=socketdotio&logoColor=38bdf8" alt="WebSocket" />
  <img src="https://img.shields.io/badge/Prisma-0f172a?style=flat-square&logo=prisma&logoColor=a78bfa" alt="Prisma" />
  <img src="https://img.shields.io/badge/PostgreSQL-0f172a?style=flat-square&logo=postgresql&logoColor=34d399" alt="PostgreSQL" />
</p>

<p align="center">
  <img src="assets/workflows/patchwork.svg" alt="PatchWork Real Code Flow" width="100%" />
</p>

- Real-time collaborative Markdown & code editor powered by a **hand-rolled RGA sequence CRDT** in zero-dependency TypeScript (`packages/crdt`) with Lamport IDs, per-user undo/redo, live cursors, and KaTeX/14-language preview.
- Full offline editing via an **IndexedDB outbox** and version-vector **WebSocket sync** (`store-then-broadcast`) backed by an append-only **PostgreSQL `Op` log** and **Snapshot checkpoints**.

<br />

<!-- P3: PING -->
<p align="center">
  <a href="https://github.com/HP-69/Ping">
    <img src="assets/projects/p3-header.svg" alt="Ping — Real-Time Messaging & Media Platform" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React_19-0f172a?style=flat-square&logo=react&logoColor=61dafb" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-0f172a?style=flat-square&logo=vite&logoColor=a78bfa" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0f172a?style=flat-square&logo=tailwindcss&logoColor=38bdf8" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Express_5-0f172a?style=flat-square&logo=express&logoColor=f8fafc" alt="Express 5" />
  <img src="https://img.shields.io/badge/Socket.IO-0f172a?style=flat-square&logo=socketdotio&logoColor=f8fafc" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/MongoDB-0f172a?style=flat-square&logo=mongodb&logoColor=47a248" alt="MongoDB" />
</p>

<p align="center">
  <img src="assets/workflows/ping.svg" alt="Ping Real Code Flow" width="100%" />
</p>

- Full-stack real-time chat platform featuring **E2EE private rooms**, offline message queueing (**LocalForage**), 24h statuses, and per-person read receipts.
- Backed by **Express 5 REST routes**, a **Socket.IO gateway** (`gateway.js`, `hub.js`), a background **sweeper job** for expired statuses and empty rooms, **Mongoose**, and **GridFS** chunked media uploads.

<br />

<!-- P2: NANODB -->
<p align="center">
  <a href="https://github.com/HP-69/NanoDB">
    <img src="assets/projects/p2-header.svg" alt="NanoDB — Relational Database Engine in TypeScript" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=3178c6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js_22%2B-0f172a?style=flat-square&logo=nodedotjs&logoColor=5fa04e" alt="Node.js 22+" />
  <img src="https://img.shields.io/badge/SQL-0f172a?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNjBhNWZhIiBzdHJva2Utd2lkdGg9IjIuMiI+PGVsbGlwc2UgY3g9IjEyIiBjeT0iNS41IiByeD0iOCIgcnk9IjMiLz48cGF0aCBkPSJNNCA1LjV2MTNjMCAxLjY2IDMuNTggMyA4IDNzOC0xLjM0IDgtM3YtMTNNNCAxMmMwIDEuNjYgMy41OCAzIDggM3M4LTEuMzQgOC0zIi8+PC9zdmc%2B" alt="SQL" />
  <img src="https://img.shields.io/badge/Zero_Deps-0f172a?style=flat-square&logo=typescript&logoColor=fb7185" alt="Zero Dependencies" />
</p>

<p align="center">
  <img src="assets/workflows/nanodb.svg" alt="NanoDB Layered Architecture Flow" width="100%" />
</p>

- SQLite-style relational database written from scratch in **TypeScript** with **zero runtime dependencies**, organized into 7 strict layers (`repl`, `sql`, `exec`, `catalog`, `btree`, `storage`, `txn`).
- Stores tables and secondary indexes inside a single **`MINIDB01`** file using **4 KB paged B+ trees**, cost-aware `EXPLAIN` planning, before-image rollbacks, and **CRC-32 + fsync WAL** crash recovery.

<br />

<!-- SECTION 03: TECH STACK & CS FUNDAMENTALS -->
<a id="tech-stack"></a>
<p align="center">
  <img src="assets/header-03-stack.svg" alt="03 Tech Stack & CS Fundamentals" width="100%" />
</p>

<p align="center">
  <img src="assets/tech-stack.svg" alt="Tech Stack and CS Fundamentals" width="100%" />
</p>

<br />

<!-- SECTION 04: GITHUB STATS & STREAK -->
<a id="github-stats"></a>
<p align="center">
  <img src="assets/header-04-stats.svg" alt="04 GitHub Stats & Streak" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Contributions-829%2B-38bdf8?style=flat-square&labelColor=0f172a&logo=github&logoColor=f8fafc" alt="829+ Contributions" />
  &nbsp;
  <img src="https://img.shields.io/badge/Repositories-17-a78bfa?style=flat-square&labelColor=0f172a&logo=git&logoColor=f8fafc" alt="17 Repositories" />
  &nbsp;
  <img src="https://img.shields.io/badge/Streak-Active_2026-39d353?style=flat-square&labelColor=0f172a&logo=statuspage&logoColor=f8fafc" alt="Active 2026 Streak" />
</p>

<div align="center">
<table>
  <tr>
    <td align="center" valign="middle" width="50%">
      <a href="https://github.com/HP-69">
        <img src="https://streak-stats.demolab.com?user=HP-69&hide_border=false&background=070a14&border=1e293b&stroke=1e293b&ring=39d353&fire=39d353&currStreakNum=f8fafc&sideNums=f8fafc&currStreakLabel=39d353&sideLabels=38bdf8&dates=94a3b8&border_radius=12" alt="HP-69 GitHub Streak Stats" width="100%" />
      </a>
    </td>
    <td align="center" valign="middle" width="50%">
      <a href="https://github.com/HP-69">
        <img src="https://github-readme-stats.vercel.app/api?username=HP-69&show_icons=true&include_all_commits=true&hide_border=false&bg_color=070a14&border_color=1e293b&border_radius=12&title_color=38bdf8&icon_color=a78bfa&text_color=e2e8f0" alt="HP-69 GitHub Stats" width="100%" />
      </a>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="middle">
      <a href="https://github.com/HP-69">
        <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=HP-69&layout=compact&hide_border=false&bg_color=070a14&border_color=1e293b&border_radius=12&title_color=a78bfa&text_color=e2e8f0" alt="HP-69 Top Languages" width="58%" />
      </a>
    </td>
  </tr>
</table>
</div>

<br />

<!-- SECTION 05: COMPETITIVE PROGRAMMING -->
<a id="competitive-programming"></a>
<p align="center">
  <img src="assets/header-05-cp.svg" alt="05 Competitive Programming" width="100%" />
</p>

<p align="center">
  <a href="https://codeforces.com/profile/Megatronus69">
    <img src="assets/section-cp.svg" alt="Codeforces @Megatronus69" width="100%" />
  </a>
</p>
