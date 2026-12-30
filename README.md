# Mooketsi Vincent Magwaza

**Full-stack engineer** based in Gaborone, Botswana.  
Open to backend, full-stack and platform roles.

[CV (PDF)](https://mooketsimagwaza.github.io/portfolio/Mooketsi-Magwaza-CV.pdf) ·
[Portfolio](https://mooketsimagwaza.github.io/portfolio/) ·
[Email](mailto:mooketsimagwazajr@gmail.com) ·
[Repositories](https://github.com/MooketsiMagwaza?tab=repositories)

**Languages:** TypeScript, JavaScript, Rust, Python, SQL, Go, Java, Kotlin  
**Core tools:** React, Next.js, Axum, FastAPI, PostgreSQL, PostGIS, Redis, Docker, GitHub Actions

## Highlights

- Builds across web, Android, Linux desktop and backend services.
- Designed five Rust services, each with its own PostgreSQL database, with tracing and metrics.
- Runs speech recognition and translation on the phone itself, in Kotlin.
- Tests in GitHub Actions: unit, browser and database.

| Project | What it is | Status |
| --- | --- | --- |
| [Daymark](#daymark) | Calendar, pages and canvas for small teams | In development |
| [Tandem](#tandem) | Linux coding sessions and calls, from Android | Working, build from source |
| [Tingdong](#tingdong-听懂) | Chinese course with live video captions | Android alpha, course live in the browser |
| [Tagwise](#tagwise) | Shared register for assets and stock | Sample workspace |

## Projects

### [Daymark](https://github.com/MooketsiMagwaza/daymark)

Daymark combines a calendar, pages and a shared canvas for small teams.

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/daymark/daymark-cover.webp" alt="Today view with project tree and weekly cards" width="100%">

**In development.** Screenshots show sample data.

- Turn canvas notes into tasks and drag them onto the calendar.
- Show live tasks on pages.
- Manage accounts and roles on a team server with live updates.
- Save projects as local files in the desktop app.
- Browser tests include two users on the same server.

**Stack:** Astro, JavaScript, CSS, Node.js, SQLite, server-sent events, Tauri 2, Rust, Docker Compose, GitHub Actions

[Development log](https://github.com/MooketsiMagwaza/daymark/blob/main/DEVLOG.md)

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

### [Tandem](https://github.com/MooketsiMagwaza/tandem)

Tandem lets you manage Linux coding sessions from Android over Tailscale.

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-home.png" alt="Linux system readings and coding sessions" width="100%">

- Follow Claude Code and Codex sessions and reopen the same terminal.
- Approve Claude commands using a fingerprint or screen lock, or deny them.
- Dictate replies and review transcripts before sending.
- Answer phone calls and reply to notifications from Linux.
- Share checklists and resume interrupted file uploads from the last confirmed byte.

**Stack:** Rust, Axum, Tokio, D-Bus, tmux, Tauri 2, JavaScript, HTML, CSS, Kotlin, Jetpack Compose, OkHttp, Tailscale, WebSockets, HTTP

[Build and pair the apps](https://github.com/MooketsiMagwaza/tandem#install)

<details>
<summary>More of Tandem</summary>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/phone-agents.png" alt="Claude Code and Codex on Android" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/tandem/main/docs/images/desktop-phone.png" alt="Phone controls on Linux" width="100%"></td>
  </tr>
</table>

</details>

### [Tingdong 听懂](https://github.com/MooketsiMagwaza/tingdong)

Tingdong combines an HSK 1 and 2 Chinese course with live video captions.

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tingdong/tingdong-course.webp" alt="Three phones showing a daily plan, a character with its parts, and a quiz" width="100%">

**In development.** The Android alpha has run only on an Android 16 emulator.
Screenshots use a fictional learner and sample dialogue.

- Study 491 words and 371 characters with stroke guides and memory aids.
- Practise tones and speaking, take mock exams and review missed words offline.
- See Chinese, pinyin and English captions over apps that share audio.
- Tap words for definitions from a 110,000-entry dictionary, and save caption lines as flashcards.
- Speech recognition, translation and dictionary lookup run on the device.

**Stack:** React 19, TypeScript, Vite, FSRS, Kotlin, Jetpack Compose, MediaProjection, sherpa-onnx, ML Kit, CC-CEDICT, GitHub Actions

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
  </tr>
</table>

</details>

### [Tagwise](https://github.com/MooketsiMagwaza/tagwise)

Tagwise tracks an organisation’s assets and stock across sites in a browser.

<img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-home.webp" alt="Stock alerts, activity and stock by site" width="100%">

**Sample workspace.** The organisation is fictional. The browser app does not yet call the five Rust services.
The public repository remains **all rights reserved** pending licence selection.

- Filter the register, save views and review conflicting edits before overwriting data.
- Track batches and flag expired or expiring stock.
- Scan QR codes and barcodes, enter codes manually and print QR labels.
- Import Excel and CSV files with duplicate checks and error reports.
- Run stock-takes with multiple people and view sites on a map.

**Stack:** React 18, TypeScript, Vite, MapLibre, ZXing, SheetJS, Rust, Axum, tower, PostgreSQL per service, Redis, nginx, Docker Compose, OpenTelemetry, Prometheus, Grafana, Tempo, Fumadocs, OpenAPI, GitHub Actions, Dependabot

<details>
<summary>More of Tagwise</summary>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-register.webp" alt="Asset register with filters and saved views" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-phone-home.webp" alt="Dashboard in an iPhone frame" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/MooketsiMagwaza/MooketsiMagwaza/main/assets/tagwise/tagwise-phone-register.webp" alt="Register in an iPhone frame" width="100%"></td>
  </tr>
</table>

</details>

## Contact

[mooketsimagwazajr@gmail.com](mailto:mooketsimagwazajr@gmail.com)
