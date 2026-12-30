# Mooketsi Vincent Magwaza

### Full-stack engineer building useful products and the systems that keep them running

I turn early ideas into working software: the interface, API, data model,
authentication, documentation, deployment path, and operational tooling. I care
about products that solve real problems, especially where local knowledge or
everyday workflows have not yet been made easy to use.

Based in **Gaborone, Botswana**. Open to backend, full-stack, and platform-focused
opportunities.

[Portfolio](https://mooketsimagwaza.github.io/portfolio/) ·
[CV (PDF)](https://mooketsimagwaza.github.io/portfolio/Mooketsi-Magwaza-CV.pdf) ·
[Email me](mailto:mooketsimagwazajr@gmail.com) ·
[View my repositories](https://github.com/MooketsiMagwaza?tab=repositories)

---

## Technical toolkit

| Area | Tools |
| --- | --- |
| **Languages** | TypeScript, JavaScript, Rust, Python, SQL, Go, Java, Kotlin |
| **Frontend** | React, Next.js, Vite, responsive UI, accessibility, IndexedDB |
| **Backend** | Axum, FastAPI, REST APIs, authentication, background jobs |
| **Data** | PostgreSQL, PostGIS, Redis, SQLAlchemy, sqlx, Alembic |
| **DevOps & observability** | Docker, nginx, GitHub Actions, OpenTelemetry, Prometheus, Grafana, Tempo |
| **Native & geospatial** | Android, Jetpack Compose, Tauri 2, Windows APIs, WebView2, MapLibre, PMTiles |

## What I build

- **Product systems** — web and mobile experiences designed around a real user
  journey, not a collection of disconnected screens.
- **Backend and data platforms** — domain-focused APIs, spatial data, queues,
  caching, authentication, and databases with explicit ownership.
- **Production foundations** — observability, rate limits, security boundaries,
  recovery documentation, and deployment workflows that make a system operable.

## Selected work

### [Tagwise — a shared register for an organisation's assets and stock](https://github.com/MooketsiMagwaza/tagwise)

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-home.webp" alt="The Tagwise home screen: items needing attention, recent activity, a stock-take in progress, and stock by site" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-register.webp" alt="The Tagwise register: a table of assets with saved views, filters, and status" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-phone-home.webp" alt="Tagwise home screen in an iPhone frame" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-phone-register.webp" alt="Tagwise asset register in an iPhone frame" width="100%"></td>
  </tr>
</table>

Tagwise started when my sister needed a practical way to track pharmacy expiry dates,
batches and bulk stock without paying for a desktop point-of-sale subscription plus
separate extensions. It keeps the familiar Excel-like table and import/export workflow,
then adds expiry alerts, QR and barcode scanning, printable labels, stock history,
multi-person stock-takes, roles and site maps. It runs in the browser rather than requiring
a dedicated desktop client. The long-term goal is an open-source alternative, but the
public repository is still all rights reserved until a licence is selected. The
organisation shown in the product is a fictional sample.

- **A flat Apple-style interface.** System-like surfaces, grouped lists, hairline borders,
  one accent, and no decorative gradients keep the data-dense workspace calm on desktop
  and phone.
- **The register.** Saved views, filters and sorting, asset and stock pages with check-out,
  issue and receive, comments, history, and roles; edits made from an out-of-date copy open
  a conflict dialog instead of overwriting.
- **Scan and label.** Camera scanning with a manual-entry fallback, and printable QR label
  sheets.
- **Import and export.** An Excel and CSV import wizard that matches columns, checks every
  row, handles duplicates, and writes a problem report.
- **Expiry and batch control.** Stock lines store batch and expiry dates; the register
  highlights near-expiry and expired dates, the dashboard calls out expiring batches, and
  a saved view isolates stock approaching expiry.
- **Stock-takes** several people can run at once, and a map of sites.
- **Five Rust services.** Identity, register, notifications, media, and ops, each with its
  own database and migrations, behind an nginx gateway. The register service's database
  tests (concurrent issues never take stock below zero, retries are idempotent, workspaces
  are isolated) run in CI on PostgreSQL, and a smoke test signs in by one-time code and
  checks that another account is refused. The app runs on a sample workspace in the browser
  and does not call the services yet.

| Layer | What it uses |
| --- | --- |
| Front end | React 18, TypeScript, Vite, MapLibre, ZXing, SheetJS |
| Services | Rust, Axum, tower; identity, register, notifications, media, ops |
| Gateway and runtime | nginx, Docker Compose |
| Data | PostgreSQL (a database per service), Redis |
| Observability | OpenTelemetry, Prometheus, Grafana, Tempo; a request ID in every log line |
| Docs | Fumadocs, with an OpenAPI reference generated from the services |
| Delivery | GitHub Actions (lint, type-check, tests, build, compose validation, database tests), Dependabot |

### [Tandem — a Linux laptop and an Android phone over Tailscale](https://github.com/MooketsiMagwaza/tandem)

<table>
  <tr>
    <td width="63%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-home.png" alt="Tandem on Linux showing system readings and coding sessions" width="100%"></td>
    <td rowspan="2" width="37%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/phone-agents.png" alt="Claude Code and Codex sessions on Android" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-phone.png" alt="Paired phone controls on the Linux desktop" width="100%"></td>
  </tr>
</table>

I built Tandem so I could step away from my laptop while Claude Code or Codex was running.
When Claude asks to run a command, I can read it on my phone, approve it with a fingerprint
or screen lock, or deny it. If I need a closer look, I can reopen the same terminal session.

- **On Android**, follow coding sessions, dictate a reply and check the transcript before sending it.
- **On Linux**, answer calls and reply to notifications from the paired phone.
- **Between devices**, send a checklist or transfer a file. If the connection drops during an upload, the phone resumes from the last byte the laptop confirmed.

| Component | Built with |
| --- | --- |
| Linux service | Rust, Axum, Tokio, D-Bus, tmux |
| Desktop window | Tauri 2, JavaScript, HTML, CSS |
| Android app | Kotlin, Jetpack Compose, OkHttp |
| Connection | Tailscale, WebSockets, HTTP |

[Build and pair the apps](https://github.com/MooketsiMagwaza/tandem#install)

### [Tingdong 听懂 — a Chinese course, with live captions for real videos](https://github.com/MooketsiMagwaza/tingdong)

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-course.webp" alt="Three phones with the course: a plan for the day, a new character with its parts and a memory hook, and a right answer in a quiz" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-cover.webp" alt="Tingdong on a phone: a floating box with Chinese, pinyin and English over a painted video of a noodle stall, next to a woman with earphones and a phone" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-word.webp" alt="The floating box up close, with a word tapped and its meaning below" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-culture.webp" alt="Six paintings from the course: a Peking opera face, a lion dance, tea, hotpot, Spring Festival and a train through a building in Chongqing" width="100%"></td>
  </tr>
</table>

I am teaching myself Chinese. A course gets me the words, but the Chinese I want to
understand is spoken fast, in short videos, by people who are not thinking of learners.
Tingdong is for both: a course through HSK 1 and 2, and captions that show the same words
when real people say them. The name means to understand what you hear. It is in development,
and the pictures show a made-up learner and made-up lines.

[Open the course in your browser](https://mooketsimagwaza.github.io/tingdong/course/) ·
[Website and guides](https://mooketsimagwaza.github.io/tingdong/)

- **A course to finish by yourself.** 491 words, all 371 characters with their strokes and
  a memory hook, tone training, stories, speaking drills and practice exams.
- **Quizzes that follow what you know.** The app keeps a chance of recall for every word,
  picks each question from it, and brings back what you got wrong.
- **Captions over any app that shares its sound.** Chinese appears while it is spoken,
  then its pinyin and English. Tap a word for its meaning, from a dictionary of 110,000.
- **The two feed each other.** Save a word from a video and it comes back as a flashcard,
  with the line it was heard in. Words the course teaches stand out in the captions.
- **More than words.** Paintings of food, festivals and places, each with its word and a story.
- **On the phone.** Speech recognition, the dictionary and translation run on the device.
  There is no server.
- **Still an alpha.** The Android app holds both halves and has run on an Android 16
  emulator. A real phone comes next.

| Layer | What it uses |
| --- | --- |
| Course | React 19, TypeScript, Vite, FSRS spaced repetition, works offline |
| Captions | Kotlin, Jetpack Compose, a foreground service with MediaProjection |
| On the device | sherpa-onnx speech recognition, ML Kit translation, CC-CEDICT |
| Delivery | GitHub Actions (unit and browser tests, drawn screens, lint, release build, website) |

### [Daymark — a visual calendar, pages and a canvas for small teams](https://github.com/MooketsiMagwaza/daymark)

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-cover.webp" alt="Daymark's Today screen: projects as a tree on the left, and the week in coloured cards beside it" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-week.webp" alt="A calendar week with a different card for each kind of work" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-projects.webp" alt="Three project cards, each with its own colour and object" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-canvas.webp" alt="A canvas with a web page, a phone screen, sticky notes and live tasks" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-people.webp" alt="Four people with what each is doing and the hours planned" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-light.webp" alt="The Today screen in light mode" width="100%"></td>
  </tr>
</table>

Planning a project usually means a calendar in one app, notes in another and drawings in a
third. I built Daymark to keep them together: a sticky note on the canvas can become a task,
the task can be dragged onto a day, and a page can show it live. It is in development, and
the pictures show sample data.

- **Made to be recognised.** A call shows its people, a design shows its picture, and every
  project keeps one colour and one object on every screen.
- **One build, three ways to run it.** A browser demo, a team server with accounts, roles and
  live updates, and a desktop app that saves its data as ordinary files.
- **A locked design system.** Every screen uses the same tokens and components, and a script
  rejects values from outside them.
- **Tested as it is used.** Browser tests drive the built site, and one suite puts two people
  on the same server. The [development log](https://github.com/MooketsiMagwaza/daymark/blob/main/DEVLOG.md)
  records the reason for each decision.

| Layer | What it uses |
| --- | --- |
| Interface | Astro, JavaScript, CSS, no UI framework |
| Team server | Node.js, SQLite, server-sent events |
| Desktop | Tauri 2, Rust |
| Delivery | Docker Compose, GitHub Actions |

## Let's talk

I am interested in teams that care about product thinking, dependable backend
systems, and engineers who can work across boundaries. I am especially happy to
walk through the decisions, trade-offs, and unfinished edges in any project
above.

**[mooketsimagwazajr@gmail.com](mailto:mooketsimagwazajr@gmail.com)**
