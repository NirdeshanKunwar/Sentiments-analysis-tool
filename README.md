# 🧠 SentimentAI — Emotion Intelligence Tool

> AI-powered sentiment analysis using Claude. Detects emotions, scores polarity, and extracts key phrases from any text.

## ✨ Features
- Overall sentiment — Positive, Negative, Neutral, Mixed
- Confidence scoring
- Emotion detection (Joy, Anger, Frustration, etc.)
- Key phrase extraction
- AI-written summary
- Animated, responsive UI

## 🛠 Tech Stack
| Layer    | Technology            |
|----------|-----------------------|
| Frontend | HTML, CSS, Vanilla JS |
| Backend  | Node.js + Express     |
| AI       | Anthropic Claude API  |

## 🚀 Setup

### 1. Clone
\`\`\`bash
git clone https://github.com/nirkunwar6/sentiment-ai.git
cd sentiment-ai
\`\`\`

### 2. Install
\`\`\`bash
npm install
\`\`\`

### 3. Add API Key
\`\`\`bash
cp .env.example .env
\`\`\`
Edit `.env` and paste your key from [console.anthropic.com](https://console.anthropic.com)

### 4. Run
\`\`\`bash
npm start
\`\`\`
Open → **http://localhost:3000**

## 📁 Structure
\`\`\`
sentiment-ai/
├── index.html         ← Frontend UI
├── backend/
│   └── server.js      ← API proxy (keeps key safe)
├── package.json
├── .env.example
├── .gitignore
└── README.md
\`\`\`

## 🌐 Deploy Free on Render
1. Push to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect repo, set `ANTHROPIC_API_KEY` in environment
4. Build: `npm install` | Start: `npm start`

## 👨‍💻 Author
**Nir Kunwar** — CS Student, GoldenGate College, Kathmandu
- GitHub: [@nirkunwar6](https://github.com/nirkunwar6)
- Portfolio: [nirkunwar6.github.io](https://nirkunwar6.github.io)

> If this helped you, please ⭐ star the repo!
