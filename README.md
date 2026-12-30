# Mooketsi Vincent Magwaza

**Full-stack and platform engineer** in Gaborone, Botswana.  
I build whole systems: the app, the services behind it, the data, the infrastructure and the observability.

Open to full-stack, backend, platform and DevOps roles.

[CV (PDF)](https://mooketsimagwaza.github.io/portfolio/Mooketsi-Magwaza-CV.pdf) ·
[Portfolio](https://mooketsimagwaza.github.io/portfolio/) ·
[Email](mailto:mooketsimagwazajr@gmail.com) ·
[Repositories](https://github.com/MooketsiMagwaza?tab=repositories)

## What I work with

| Area | Tools and techniques | Built in |
| --- | --- | --- |
| **Backend and APIs** | Rust, Axum, Tokio, Node.js, microservices, WebSockets, server-sent events, OpenAPI | [Tagwise](#tagwise), [Tandem](#tandem), [Daymark](#daymark) |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Tempo, cAdvisor, structured logs | [Tagwise](#tagwise) |
| **DevOps** | Docker Compose, nginx, Caddy, systemd, GitHub Actions, `.deb` and Arch packages | [Tagwise](#tagwise), [Daymark](#daymark), [Tandem](#tandem) |
| **Data engineering** | PostgreSQL, Redis, SQLite, Python pipelines, migrations, transactional outbox, import validation | [Tagwise](#tagwise), [Tingdong](#tingdong-听懂) |
| **On-device AI** | Streaming speech recognition, 8-bit ONNX models, machine translation, word segmentation | [Tingdong](#tingdong-听懂) |
| **Mobile and desktop** | Kotlin, Jetpack Compose, Tauri 2, D-Bus | [Tandem](#tandem), [Tingdong](#tingdong-听懂), [Daymark](#daymark) |
| **Web** | TypeScript, React, Astro, Vite, MapLibre | [Tagwise](#tagwise), [Tingdong](#tingdong-听懂), [Daymark](#daymark) |
| **Security** | JWT, Argon2id, role-based access, rate limiting, hardware-backed keys, signed challenges | [Tagwise](#tagwise), [Tandem](#tandem) |

## Projects

### [Tagwise](https://github.com/MooketsiMagwaza/tagwise)

**Asset and stock management on Rust microservices, with a full observability stack.**

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-cover.webp" alt="Tagwise on a laptop and a phone: what needs attention, and the list of assets" width="100%">

- **Five Rust services** for identity, register, notifications, media and operations, each with its own PostgreSQL database and migrations.
- **Full observability:** Prometheus metrics from every service, OpenTelemetry traces through a collector into Tempo, container metrics from cAdvisor, and a Grafana dashboard provisioned from code.
- **Safe under concurrency:** idempotent stock movements, version checks on edits, and stock that can't go below zero, all tested against PostgreSQL.
- **Reliable events:** a transactional outbox with leases and at-least-once delivery.
- **Production-style delivery:** an nginx gateway, a Docker Compose stack, and an API reference generated from 67 OpenAPI operations and checked in CI.
- **A complete web app:** QR and barcode scanning, Excel and CSV import with row-level validation, shared stock-takes and a live map of sites.

**Stack:** Rust, Axum, SQLx, PostgreSQL, Redis, nginx, Docker Compose, OpenTelemetry, Prometheus, Grafana, Tempo, cAdvisor, React, TypeScript, Vite, MapLibre, ZXing, OpenAPI, GitHub Actions

<details>
<summary>More of Tagwise</summary>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-register.webp" alt="Asset register with filters and saved views" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-phone-home.webp" alt="Dashboard in an iPhone frame" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-phone-register.webp" alt="Register in an iPhone frame" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-home.webp" alt="Stock alerts, activity and stock by site" width="100%"></td>
  </tr>
</table>

</details>

### [Tandem](https://github.com/MooketsiMagwaza/tandem)

**A native Android app and a Rust system service, connected in real time over a private network.**

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tandem/tandem-cover.webp" alt="Tandem in blue on a laptop and a phone: the battery of both, and an agent waiting for an answer" width="100%">

- **Native on both ends:** Kotlin and Jetpack Compose on Android; an async Rust service on Linux that reads `/proc` and `/sys` and speaks D-Bus.
- **Real-time WebSocket protocol** with bounded queues, so one slow device can't hold up the others.
- **AI agent control:** follow Claude Code and Codex sessions, and approve commands from the phone with a fingerprint.
- **Remote terminal** protected by keys in Android's secure keystore, signing a fresh challenge for every session.
- **Deep system integration:** calls, notifications, media controls, clipboard, voice dictation, home-screen widgets and resumable file transfer.
- **No cloud:** devices meet directly over an encrypted Tailscale network.

**Stack:** Rust, Tokio, Axum, WebSockets, D-Bus, tmux, systemd, Kotlin, Jetpack Compose, Android Keystore, OkHttp, Tauri 2, JavaScript, Tailscale, GitHub Actions

[Try it in the browser](https://mooketsimagwaza.github.io/tandem/) ·
[Architecture](https://github.com/MooketsiMagwaza/tandem/blob/main/docs/ARCHITECTURE.md)

<details>
<summary>More of Tandem</summary>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-phone.png" alt="Notifications, music and volume of the phone on Linux" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-day.png" alt="The phone's battery over 24 hours" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/phone-agents.png" alt="Claude Code and Codex on Android" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/phone-widgets.png" alt="Moving and resizing widgets on Android" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-home.png" alt="The laptop window: the phone's battery and readings first, the laptop's beside them" width="100%"></td>
  </tr>
</table>

</details>

### [Tingdong 听懂](https://github.com/MooketsiMagwaza/tingdong)

**Live speech recognition and translation running entirely on the phone, joined to a full Chinese course.**

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-tilt.webp" alt="The practice page on a tablet and a word on a phone" width="100%">

- **Streaming speech recognition:** a 170 MB transducer model, compressed to 8 bits, turns the sound of other apps into text while people are still talking.
- **A language pipeline on the device:** it cuts speech into sentences, splits Chinese into words by probability, looks them up in a 110,000-entry dictionary and translates them.
- **A model of the learner:** it estimates the chance you remember each of 491 words, picks questions at the right difficulty and schedules reviews with the FSRS algorithm.
- **Pitch analysis in the browser:** it follows the melody of your voice and shows which syllable had the wrong tone. The recording never leaves the device.
- **Python data pipelines** that join open dictionaries, subtitle word counts and volunteer sentences, and check every word before it ships.
- **Works offline** in the browser and on Android from the same course code.

**Stack:** Kotlin, Jetpack Compose, sherpa-onnx, ONNX, ML Kit, MediaProjection, React 19, TypeScript, Vite, FSRS, Python, GitHub Actions

[Open the course](https://mooketsimagwaza.github.io/tingdong/course/) ·
[Website and guides](https://mooketsimagwaza.github.io/tingdong/)

<details>
<summary>More of Tingdong</summary>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-cover.webp" alt="Chinese, pinyin and English captions over a noodle stall video" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-word.webp" alt="Selected caption word and definition" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-culture.webp" alt="Six course paintings of Chinese culture and places" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-course.webp" alt="Three phones showing a daily plan, a character with its parts, and a tone question" width="100%"></td>
  </tr>
</table>

</details>

### [Daymark](https://github.com/MooketsiMagwaza/daymark)

**A real-time team workspace: calendar, documents and a design canvas in one window.**

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-cover.webp" alt="Today view with project tree and weekly cards" width="100%">

- **Live collaboration:** changes merge field by field, so two people can edit the same task and neither loses work.
- **A server built from first principles:** accounts, roles, live updates and offline catch-up in Node.js and SQLite, with no packages.
- **A canvas engine written from scratch:** ink, snapping, connectors, and PNG, SVG and PDF export.
- **One codebase, three targets:** browser, self-hosted team server, and a desktop app that saves plain files.
- **Simple to run yourself:** one setup script, Docker Compose, automatic HTTPS through Caddy and daily backups.
- **Tested as it's used:** CI drives the built app in real browsers, with two people on one server.

**Stack:** JavaScript, Astro, Node.js, SQLite, server-sent events, Tauri 2, Rust, Docker Compose, Caddy, Playwright, GitHub Actions

[Architecture](https://github.com/MooketsiMagwaza/daymark/blob/main/docs/ARCHITECTURE.md)

<details>
<summary>More of Daymark</summary>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-week.webp" alt="Calendar cards by work type" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-projects.webp" alt="Three colour-coded project cards" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-canvas.webp" alt="Canvas with screens, notes and tasks" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-people.webp" alt="Four people’s tasks and planned hours" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-dark.webp" alt="Today in dark mode" width="100%"></td>
  </tr>
</table>

</details>

## Contact

[mooketsimagwazajr@gmail.com](mailto:mooketsimagwazajr@gmail.com)
