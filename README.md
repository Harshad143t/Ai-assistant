# CareerGuide AI 🤖

> An AI-powered career guidance web application that helps users explore career paths, skills, and job directions through a conversational interface.

[![Live Demo](https://img.shields.io/badge/Live-Demo-2ea44f?style=for-the-badge)](https://harshad143t.github.io/CareerGuide-Ai/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 📌 Overview

CareerGuide is a browser-based AI career advisor built with vanilla HTML, CSS, and JavaScript. Users can describe their interests, select skills, and have a conversation with an AI advisor to receive career and skill-development suggestions.

The project was built as a hands-on exploration of integrating an AI API into a frontend application while creating a practical user experience around it.

## ✨ Features

- 💬 Conversational AI career guidance
- 🧩 Selectable skills and interests to personalize suggestions
- 🗂️ Multiple chat conversations with local history
- 🌙 Persistent light/dark theme
- ⌨️ Interactive typing-style welcome messages
- 🗑️ Create, switch between, and delete conversations
- 📱 Responsive interface for different screen sizes
- 🚫 Basic inappropriate-language filtering

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Application structure |
| CSS3 | Styling, responsive layout, and themes |
| JavaScript | Application logic and UI interactions |
| Google Gemini API | AI-generated career guidance |
| LocalStorage | Chat history, conversations, selected skills, and theme preferences |
| Font Awesome | Interface icons |

## 🧠 How It Works

1. The user enters their interests or career-related question.
2. Optional skills and interests can be selected from the skills panel.
3. The application sends the conversation context and selected skills to the AI service.
4. The AI response is displayed inside the chat interface.
5. Conversation data and preferences are stored locally in the browser.

## 🌐 Live Demo

**[Open CareerGuide AI](https://harshad143t.github.io/CareerGuide-Ai/)**

## 📂 Project Structure

```text
CareerGuide-Ai/
├── index.html
├── style.css
├── animations.css
├── script.js
├── pdf.js
└── README.md
```

## ⚠️ Security Note

The current frontend implementation contains a client-side Gemini API key. **Do not use this implementation with a real production API key.** A public frontend cannot securely keep API credentials secret because browser-delivered code can be inspected by users.

A future version should move the Gemini API request to a backend or serverless function and keep the API key in environment variables/secrets.

## 🚧 Future Improvements

- Move AI API calls to a secure backend/serverless function
- Complete PDF career-roadmap export
- Improve error handling and loading states
- Add stronger input validation
- Improve accessibility
- Add richer career-roadmap generation

## 👨‍💻 Author

**Harshad Ingle**

- GitHub: [@Harshad143t](https://github.com/Harshad143t)
- Portfolio: [harshad143t.github.io/portfolio](https://harshad143t.github.io/portfolio/)
