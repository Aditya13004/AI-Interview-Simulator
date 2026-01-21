# 🎯 AI Interview Simulator

A sophisticated, interactive interview simulator powered by AI that helps you practice and improve your interview skills. Built with React, TypeScript, and modern web technologies.

![AI Interview Simulator](https://img.shields.io/badge/React-18.2.0-blue?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-38B2AC?style=for-the-badge&logo=tailwind-css)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-10.16.0-black?style=for-the-badge)

## ✨ Features

### 🗣️ **Realistic Interview Experience**
- **AI-Powered Questions**: Dynamic question selection from comprehensive question bank
- **Typing Animations**: Realistic chat interface with typing indicators
- **Voice Interaction**: Speech-to-text and text-to-speech capabilities
- **Smart Question Bank**: Categorized questions (HR, Technical, Behavioral)

### 📊 **Intelligent Feedback System**
- **Multi-dimensional Scoring**: Keywords, clarity, length, and timing analysis
- **Detailed Feedback**: Specific suggestions for improvement
- **Performance Metrics**: Visual score breakdown with actionable insights
- **Real-time Analysis**: Instant feedback after each response

### 🎨 **Modern UI/UX**
- **Dark/Light Mode**: Seamless theme switching
- **Responsive Design**: Works perfectly on all devices
- **Smooth Animations**: Framer Motion powered transitions
- **Professional Interface**: Clean, modern design

### 📁 **Export & History**
- **Transcript Download**: Save interview sessions as text files
- **Session Management**: Track your interview history
- **Performance Analytics**: Monitor your improvement over time

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-interview-simulator.git
   cd ai-interview-simulator
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18 + TypeScript |
| **Styling** | Tailwind CSS |
| **Animations** | Framer Motion |
| **Icons** | Lucide React |
| **Voice API** | Web Speech API |
| **State Management** | React Hooks |
| **Build Tool** | Create React App |

## 📁 Project Structure

```
ai-interview-simulator/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── ChatBox.tsx          # Main chat interface
│   │   └── FeedbackModal.tsx    # Feedback display modal
│   ├── data/
│   │   └── questions.json       # Question database
│   ├── pages/
│   │   ├── Home.tsx            # Landing page
│   │   └── Interview.tsx       # Interview interface
│   ├── types/
│   │   └── index.ts            # TypeScript definitions
│   ├── utils/
│   │   └── interviewUtils.ts   # Interview logic utilities
│   ├── styles/
│   │   └── global.css          # Global styles
│   └── App.tsx                 # Main app component
├── package.json
├── tailwind.config.js
└── README.md
```

## 🎯 How It Works

### 1. **Question Selection**
- Choose from HR, Technical, or Behavioral questions
- Set difficulty level (Easy, Medium, Hard)
- Select specific domains (Web Dev, Java, Data Science)
- Configure number of questions (1-10)

### 2. **Interview Process**
- Realistic chat interface with typing animations
- Voice input/output support
- Real-time question progression
- Automatic timing and scoring

### 3. **Feedback Analysis**
- **Keywords**: Analyzes relevant terms in your answers
- **Clarity**: Evaluates sentence structure and readability
- **Length**: Checks appropriateness of response length
- **Timing**: Measures response time against expectations

### 4. **Performance Tracking**
- Detailed score breakdown
- Specific improvement suggestions
- Session history and analytics
- Export capabilities

## 🎨 Features in Detail

### Voice Interaction
- **Speech Recognition**: Convert voice to text for answers
- **Text-to-Speech**: AI reads questions aloud
- **Voice Controls**: Toggle voice features on/off
- **Cross-browser Support**: Works on Chrome, Firefox, Safari

### Question Categories

#### HR Questions
- Self-introduction and background
- Motivation and career goals
- Strengths and weaknesses
- Work experience and challenges

#### Technical Questions
- **Web Development**: JavaScript, React, APIs
- **Java**: OOP concepts, data structures
- **Data Science**: ML algorithms, statistics

#### Behavioral Questions
- Leadership scenarios
- Problem-solving situations
- Team collaboration examples

### Scoring System
- **Keywords (25%)**: Relevance of technical terms
- **Clarity (25%)**: Sentence structure and flow
- **Length (25%)**: Appropriate response duration
- **Timing (25%)**: Response time management

## 🚀 Deployment

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
# Upload dist folder to Netlify
```

### GitHub Pages
```bash
npm install --save-dev gh-pages
npm run deploy
```

## 🔧 Customization

### Adding New Questions
Edit `src/data/questions.json`:
```json
{
  "category": {
    "difficulty": [
      {
        "id": "unique_id",
        "question": "Your question here",
        "category": "hr|technical|behavioral",
        "difficulty": "easy|medium|hard",
        "keywords": ["relevant", "keywords"],
        "expectedLength": "2-3 minutes"
      }
    ]
  }
}
```

### Styling Customization
Modify `tailwind.config.js` for theme changes:
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: { /* your colors */ },
        secondary: { /* your colors */ }
      }
    }
  }
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **React Team** for the amazing framework
- **Tailwind CSS** for the utility-first CSS framework
- **Framer Motion** for smooth animations
- **Lucide** for beautiful icons
- **Web Speech API** for voice capabilities

## 📞 Support

If you have any questions or need help:
- Create an issue on GitHub
- Email: your.email@example.com
- Twitter: [@yourusername](https://twitter.com/yourusername)

---

⭐ **Star this repository if you found it helpful!**

Made with ❤️ by [Your Name] 