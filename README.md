# ✦ Radhika Chhangani — Portfolio

Ultra-premium portfolio with cinematic intro, glassmorphism UI, and Node.js + MongoDB backend.

## 📁 Folder Structure
```
portfolio/
├── index.html              ← Open directly in browser (works standalone)
├── README.md
└── backend/
    ├── server.js           ← Express + MongoDB + Nodemailer
    ├── package.json
    └── .env.example        ← Copy to .env and fill in your values
```

## 🚀 Quick Start

### Frontend Only (instant)
Open `index.html` in any browser. Done!

### Full Stack (with email + DB)
```bash
cd backend
npm install
cp .env.example .env   # fill in MongoDB URI + Gmail App Password
npm start              # http://localhost:3000
```

Then in index.html, update the sendMsg() function to call fetch('/api/contact', ...) instead of the simulated delay.

## ✨ Features
- Cinematic intro: "She Builds. She Leads. She Creates."
- Blur-to-glow name reveal animation
- Sparkle cursor trail
- 4-color theme accent switcher  
- Glassmorphism UI throughout
- Typing role animation (6 roles)
- 3D tilt project cards with hover overlay
- Floating icon animations
- Scroll reveal on all sections
- Counter animation for stats
- Skill bubble ripple effect
- Leadership timeline
- Glass contact form + backend API
- MongoDB message storage
- Email notifications (Nodemailer)
- Fully responsive
- SEO optimized

## 🎨 Customize
- Update links, email, and GitHub URLs in index.html
- Replace emoji 👩‍💻 with your actual photo (<img> tag)
- Edit project cards with your real projects
- Swap colors in :root CSS variables

Made with 💜 for Radhika Chhangani
