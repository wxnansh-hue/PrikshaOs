# PrikshaOs
PrikshaOS — A 100% offline, bilingual (Hindi + English) study &amp; exam companion for Board (BSEB/CBSE) and NEET students. Built with single-file HTML/CSS/JS featuring Notes, PDF Vault, Auto Mock Tests, CBT Mode, Digital OMR, Flashcards &amp; Pomodoro Focus.


# PrikshaOS — Offline Study & Exam Companion

**PrikshaOS** is a lightweight, 100% offline, distraction-free study and exam preparation platform built for Board (Class 10th/12th BSEB, CBSE, State Boards) and competitive exam (NEET) students.

Designed as a zero-dependency single-file web app, it runs smoothly in any modern browser and can be easily packaged into an offline Android APK.

---

## Key Features

### Custom First-Launch Setup
- Clean-slate onboarding with no forced pre-loaded syllabus.
- Students configure their own Exam/Board name, target date, daily focus goal, preferred medium, and subjects (with an optional sample starter pack).

### Study Workspace
- **4-Stage Chapter Tracking:** Track Lecture, Notes, Practice, and Revision rounds (`R0–R3`) for every chapter.
- **Notes & Formula Sheets:** Built-in quick symbol bar (`H₂O`, `mc²`, `→`, `Δ`, `±`, `√`, `π`, `θ`, `ω`, `τ`).
- **Offline File Vault:** Save chapter PDFs and diagram images locally using IndexedDB.
- **Subjective & MCQ Bank:** Manage Short (2M), Long (5M) Q&A, and bilingual MCQs with diagram photo attachments.
- **Bulk Question Import:** Import JSON or CSV question banks with Auto-Sort or Chapter-Specific targeting.

### Tests Arena
- **Auto Mock Test & Separate Tracker:** Build Subject-Wise (with chapter checkboxes) or Complete Syllabus mock tests and track scores/accuracy in a dedicated **Mock Test Results Tracker**.
- **CBT Exam Mode:** Supports **BSEB (+1 / 0)** and **NEET (+4 / −1)** marking schemes, live countdown timer, question palette, mark-for-review, auto-save resume, and printable result reports.
- **Digital OMR Sheet:** Practice bubble filling (10–180 questions) with a built-in timer and instant answer-key grading.
- **Quick Practice:** Instant answer verification, bilingual explanations, and automatic mistake logging.
- **Fixed Options Rule:** Questions shuffle automatically while options (`A / B / C / D`) always stay fixed.

### Smart Revision Tools
- **Active-Recall Flashcards:** Flip/swipe cards with `{{cloze}}` fill-in-the-blank recall and spaced repetition scheduling.
- **Mistake Book:** Wrong answers save automatically with reason tags (*Silly Mistake*, *Formula Gap*, *Concept Gap*, *Time Pressure*).
- **Bookmark Notebooks:** Save tricky questions into custom notebooks and quiz them anytime.

### Focus & Consistency
- **Pomodoro & Stopwatch:** 25m, 50m, Custom timer, and Stopwatch modes linked to subjects and chapters.
- **Analytics:** Today / Weekly subject-wise study breakdown and a **10-Week Consistency Heatmap**.

### Themes, Bilingual Support & Privacy
- **Mediums:** Switch seamlessly between **English**, **हिन्दी (Hindi)**, or **Both**.
- **4 Eye-Care Themes:** Warm Golden Paper (default), Royal Black & Gold, Quantum Blue, and Pure OLED Black, plus adjustable text size (`90%–120%`).
- **100% Offline & Private:** Zero login, zero tracking, and one-tap JSON backup/restore.

---

## Tech Stack
- **Frontend:** Single-file HTML5, CSS3, Vanilla JavaScript (Zero frameworks, zero build steps)
- **Storage:** `localStorage` for app state & progress, `IndexedDB` for offline PDF/image vault

---

## Getting Started

### Run Locally
1. Download or clone the repository.
2. Keep `index.html` (or `prikshaos.html`) and local asset files in the same folder.
3. Open `index.html` in any modern mobile or desktop browser.

### Build as Offline Android APK
1. Place `index.html` and required image assets inside a single project folder.
2. Load that folder as the **Project Folder** source in any HTML-to-APK / WebView wrapper.
3. Build and install — all features work completely offline.

---

## License
Distributed for educational and personal student use.
