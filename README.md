# 🧠 NexusAI — Financial & Health Intelligence Platform

![HTML](https://img.shields.io/badge/HTML5-Single--File-orange?logo=html5)
![Claude AI](https://img.shields.io/badge/Powered%20by-Claude%20AI-blueviolet?logo=anthropic)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

> An AI-powered dual-module platform combining **personal financial planning** and **hypertension risk prediction** — built with Claude AI (Anthropic) and pure HTML/CSS/JS.

---

## 📸 Modules

### 💚 Module 1 — AI Financial Advisor
Personalized financial planning for students, professionals, and retirees.

- Income, expenses, savings & debt analysis
- Live metrics: monthly surplus, savings rate, debt-to-income ratio
- Quick-load scenarios: 🎓 Student · 💼 Professional · 🏖️ Retiree
- AI-generated plan: budget optimization, SIP/investment roadmap, debt strategy, goal feasibility, 90-day action plan
- Indian financial context: ₹, SIP, ELSS, NPS, PPF, FD

### ❤️ Module 2 — Hypertension Predictor
Clinical BP stage classification and cardiovascular risk assessment.

- Inputs: BP readings, BMI, pulse, age, gender, lifestyle factors, symptoms, medical history
- ACC/AHA BP classification: Normal → Elevated → Stage 1 → Stage 2 → Hypertensive Crisis
- Cardiovascular risk score with visual indicators
- Quick test scenarios: ✅ Normal · ⚠️ Elevated · 🔴 Stage 1 · 🚨 Crisis
- AI decision-support: DASH diet, exercise prescription, monitoring protocol, 90-day roadmap

---

## 🚀 Getting Started

### Option 1 — Open Directly (No Setup)
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/nexusai.git
cd nexusai

# Open in browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### Option 2 — Local Dev Server
```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .

# Then visit:
# http://localhost:8080
```

---

## 🗂️ Project Structure

```
nexusai/
├── index.html          # Full application — single self-contained file
├── .gitignore          # Git ignore rules
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| Fonts | Google Fonts — Syne, DM Sans, DM Mono |
| AI Model | Claude Sonnet (`claude-sonnet-4-20250514`) |
| API | Anthropic Messages API with SSE Streaming |
| Deployment | Static — any host (GitHub Pages, Netlify, Vercel) |

---

## 🌐 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your app will be live at `https://YOUR_USERNAME.github.io/nexusai`

---

## ⚙️ How It Works

```
User Input
    ↓
Form Data Collection (JS)
    ↓
Computed Metrics (surplus, savings rate, risk score, BP stage)
    ↓
Prompt Engineering (financial/clinical context)
    ↓
Anthropic Claude API (streaming SSE)
    ↓
Real-time AI Response Rendering
```

---

## ⚠️ Disclaimers

**Medical:** Hypertension predictions are for *decision-support purposes only* and are **not** a substitute for professional medical diagnosis or treatment. Always consult a licensed physician.

**Financial:** Financial advice generated is educational in nature. Consult a SEBI-registered investment advisor before making investment decisions.

---

## 📄 License

```
MIT License — free to use, modify, and distribute with attribution.
```

---

## 🙌 Acknowledgements

- [Anthropic](https://anthropic.com) — Claude AI API
- [Google Fonts](https://fonts.google.com) — Syne, DM Sans, DM Mono
- ACC/AHA 2017 Hypertension Guidelines — BP classification reference
