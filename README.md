<div align="center">

<!-- OPEN AURORA HERO (NO CARD, NO MACOS CHROME) -->
<img src="assets/hero-banner.svg" alt="Hard Patel (@HP-69)" width="100%" />

<br />

<!-- SOCIAL BADGES WITH PROPER LOGOS (NO EMAIL) -->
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
    <a href="#stats-heatmap"><strong>Stats &amp; Heatmap Snake</strong></a>
    &nbsp;·&nbsp;
    <a href="#competitive-programming"><strong>Competitive Programming</strong></a>
  </sub>
</p>

</div>

<br />

<!-- SECTION 01: PROJECTS & ANIMATED WORKFLOWS -->
<a id="projects"></a>
<p align="center">
  <img src="assets/header-01-projects.svg" alt="01 Projects & Animated Workflows" width="100%" />
</p>

<!-- P1: STREAMLOG -->
<p align="center">
  <a href="https://github.com/HP-69/StreamLog">
    <img src="assets/projects/p1-header.svg" alt="StreamLog — Persistent Event Streaming Broker" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/C%2B%2B23-0f172a?style=flat-square&logo=cplusplus&logoColor=38bdf8" alt="C++23" />
  <img src="https://img.shields.io/badge/Boost.Asio-0f172a?style=flat-square&logo=boost&logoColor=fbbf24" alt="Boost.Asio" />
  <img src="https://img.shields.io/badge/Make-0f172a?style=flat-square&logo=gnu&logoColor=a78bfa" alt="Make" />
  <img src="https://img.shields.io/badge/Windows-0f172a?style=flat-square&logo=windows&logoColor=38bdf8" alt="Windows" />
</p>

<p align="center">
  <img src="assets/workflows/streamlog.svg" alt="StreamLog Animated Architecture Flow" width="100%" />
</p>

- Single-node persistent event streaming broker built from scratch in **C++23** with custom binary TCP framing.
- Uses **append-only segment files** paired with an in-memory offset index guarded by `std::shared_mutex` for safe concurrent reads and sequential writes.

<br />

<!-- P2: NANODB -->
<p align="center">
  <a href="https://github.com/HP-69/NanoDB">
    <img src="assets/projects/p2-header.svg" alt="NanoDB — Relational Database Engine in TypeScript" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=38bdf8" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js_22%2B-0f172a?style=flat-square&logo=nodedotjs&logoColor=34d399" alt="Node.js 22+" />
  <img src="https://img.shields.io/badge/SQL-0f172a?style=flat-square&logo=postgresql&logoColor=a78bfa" alt="SQL" />
  <img src="https://img.shields.io/badge/Zero_Deps-0f172a?style=flat-square&logo=npm&logoColor=fb7185" alt="Zero Dependencies" />
</p>

<p align="center">
  <img src="assets/workflows/nanodb.svg" alt="NanoDB Animated SQL Engine Flow" width="100%" />
</p>

- SQLite-style relational database written from scratch in **TypeScript** on the Node.js standard library with **zero external runtime dependencies**.
- Stores tables and secondary indexes in **B+ trees** on 4096-byte pages, with a cost-aware query planner (`EXPLAIN`), before-image rollbacks, and **CRC32-checksummed WAL** crash recovery.

<br />

<!-- P3: PING -->
<p align="center">
  <a href="https://github.com/HP-69/Ping">
    <img src="assets/projects/p3-header.svg" alt="Ping — Real-Time Messaging & Media Platform" width="100%" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React_19-0f172a?style=flat-square&logo=react&logoColor=38bdf8" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-0f172a?style=flat-square&logo=vite&logoColor=a78bfa" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0f172a?style=flat-square&logo=tailwindcss&logoColor=38bdf8" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Express_5-0f172a?style=flat-square&logo=express&logoColor=f8fafc" alt="Express 5" />
  <img src="https://img.shields.io/badge/Socket.IO-0f172a?style=flat-square&logo=socketdotio&logoColor=34d399" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/MongoDB-0f172a?style=flat-square&logo=mongodb&logoColor=34d399" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Docker-0f172a?style=flat-square&logo=docker&logoColor=38bdf8" alt="Docker" />
</p>

<p align="center">
  <img src="assets/workflows/ping.svg" alt="Ping Animated Real-Time Flow" width="100%" />
</p>

- Full-stack real-time messaging and media platform with instant presence sync, read receipts, JWT auth, and Radix UI components.
- Streams large media uploads through **MongoDB GridFS** while delivering low-latency events over **Socket.IO**.

<br />

<!-- SECTION 02: TECH STACK & CS FUNDAMENTALS -->
<a id="tech-stack"></a>
<p align="center">
  <img src="assets/header-02-stack.svg" alt="02 Tech Stack & CS Fundamentals" width="100%" />
</p>

<p align="center">
  <img src="assets/tech-stack.svg" alt="Tech Stack and CS Fundamentals" width="100%" />
</p>

<br />

<!-- SECTION 03: GITHUB STATS & CONTRIBUTION HEATMAP SNAKE -->
<a id="stats-heatmap"></a>
<p align="center">
  <img src="assets/header-03-stats.svg" alt="03 GitHub Stats & Heatmap Snake" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Contributions-829%2B-38bdf8?style=flat-square&labelColor=0f172a&logo=github&logoColor=f8fafc" alt="829+ Contributions" />
  &nbsp;
  <img src="https://img.shields.io/badge/Repositories-17-a78bfa?style=flat-square&labelColor=0f172a&logo=git&logoColor=f8fafc" alt="17 Repositories" />
  &nbsp;
  <img src="https://img.shields.io/badge/Streak-Active_2026-34d399?style=flat-square&labelColor=0f172a&logo=statuspage&logoColor=f8fafc" alt="Active 2026 Streak" />
</p>

<div align="center">
<table>
  <tr>
    <td align="center" valign="middle" width="50%">
      <a href="https://github.com/HP-69">
        <img src="https://streak-stats.demolab.com?user=HP-69&hide_border=false&background=070a14&border=1e293b&stroke=1e293b&ring=38bdf8&fire=fb7185&currStreakNum=f8fafc&sideNums=f8fafc&currStreakLabel=38bdf8&sideLabels=a78bfa&dates=94a3b8&border_radius=12" alt="HP-69 GitHub Streak Stats" width="100%" />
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

<!-- LIVE CONTRIBUTION HEATMAP SNAKE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/HP-69/HP-69/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Heatmap Snake" width="100%" />
</p>

<br />

<!-- SECTION 04: COMPETITIVE PROGRAMMING -->
<a id="competitive-programming"></a>
<p align="center">
  <img src="assets/header-04-cp.svg" alt="04 Competitive Programming" width="100%" />
</p>

<p align="center">
  <a href="https://codeforces.com/profile/Megatronus69">
    <img src="assets/section-cp.svg" alt="Codeforces @Megatronus69" width="100%" />
  </a>
</p>
