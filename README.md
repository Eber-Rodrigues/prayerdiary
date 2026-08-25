# Prayer Journal & Testimony Keeper (Diário de Oração)

A modern, cloud-synced spiritual journaling Progressive Web App (PWA) designed to help believers cultivate a consistent prayer life, organize intercessions, link scripture promises, and document God's answers as an enduring book of testimonies.

---

## 🌟 Overview & Purpose

In a fast-paced digital world, it is easy to forget prayer requests or lose sight of how God has answered prayers across months and years. **Prayer Journal** serves as an intimate digital altar and memorial — combining intentional habit tracking, rich text testimonies, scripture integration, and remembrance prompts to encourage faith and spiritual growth.

---

## ✨ Key Features

### 1. 📿 Active Prayer Requests & Intercession Tracking
- **Categorized Petitions**: Organize prayer points into custom life categories (Family, Health, Spiritual Growth, Finances, Missions, Work, Church).
- **Inline Category Creation**: Add new categories on-the-fly directly inside the prayer creation modal without losing input state.
- **Biblical Promise Linking**: Anchor prayers to specific biblical books, chapters, and verses (featuring the Almeida Revista e Atualizada - ARA canon).
- **"I Prayed" Counter (`Orei`)**: Track how many times each specific prayer has been lifted up, with timestamps for spiritual accountability.
- **Search & Multi-Filter**: Quickly filter active requests by category, search terms, or chronological sorting.

### 2. 📖 Book of Testimonies (*Livro de Testemunhos*)
- **Victory Log**: Mark active prayers as "Answered" and capture the narrative of how God moved.
- **Rich-Text TipTap Editor**: Format testimonies with bold, italic, bullet lists, blockquotes, and headings.
- **Chronological Faith Timeline**: Browse answers grouped by year with date stamps, linked biblical verses, and reflection notes.
- **Memorial of Faithfulness**: A sacred place to look back during trials and remember past deliverances (1 Samuel 7:12).

### 3. 🕊️ Daily Prayer Tracker & Consistency Streak
- **One-Click Daily Check-in**: Record daily prayer devotions with a single tap.
- **Current & Best Streaks**: Motivational streak counter celebrating spiritual consistency.
- **Visual Activity Grid**: 14-day interactive devotion calendar displaying daily intercession activity and notes.

### 4. 💫 "Remembrança de Fidelidade" (Faithfulness Remembrance Card)
- **Automatic Surprise Memory**: Intelligently highlights a past answered prayer from your history directly on the dashboard.
- **Shuffle & Reflect**: Shuffle through past miracles to boost gratitude and faith in present prayers.

### 5. 📅 Google Calendar Devotional Reminders
- **Instant Calendar Sync**: Generate one-click Google Calendar reminders for dedicated daily or weekly intercession times without requiring complex API keys.

### 6. 📄 PDF Testimony & Prayer Report Export
- **Printable Spiritual Booklet**: Export your entire prayer journal — active petitions, answered testimonies, categories, and devotions — into a beautifully styled, print-ready PDF document.

### 7. 📱 Mobile-First PWA & Privacy-First Security
- **Installable PWA**: Install seamlessly on iOS and Android devices with a full-screen standalone app experience.
- **Password-Gated Access**: Protect personal, sensitive spiritual reflections with password protection.
- **Emerald Green Theme (`#008000`) & Dark Mode**: Handcrafted spiritual aesthetic with light and dark mode toggles.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Framework** | React 18 + TypeScript |
| **Styling & UI** | Tailwind CSS v4, Lucide React Icons |
| **Rich Text** | TipTap Core & StarterKit |
| **Database & Realtime** | Firebase Firestore Cloud Database |
| **Build Tooling** | Vite, ESBuild |
| **Storage Strategy** | Real-time cloud sync with client fallback & offline resilience |

---

## 🚀 Getting Started (Development Setup)

### Prerequisites
- Node.js (v18 or higher)
- npm or bun

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd diario-oracao
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

4. **Build for production:**
   ```bash
   npm run build
   ```

---

## 🔒 Security & Privacy

- **Private by Default**: All sensitive reflections and prayer notes stay securely isolated.
- **Firestore Security Rules**: Configured to restrict unauthorized database operations.
- **Local Preference Persistence**: Theme settings, access authentication, and session state are persisted securely in local browser storage.

---

## 📜 License

This project is open for personal devotional use, ministry adaptation, and commercial customization.
