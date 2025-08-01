# 🤖 AI SMART Chat

A stylish and interactive AI chat interface built with pure HTML, CSS, and JavaScript. This project features a futuristic design with dynamic animations, a welcome screen, and a responsive chat window with voice input capabilities.



## ✨ Features

* **Interactive Welcome Screen**: A stunning welcome animation featuring a floating robot, orbiting particles, and a 3D dot background.
* **Dynamic Typewriter Effect**: The title "AI SMART" is typed out on screen load.
* **Voice-to-Text**: Use your microphone to speak your message, which is transcribed into text using the Web Speech API.
* **Real-time Chat Interface**: A clean and modern chat window that displays user and AI messages.
* **AI Typing Indicator**: Shows a "typing" animation to simulate the AI processing a response.
* **Pre-defined AI Logic**: The AI can respond to greetings, questions about its identity, simple code requests, and more.
* **Basic Markdown Support**: The AI's responses can include **bold** text and basic `code blocks`.
* **Modern Theming**: Uses CSS variables for easy customization of colors and styles.
* **Responsive Design**: The interface is designed to work well on different screen sizes.

---

## 🛠️ Technologies Used

* **HTML5**: For the structure of the application.
* **CSS3**: For all styling, including advanced animations, gradients, flexbox, and CSS variables.
* **JavaScript (ES6+)**: For all the application logic, including chat functions, animations, and DOM manipulation.
* **Web Speech API**: For the voice recognition feature.

---

## 🚀 How to Use

To run this project, you just need a modern web browser that supports the Web Speech API (like Google Chrome, Edge, or Firefox).

1.  **Download the Code**: Download the `index.html` file from this repository.
2.  **Open the File**: Open the `index.html` file directly in your web browser.
3.  **Grant Permissions**: If you want to use the voice input feature, your browser will ask for **microphone permissions**. You must click **"Allow"** for it to work.
4.  **Start Chatting**: Type a message or click the microphone icon to start interacting with AI SMART!

---

## 🔧 Customization

This project is designed to be easily customizable.

### 1. Change the AI and User Name

You can change the user's name by modifying this constant in the `<script>` section:
```javascript
const userName = "YourNameHere";
