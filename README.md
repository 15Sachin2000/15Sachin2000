<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Sachin Kanyal - SDE II, Frontend Platform, React Native and Full-Stack Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>

  <br /><br />

  <a href="https://sachin-kanyal-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-sachin--kanyal.vercel.app-244be0?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sachin-kanyal-15b636218/"><img src="https://img.shields.io/badge/LinkedIn-Sachin_Kanyal-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/15Sachin2000"><img src="https://img.shields.io/badge/LeetCode-Knight_(1923)-FFA116?style=flat-square&logo=leetcode&logoColor=111827" alt="LeetCode Knight 1923" /></a>
  <a href="mailto:2000sachinkanyal@gmail.com"><img src="https://img.shields.io/badge/Email-2000sachinkanyal%40gmail.com-111c34?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</div>

<br />

Software Development Engineer II with **~4 years of experience** (3+ years full-time + internship) building institutional web platforms, React Native apps (iOS & Android), shared design systems, and Python/FastAPI backend services at **[Synaptic](https://synaptic.com)** and **[Canonical](https://trycanonical.ai)**.

Currently open to **SDE II / Senior Frontend, React Native, or Full-Stack** roles (immediate joiner; Delhi NCR, Hyderabad, Bengaluru, or remote).

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/impact-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/impact-light.svg" />
  <img alt="Key Production Impact Metrics" src="./assets/impact-dark.svg" width="100%" />
</picture>

<br />

### Selected Production Work at Synaptic (vy-labs)

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>Web Platform &amp; Build Systems</strong><br /><br />
      Led 14-route Information Architecture redesign (native browser tabs), retiring <strong>283 legacy files / 18,041 lines</strong>.<br /><br />
      Built a JSON schema-driven <strong>AG-Grid Screener</strong> so product teams launch People &amp; Company filters without frontend releases.<br /><br />
      Created the <strong>Canonical Design System</strong> (CSS tokens, Tailwind, Jinja2) across 41 URLs &amp; 8 Postmark emails, and co-developed <code>attention-ui</code> / <code>tuxedo-v2</code>.<br /><br />
      Led <strong>Vite 8 (Rolldown)</strong> upgrade (~20s builds, 10k+ modules) and supported TypeScript Composite Mode &amp; CI consolidation (39 → 3 jobs, ~93% compute cut).
    </td>
    <td width="33%" valign="top">
      <strong>Mobile (React Native) &amp; AppSec</strong><br /><br />
      Co-built the iOS &amp; Android app from scratch (3-dev team) and later owned its end-to-end release lifecycle (App Store &amp; Play Store, API 36).<br /><br />
      Implemented <strong>Render Locks</strong> (Zustand transient subscriptions, <code>startTransition</code>, <code>FlatList</code> windowing) cutting high-CPU spikes <strong>&gt;90%</strong> for 60 FPS scrolling.<br /><br />
      Led <strong>RN 0.77.3 + Android 16KB page-size</strong> upgrade (AGP 8.5, NDK 27, MMKV patch), lifting filter responsiveness from <strong>26.7 to 56 FPS</strong>.<br /><br />
      Resolved mobile VAPT findings for <strong>SOC 2</strong> (AES-GCM MMKV, PKCE, App Links, ATS, snapshot privacy), Google/Microsoft SSO &amp; an iOS Search Widget.
    </td>
    <td width="33%" valign="top">
      <strong>Backend, Data &amp; AI Workflows</strong><br /><br />
      Built the standalone <strong>trycanonical Admin</strong> portal (FastAPI, SQLAdmin, SQLAlchemy, Alembic, Google OAuth, Gemini API) with weekly Celery publishing (30 companies/week).<br /><br />
      Owned billing downgrade &amp; seat-limit enforcement (webhooks, per-org PostgreSQL locks, API key suspension, daily Celery checks).<br /><br />
      Eliminated 4M-row search-exclusion timeouts via functional indexing &amp; batching; contributed to <strong>LangGraph + Gemini</strong> search workflows.<br /><br />
      Built per-org <strong>Redis rate limiting</strong> (fail-open quotas across web, API keys &amp; MCP) and a <strong>CrUX sourcing pipeline</strong> (~29% pass rate, 150K entities/mo).
    </td>
  </tr>
</table>

<sub>Mentored 2 frontend interns through onboarding and daily code reviews to full-time conversion.</sub>

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/15Sachin2000/AstroCall">AstroCall</a> · <code>v1.0.8</code></h4>
      <a href="https://15sachin2000.github.io/AstroCall/join/">Invite Page</a> ·
      <a href="https://github.com/15Sachin2000/AstroCall/releases/download/v1.0.8/AstroCall-release.apk">Android APK</a> ·
      <a href="https://github.com/15Sachin2000/AstroCall/releases/download/v1.0.8/AstroCall-two-device-demo.mp4">Demo Video</a>
      <p>Local peer-to-peer Android video calling over Wi-Fi/Hotspot with <strong>zero cloud backend, STUN, or TURN</strong>. Built with React Native New Architecture (Fabric &amp; TurboModules) and native Kotlin (WebRTC, Android NSD, embedded WebSocket), hardware AEC/NS, draggable PiP swap, foreground ringing, and 25s ICE-restart recovery.</p>
      <p><code>React Native 0.89</code> <code>TypeScript</code> <code>Kotlin</code> <code>WebRTC</code> <code>Android NSD</code></p>
      <div align="center"><img src="https://raw.githubusercontent.com/15Sachin2000/AstroCall/main/docs/screenshots/03-live-two-way-call.jpg" alt="AstroCall live two-way WebRTC video call" height="220" /></div>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/15Sachin2000/ssb-command-prep">SSB Command Prep</a> · Live on Vercel</h4>
      <a href="https://ssb-command-prep.vercel.app">Live App</a> ·
      <a href="https://github.com/15Sachin2000/ssb-command-prep">Source Code</a>
      <p>100% static, privacy-isolated 5-day SSB exam simulator &amp; AI evaluator covering <strong>1,400+ timed tasks</strong> (OIR, PPDT, TAT, WAT, SRT, SDT, GPE, Lecturette, GD, PI). Pairs browser-direct <strong>Gemini Multimodal</strong> grading (mutex locks, adaptive timeouts, failover) with a 100% offline <strong>Tesseract.js OCR</strong> + DIPR 15-OLQ rubric fallback and IndexedDB v2 draft recovery.</p>
      <p><code>JavaScript</code> <code>Gemini API</code> <code>Tesseract.js</code> <code>IndexedDB</code> <code>Web Audio</code></p>
      <div align="center"><img src="https://raw.githubusercontent.com/15Sachin2000/ssb-command-prep/main/docs/screenshots/dashboard.png" alt="SSB Command Prep dashboard with 15-OLQ radar" height="220" /></div>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/15Sachin2000/computer-remote">Computer Remote</a> · Cross-Device</h4>
      <a href="https://computer-remote.vercel.app/">Website</a> ·
      <a href="https://github.com/15Sachin2000/computer-remote-downloads/releases">Preview Installers</a>
      <p>Local Wi-Fi trackpad, live keyboard, clipboard sync, media &amp; app-launcher remote for Mac (Apple Silicon &amp; Intel) and Windows x64. Uses a native Kotlin Android client + Python host companion paired via 6-digit QR over local HTTPS, ordered <code>wss://</code> input queue (64 in-flight ACK window), and self-paced screen previews scaling <strong>26 → 56 req/s</strong>.</p>
      <p><code>Python</code> <code>Kotlin</code> <code>Android</code> <code>WebSockets</code> <code>Local HTTPS</code></p>
      <div align="center">
        <img src="https://raw.githubusercontent.com/15Sachin2000/computer-remote/main/docs/screenshots/media.png" alt="Computer Remote mobile media controls" height="250" />
        &nbsp;&nbsp;
        <img src="https://raw.githubusercontent.com/15Sachin2000/computer-remote/main/docs/screenshots/tools.png" alt="Computer Remote tools and sensitivity controls" height="250" />
      </div>
    </td>
    <td width="50%" valign="top">
      <h4>More Builds &amp; Archives</h4>
      <ul>
        <li><strong><a href="https://github.com/15Sachin2000/portfolio">portfolio</a></strong> (<a href="https://sachin-kanyal-portfolio.vercel.app/">live</a>): Personal engineering portfolio, interactive web CV, and production case studies.</li>
        <li><strong><a href="https://github.com/15Sachin2000/code-200">code-200</a></strong>: Real-time collaborative code editor with CodeMirror, Socket.IO room sync, and PeerJS/WebRTC video calling (Node.js, Express, EJS).</li>
        <li><strong><a href="https://github.com/15Sachin2000/neetcode-submissions">neetcode-submissions</a></strong>: Automated archive of 350+ accepted C++ Data Structures &amp; Algorithms solutions synced from NeetCode.io.</li>
      </ul>
      <br />
      <h4>AI-Assisted Engineering Workflow</h4>
      <p>Daily development with <strong>Claude Code</strong> (custom Skills &amp; Rules), <strong>Cursor</strong>, and <strong>Claude Opus</strong>, plus a cloud workflow that watches GitHub issues, applies/validates fixes, and opens PRs for human review.</p>
    </td>
  </tr>
</table>

---

### Technical Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript (ES6+), Python, SQL, Kotlin, HTML5, CSS3/SCSS, C++ |
| **Frontend & Design Systems** | React, React Router, Zustand, Redux, React Query, Tailwind CSS, AG-Grid, ECharts, Ant Design, styled-components, Storybook, CSS Tokens, Nonce CSP |
| **Mobile & Native Layers** | React Native (0.89 New Arch / 0.77.3 Hermes), Fabric & TurboModules, Android (Kotlin, Gradle, AGP 8.5, NDK 27), iOS (Xcode, CocoaPods, Widgets), WebRTC, Android NSD, MMKV, Keychain/Keystore, App Links, PKCE, OkHttp |
| **Backend, Data & AI** | FastAPI, Node.js, PostgreSQL, Redis, MongoDB, SQLAlchemy, Alembic, Celery, Flower, REST & OpenAPI, Webhooks, Google OAuth, LangGraph, Gemini API, PostHog, Segment |
| **Build, CI/CD & Testing** | Vite 8 (Rolldown), Webpack, Yarn Workspaces, TS Project References, GitHub Actions, Docker, Vitest, Jest, React Testing Library, Pytest, Sentry, SOC 2 / VAPT AppSec |

---

### Credentials & Competitive Programming

- **Education:** B.Tech in Electronics & Communication Engineering, **IIIT Allahabad** (2019-2023), CGPA **8.49** · JEE Main 2019 **99.14 percentile**
- **Competitive Programming:** **[LeetCode Knight](https://leetcode.com/15Sachin2000)** (**1923** peak rating, **1,000+** problems solved) · Global Rank **484** (Biweekly 78) · Global Rank **648** (Weekly 297) · **GeeksForGeeks** IIITA Institute Rank **1**
- **Community & Leadership:** Mentored 2 interns at Synaptic to full-time conversion · Senior member at **PRAYAAS** (student-run nonprofit teaching kids) · Represented IIIT Allahabad at Inter-IIIT sports

---

<div align="center">
  <sub>Open to engineering roles, technical chats, and open-source collaboration · <a href="mailto:2000sachinkanyal@gmail.com">2000sachinkanyal@gmail.com</a> · <a href="https://sachin-kanyal-portfolio.vercel.app/">sachin-kanyal-portfolio.vercel.app</a></sub>
</div>
