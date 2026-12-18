# MYP Study Master

A full-stack study planner, flashcard tool, resource hub, built for IB Middle Years Programme (MYP) students.

## 🌐 Live Demo (Vercel)

* **Live App:** [View on Vercel](https://mypstudymaster-kzfyjfygq-saumyaa3.vercel.app/) 

---

## 💻 Running Locally

### Prerequisites
* [Node.js](https://nodejs.org) (v18 or higher recommended)
* `npm` (included with Node.js)

### Installation & Setup
1. **Navigate to the project folder:**
   ```bash
   cd "MYPStudyMaster 5"
   ```
   *(Or clone from GitHub if using Git: `git clone https://github.com && cd myphub`)*

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open in your browser:**
   Visit **`http://localhost:3000`** *(Note: Changed from port `5000` to avoid conflicts with macOS AirPlay Receiver)*.

### Production Build (Local Preview)
To build and preview the production bundle locally:
```bash
npm run build
npm run start
```

---

## ✨ Key Features
* **Subject & Timetable Generator:** Add MYP subjects with weekly study hour targets and generate balanced daily study blocks.
* **Weekly Study Goals:** Track and check off weekly academic goals by subject.
* **Flashcard Decks & Mastery Tracking:** Create decks, review cards, and track mastery percentages across subjects.
* **Resource Library:** Organize and access past papers, revision notes, and study materials.
* **Activity & Service Tracker:** Log hours, dates, status, and learning outcomes for extracurricular and service activities.

## 🛠️ Tech Stack
* **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
* **Backend:** Node.js, Express, Zod
* **Database / ORM:** Drizzle ORM (PostgreSQL-ready schema with in-memory fallback)
