<div align="center">

# 🇬🇧 British English Vault

**An all-in-one Progressive Web App (PWA) for mastering authentic British English — combining a personal vocabulary vault, structured 17-pillar curriculum, interactive writing & speaking labs, 34 mini-games, irregular verbs reference, and Gemini AI tutoring.**

[![Live Demo — Vercel](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://british-english-vault.vercel.app)
[![GitHub Pages](https://img.shields.io/badge/Mirror-GitHub_Pages-181717?style=for-the-badge&logo=github&logoColor=white)](https://yairstein2002-afk.github.io/british-english-vault/)
[![Vite](https://img.shields.io/badge/Built_with-Vite_5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline_Ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](#-tech-stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-00247D?style=for-the-badge)](./LICENSE)

</div>

---

## ✨ Overview

**British English Vault** is a fast, zero-framework, offline-capable web application designed to help learners build genuine fluency in British English. Rather than scattering study tools across multiple apps, it brings vocabulary curation, structured grammar lessons, daily writing and speaking practice, gamified drills, spelling dictation, and AI-powered coaching into a single cohesive workspace.

The app works **100% locally out of the box** using browser storage (`localStorage` & `IndexedDB`) and supports **optional cloud synchronization** via **Supabase (PostgreSQL)** or **GitHub**, as well as optional **Google Gemini AI** integration for natural spoken phrasing, grammar audits, and translations.

---

## 🚀 Key Features

### 📚 Personal Vocabulary Vault (`Words`, `Slangs`, `Phrases`, `Idioms`)
- **Full CRUD Management:** Add, edit, favourite, search, and sort (`A–Z`, `Z–A`, newest, oldest) your personal British English entries with definitions and real-world example sentences.
- **Master Starter Vault:** Ships with 34 curated British vocabulary items (*Knackered, Gobsmacked, Chuffed, Bob's your uncle, Fancy a cuppa?*, etc.) and one-click restore.
- **Native UK Pronunciation (`en-GB`):** Built-in Web Speech API Text-to-Speech engine with selectable British voices and variable playback speeds (`1.0x`, `0.75x`, `0.5x`, `0.35x`).

### 🎓 17 Master Pillars Curriculum (`Learn & Practice`)
- **Complete Fluency Roadmap:** Covers **17 Master Topics** and **349 structured subtopics**, including *Grammar, Vocabulary, Pronunciation, Speaking, Listening, Reading, Writing, Phrasal Verbs, Idioms & Expressions, British English, American English, Advanced English, Spelling & Punctuation, Functional English, Common Mistakes, Thinking in English,* and *English Learning Techniques*.
- **Interactive Lesson Modals:** Each subtopic includes clear explanations, authentic British audio examples, and built-in comprehension quizzes.

### ⚡ Complete Irregular Verbs Reference (`V1 • V2 • V3`)
- **230 Irregular Verbs** organized into three categories: **188 Core Verbs**, **25 Compound Prefixes** (*un-, over-, under-, out-, mis-, re-, up-, with-*), and **17 Archaic & Rare** forms.
- **Clean Reference Layout:** Unified 3-column table (`Base Form V1`, `Past Simple V2`, `Past Participle V3`) engineered for zero horizontal scrolling on both desktop and mobile.
- **Instant Filtering:** Real-time search across V1, V2, V3, base roots, and notes, paired with category tabs and A–Z letter pills.

### ✍️ Daily Practice — Writing Lab
- **8 Interactive Writing Modes:** *Sentence Builder, Daily Journal, Story Challenge, Fix My Writing, Real-Life Writing, Word to Writing, Expand the Sentence,* and *Paragraph Master*.
- **Deep Grammar & Spelling Audit:** Detailed *"Why this is an error"* explanations, Before & After comparison cards with native British reference answers, step-by-step hints, personal error-trend tracking, and a date/mode-filterable writing portfolio.

### 🎙️ Daily Writing & Audio Lab
- **Free Journaling & Voice Recording:** Write daily entries or record yourself speaking directly via your microphone.
- **Speech Recognition & Playback:** Real-time Web Speech transcription, local HTML5 audio playback persisted in **IndexedDB**, speaking pace (WPM) analysis, and pronunciation feedback.

### 🎮 Gamification & 34 Interactive Mini-Games
- **Progression System:** Earn **XP**, climb CEFR-inspired levels (starting from *A1 Novice Learner*), collect **Vault Coins**, maintain daily streaks, and tackle rotating **Daily Challenges**.
- **34 Searchable Mini-Games:** Categorized across **Vocabulary**, **Grammar**, **Audio & Speech**, **Reading & Logic**, and **Trivia & Quizzes** (20 interactive rounds per game).

### 🎧 Standard Quiz & Sunday Weekly Dictation
- **Multiple-Choice Vocabulary Quiz:** Practice specific categories or mixed sets with audio playback, instant feedback, and circular score visualizations.
- **Sunday Weekly Dictation Routine:** Dedicated 10-word British English spelling challenge with UK audio playback, **3 attempts (hearts)** per word, post-word review, and weekly Sunday streak tracking.

### 🤖 Gemini AI Study Assistant
- **6 Specialized Language Modes:**
  1. **English Spoken** — Convert stiff textbook English into natural everyday speech.
  2. **British Spoken** — Transform expressions into authentic British English & slang.
  3. **Explore Word** — Deep dive into nuances, usage contexts, and example sentences.
  4. **Check Grammar** — Structural and grammatical correction with clear explanations.
  5. **Ask AI Tutor** — Open-ended British English tutoring.
  6. **Translate (HE → EN)** — Translate Hebrew into natural British English.
- **Offline Fallbacks:** Includes built-in offline responses for common conversational expressions when no API key is configured.

### 🏆 Goals, Achievements & Analytics
- **Statistics Dashboard:** Tracks total entries, completed quizzes, average accuracy, category breakdowns, most mistaken items, and a 10-session performance history chart.
- **102 Built-in Milestones & Custom Goals:** Organized across **10 learning domains** (*Grammar, Speaking, Listening, Reading, Writing, Vocabulary, British English, Entertainment, Consistency, Special*) with unlockable trophies and custom goal creation/editing.

### ☁️ Offline-First PWA, Themes & Cloud Sync
- **Installable PWA:** Full `manifest.json` and Service Worker (`sw.js`) support with responsive desktop sidebar and mobile bottom navigation.
- **Light & Dark Mode:** Seamless theme switcher tailored for comfortable day and night study sessions.
- **Flexible Persistence:** Works locally with zero setup, or syncs across devices using **Supabase (PostgreSQL)** or a **GitHub Personal Access Token**, plus full **JSON Export / Import** backups.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Vanilla JavaScript (ES Modules), Semantic HTML5, Modern CSS3 (Custom Properties) |
| **Build & Bundling** | [Vite 5](https://vitejs.dev/) |
| **Audio & Speech** | Web Speech API (`SpeechSynthesis` `en-GB` + `SpeechRecognition`), MediaRecorder API |
| **Local Persistence** | `localStorage` + `IndexedDB` (audio recordings) |
| **Optional Cloud Sync** | [Supabase](https://supabase.com/) (PostgreSQL REST API) & GitHub Contents API |
| **Optional AI Engine** | [Google Gemini API](https://aistudio.google.com/) |
| **Icons & Typography** | Font Awesome 6, Google Fonts (*Outfit* & *Playfair Display*) |
| **PWA & Caching** | Web App Manifest + Custom Service Worker |
| **Deployment & CI** | Vercel (Production), GitHub Pages (Mirror), GitHub Actions (Supabase Keep-Alive) |

---

## 📁 Project Structure

```text
british-english-vault/
├── .github/
│   └── workflows/
│       └── keep-alive.yml        # Scheduled Supabase keep-alive ping (every 3 days)
├── data/
│   └── vault.json                # Master starter vocabulary dataset
├── public/
│   ├── data/vault.json           # Static asset mirror of starter dataset
│   ├── logo.jpg                  # App icon / PWA maskable icon
│   ├── manifest.json             # PWA manifest
│   └── sw.js                     # Service Worker for offline caching
├── src/
│   ├── main.js                   # App initialization, routing, vault CRUD & UI orchestration
│   ├── style.css                 # Full responsive design system (Light & Dark themes)
│   ├── curriculumData.js         # 17 Master Pillars & 349 subtopics dataset
│   ├── learn.js                  # Learn & Practice curriculum renderer & lesson modals
│   ├── learnData.js              # Detailed lesson notes & practice exercises
│   ├── irregularVerbsData.js     # 230 irregular verbs dataset (Core, Compound, Archaic)
│   ├── irregularVerbs.js         # Irregular Verbs table, search & filter engine
│   ├── dailyPractice.js          # Writing Lab (8 modes, grammar audit & portfolio)
│   ├── dailyWriting.js           # Daily Writing & Voice Recording Lab (IndexedDB)
│   ├── games.js                  # 34 mini-games engine, XP, levels, coins & streaks
│   ├── quiz.js                   # Standard quiz & Sunday Dictation logic
│   ├── ai.js                     # Gemini AI assistant service & offline fallbacks
│   ├── goals.js                  # 102 default goals, custom goals & achievements tracker
│   ├── stats.js                  # Performance metrics & accuracy analytics
│   ├── speech.js                 # British English (en-GB) Text-to-Speech controller
│   ├── supabase.js               # Supabase PostgreSQL REST sync service
│   ├── github.js                 # GitHub sync & local storage fallback service
│   └── shareUtils.js             # Clipboard copy & Web Share helpers
├── index.html                    # Single-page application shell
├── package.json                  # Project metadata & Vite scripts
├── vite.config.js                # Vite build configuration
└── LICENSE                       # MIT License
```

---

## 💻 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- `npm` (bundled with Node.js)

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/yairstein2002-afk/british-english-vault.git
cd british-english-vault

# 2. Install dependencies
npm install

# 3. Start the local Vite development server (opens at http://localhost:3000)
npm run dev
```

### Production Build & Preview

```bash
# Build optimised production bundle into dist/
npm run build

# Preview the production build locally
npm run preview
```

---

## ⚙️ Optional Integrations (Configured In-App)

All core features work immediately without external keys. To unlock AI features or cross-device cloud sync, open the **Settings** view inside the app:

1. **Google Gemini AI Assistant**
   - Generate a free API key from [Google AI Studio](https://aistudio.google.com/).
   - Paste it into **Settings → Gemini AI Configuration**. Keys are stored locally in your browser.

2. **Supabase Cloud Sync (PostgreSQL)**
   - Create a free project at [Supabase](https://supabase.com/).
   - Run the following SQL in the Supabase **SQL Editor** to create the `vault_items` table:
     ```sql
     create table if not exists public.vault_items (
       id text primary key,
       category text not null,
       term text not null,
       meaning text not null,
       example text,
       favorite boolean default false,
       "dateAdded" timestamptz default now(),
       "mistakeCount" integer default 0
     );
     ```
   - Copy your **Project URL** and **`anon` `public` API Key** from **Project Settings → API** and paste them into **Settings → Database Cloud Settings**.

3. **GitHub Sync**
   - Alternatively, paste a GitHub Personal Access Token (`ghp_...`) into **Settings → Database Cloud Settings** to sync directly with a GitHub repository.

---

## 🌐 Deployment

- **Primary Production (Vercel):** Automatically or manually deployed via `npx vercel --prod` → [british-english-vault.vercel.app](https://british-english-vault.vercel.app)
- **Mirror (GitHub Pages):** Published from the `dist/` build to the `gh-pages` branch → [yairstein2002-afk.github.io/british-english-vault](https://yairstein2002-afk.github.io/british-english-vault/)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">
  Built with care for British English learners everywhere 🇬🇧
</div>
