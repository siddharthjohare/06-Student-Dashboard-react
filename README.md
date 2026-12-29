# 🎓 Student Manager Dashboard

A responsive student management dashboard built with **React.js** and **Vite**. It supports adding, editing, and deleting students, real-time search, course filtering, inline form validation, auto-hiding toast notifications, and `localStorage` persistence.

---

## 🚀 Live Demo
👉 **[View Live Student Dashboard](https://06-student-dashboard-react.vercel.app/)**

---

## ✨ Features
- **Full CRUD Operations:** Add new students, edit existing records, and delete entries with confirmation (`window.confirm`).
- **Search & Course Filter:** Instantly search students by name and filter the table by course.
- **Inline Form Validation:** Checks for required fields and valid email format before submission.
- **Toast Notifications:** Reusable, auto-hiding toast messages (managed cleanly with `useRef` timeout) for user feedback.
- **Persistent Data:** Loads and saves student records automatically using browser `localStorage`.
- **Responsive UI:** Two-column CSS Grid layout that adapts smoothly to mobile screens (`< 768px`) with color-coded grade badges.

---

## 🔄 How it Works
1. **State & Persistence:** On initial load, `useState` reads saved records from `localStorage` (falling back to default mock data if empty), and `useEffect` keeps `localStorage` synced whenever records change.
2. **Add / Edit / Delete:** Submitting the controlled form adds a record (`Date.now()` ID) or updates an existing one via `.map()`, while delete removes it via `.filter()`.
3. **Filter & Feedback:** Typing in the search bar or choosing a course dynamically filters the table rows, and every action triggers an auto-hiding toast notification.

---

## 📦 Tech Stack
- **Frontend:** React.js (Functional Components & Hooks: `useState`, `useEffect`, `useRef`)
- **Build Tool:** Vite
- **Styling:** CSS3 (CSS Grid, Flexbox, Media Queries)
- **Storage:** Browser `localStorage`

---

## 📂 Project Structure
```text
src/
├── components/
│   ├── Header.jsx         # Displays title and live total student count
│   ├── StudentForm.jsx    # Controlled form with inline validation for add/edit
│   ├── StudentTable.jsx   # Search, course filter, grade badges, and table actions
│   └── Toast.jsx          # Auto-hiding notification banner
├── App.jsx                # Main state, CRUD handlers, and LocalStorage sync
└── App.css                # Responsive grid layout, badges, and animations
```

---

## 🖥️ Run Locally
```bash
git clone https://github.com/siddharthjohare/06-Student-Dashboard-react.git
cd 06-Student-Dashboard-react
npm install
npm run dev
```

---

## 🔧 Future Improvements
- Replace `Date.now()` IDs with backend database IDs when an API is connected
- Add pagination for large student lists
- Add a screenshot or short demo GIF
