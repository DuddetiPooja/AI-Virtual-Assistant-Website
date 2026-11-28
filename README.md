# 🤖 AI Virtual Assistant Website
Meet **Wednesday**, a voice-controlled virtual assistant that runs in your web browser. It's built with plain HTML, CSS, and JavaScript. Click a button, speak a command, and Wednesday answers out loud or opens what you need. There's nothing to install and no frameworks.

🔗 **Live Demo:** [duddetipooja.github.io/AI-Virtual-Assistant-Website](https://duddetipooja.github.io/AI-Virtual-Assistant-Website/)


## 🎙️ How to Use
1. Open the website in **Google Chrome** or **Microsoft Edge**.
2. Click the **Ask Me** button.
3. Allow microphone access when your browser asks.
4. Speak a command. Wednesday replies with her voice or opens the page you asked for.


## 🗣️ Voice Commands
| Say this | What Wednesday does |
|----------|---------------------|
| 👋 "Hello" / "Hi" | Greets you |
| 🕒 "Time" | Tells the current time |
| 📅 "Date" | Tells today's date |
| 🌦️ "Weather in [city]" | Tells the weather for that city |
| ▶️ "Open YouTube" | Opens YouTube |
| 🎵 "Play [song or video]" | Searches YouTube for it |
| 🎧 "Open Spotify" | Opens Spotify |
| 🌐 "Open Google" | Opens Google |
| 🔍 "Search for [topic]" | Searches Google for your topic |
| ⏱️ "Pomodoro" | Opens the Pomodoro focus timer |
| 🎮 "Games" | Opens a fun game to relax |
| 🙏 "Thank you" | Replies politely |


## ✨ Features
- Voice recognition using the **Web Speech API**
- Spoken replies with **speech synthesis**
- Opens websites and searches Google and YouTube by voice
- Built-in **Pomodoro timer** with three modes:
  - 🍅 Pomodoro: 25 minutes
  - ☕ Short break: 5 minutes
  - 🛋️ Long break: 15 minutes
- Extra pages: **About**, **Contact Us**, and **Help** (a list of all the commands)
- Lightweight: runs entirely in the browser


## 🛠️ Built With
| Technology | Purpose |
|------------|---------|
| **HTML** | Page structure |
| **CSS** | Styling and layout |
| **JavaScript** | Voice commands and timer logic |
| **Web Speech API** | Speech recognition and speech synthesis |


## 📁 Project Structure
AI-Virtual-Assistant-Website/
├── index.html      # Home page with the voice assistant
├── about.html      # About page
├── contact.html    # Contact page
├── help.html       # List of voice commands
├── pomodoro.html   # Pomodoro timer page
├── app.js          # Voice assistant logic
├── pomodoro.js     # Timer logic
├── style.css       # Styles
└── AI-Robot.png    # Assistant image

## 🚀 Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/duddetipooja/AI-Virtual-Assistant-Website.git
   ```
2. Open the folder:
   ```bash
   cd AI-Virtual-Assistant-Website
   ```
3. Open `index.html` in Chrome or Edge.

> ⚠️ **Note:** Voice recognition works only in browsers that support the Web Speech API, such as Chrome and Edge. You also need to allow microphone access.


## 🔮 Future Improvements
- Continuous listening mode (no button click needed)
- More voice commands, such as jokes, news, and reminders
- Show what you said on the screen as text
- Dark mode toggle
- Support for more languages
