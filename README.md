# 🎓 Campus Unified Platform

A modern, responsive student portal for college campus life — built with vanilla HTML, CSS & JavaScript.

---

## 📁 Folder Structure

```
campus-unified/
├── index.html          ← Login Page
├── dashboard.html      ← Home Dashboard
├── attendance.html     ← Attendance Tracker
├── results.html        ← Internal & Semester Results
├── approvals.html      ← OD & Outpass Approvals
├── notes.html          ← Study Notes (3-step navigation)
├── events.html         ← Campus Events & Hackathons
├── calendar.html       ← Academic Calendar
│
├── css/
│   ├── main.css        ← Global variables, reset, shared styles
│   ├── login.css       ← Login page styles
│   ├── dashboard.css   ← App shell, sidebar, topnav, cards
│   ├── attendance.css  ← Attendance page styles
│   ├── results.css     ← Results page styles
│   ├── approvals.css   ← Approvals page styles
│   ├── notes.css       ← Notes page styles
│   └── events.css      ← Events & Calendar styles
│
└── js/
    ├── data.js         ← All dummy JSON data
    ├── auth.js         ← Login, session, logout
    ├── dashboard.js    ← Dashboard logic
    ├── attendance.js   ← Attendance page logic
    ├── results.js      ← Results page logic
    ├── approvals.js    ← Approvals page logic
    ├── notes.js        ← Notes 3-step navigation logic
    ├── events.js       ← Events page logic
    └── calendar.js     ← Calendar page logic
```

---

## 🚀 How to Run Locally

### Option 1 — Open directly (simplest)
Just open `index.html` in any modern browser. No server needed.

### Option 2 — Using VS Code Live Server
1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **"Open with Live Server"**

### Option 3 — Using Python HTTP server
```bash
cd campus-unified
python3 -m http.server 5500
# Open: http://localhost:5500
```

### Option 4 — Using Node.js
```bash
cd campus-unified
npx serve .
# Follow the URL shown in terminal
```

---

## 🔐 Demo Login Credentials

| Roll Number | Password     | Name                      |
|-------------|--------------|---------------------------|
| 21CS101     | student123   | Arjun Krishnamurthy       |
| 21EC202     | ec2024       | Priya Meenakshisundaram   |

---

## ✨ Features

| Page              | Features |
|-------------------|----------|
| **Login**         | Roll + Password auth, animated background, show/hide password |
| **Dashboard**     | Profile card, 6 quick-access cards, announcements ticker, greeting by time |
| **Attendance**    | Animated ring chart, subject-wise progress bars, status badge |
| **Results**       | Internals (3 IAs), Semester Results (5 sems), GPA/SGPA display |
| **Approvals**     | OD & Outpass tracking, status filters, new request modal |
| **Notes**         | 3-step drill-down: Subject → Unit → Files with download |
| **Events**        | Filter by category, featured event banner, register button |
| **Calendar**      | Interactive month calendar with event dots, event sidebar |

---

## 🎨 Design System

- **Theme**: Deep Navy + Electric Cyan glassmorphism
- **Fonts**: Syne (display/headings) + DM Sans (body)
- **Icons**: Font Awesome 6
- **Colors**: CSS custom properties (`--accent`, `--green`, `--red`, etc.)
- **Cards**: Glass-morphism with backdrop-filter blur
- **Animations**: Fade-in-up, progress bar fills, ring chart animation

---

## 🔮 Future Upgrade Suggestions

### 🔥 Firebase Integration
```
- Firebase Authentication for real login
- Firestore for storing student data
- Real-time attendance updates
- Push notifications via FCM
```

### 🛠 Backend / Admin Panel
```
- Node.js + Express REST API
- Admin panel for faculty to:
  - Upload marks
  - Approve/reject OD & outpass
  - Post announcements
  - Upload notes/PDFs
```

### 📱 PWA / Mobile App
```
- Convert to Progressive Web App (service worker + manifest)
- Offline support for notes and timetable
- React Native or Flutter app wrapper
```

### 🔔 Push Notifications
```
- Exam schedule reminders
- Attendance shortage alerts
- New announcement notifications
- Approval status changes
```

### 📊 Analytics Dashboard
```
- Attendance trend charts (Chart.js)
- Performance comparison graphs
- Predictive attendance warnings
```

---

## 🧑‍💻 Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox, Animations
- **JavaScript (ES6+)** — Vanilla JS, sessionStorage, DOM manipulation
- **Font Awesome 6** — Icons (CDN)
- **Google Fonts** — Syne + DM Sans (CDN)

---

Built with ❤️ as a startup-grade student portal concept.
