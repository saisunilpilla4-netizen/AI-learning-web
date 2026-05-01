# 🧠 AI Academy — Learn Artificial Intelligence Interactively

![AI Academy](https://img.shields.io/badge/Status-Active-brightgreen) ![React](https://img.shields.io/badge/Frontend-React-blue) ![Claude API](https://img.shields.io/badge/AI-Claude%20API-purple) ![License](https://img.shields.io/badge/License-MIT-yellow)

AI Academy is a mobile-friendly learning app designed to help beginners understand Artificial Intelligence through bite-sized lessons, interactive quizzes, and a live AI tutor powered by Claude.

---

## ✨ Features

- 📖 **Lessons** — Covers AI basics, Machine Learning, Neural Networks, and Large Language Models in simple, easy-to-read format
- 🎯 **Quizzes** — Test your knowledge with multiple-choice questions and instant feedback
- ✨ **Live AI Demo** — Chat with a real AI tutor that answers your AI-related questions on the spot
- 📊 **Progress Tracker** — See how many lessons you've completed at a glance

---

## 👥 Who Is It For?

Perfect for students, curious beginners, and anyone who wants to understand how AI works without needing a technical background.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React (JSX) | Frontend UI |
| Inline CSS | Styling (dark futuristic theme) |
| Anthropic Claude API | Live AI tutor |
| Vercel / Netlify | Deployment |

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org) (v18 or higher)
- [VS Code](https://code.visualstudio.com) (recommended editor)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ai-academy.git
   cd ai-academy
   ```

2. **Set up a React project**
   ```bash
   npm create vite@latest . -- --template react
   npm install
   ```

3. **Add the app file**
   - Copy `ai-learning-app.jsx` into the `src/` folder
   - Replace the contents of `src/App.jsx` with:
   ```jsx
   import AILearningApp from './ai-learning-app';
   export default function App() {
     return <AILearningApp />;
   }
   ```

4. **Run the app locally**
   ```bash
   npm run dev
   ```
   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🌐 Deployment

### Deploy to Vercel (Recommended)
1. Create a free account at [vercel.com](https://vercel.com)
2. Run `npm run build` to generate the `dist/` folder
3. Drag and drop the `dist/` folder into Vercel
4. Get your live URL instantly!

### Deploy to Netlify
1. Create a free account at [netlify.com](https://netlify.com)
2. Run `npm run build`
3. Drag and drop the `dist/` folder into Netlify

---

## 🗺️ Future Plans

- [ ] More lessons and topics (Computer Vision, NLP, Ethics in AI)
- [ ] User login and progress saving
- [ ] Android & iOS app via React Native
- [ ] Leaderboard and achievements
- [ ] Multilingual support

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙌 Acknowledgements

- [Anthropic](https://anthropic.com) for the Claude API
- [Vite](https://vitejs.dev) for the blazing fast build tool
- [Vercel](https://vercel.com) for easy deployment

---

> Built with ❤️ to make AI education accessible to everyone.
