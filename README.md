# 🏆 JavaScript Vocabulary Quiz

**JavaScript Vocabulary Quiz** is a **fun and interactive vocabulary learning game** designed to help users improve their **English vocabulary**. It features **dynamic, JSON-driven questions**, **SweetAlert2 notifications**, and built-in **text-to-speech pronunciation** — all running in a single static page with **vanilla JavaScript** (no backend, no build step).

<p align="left">
  <img src="https://img.shields.io/badge/JavaScript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="License">
</p>

![Banner](./src/images/banner.png)

## 📚 Table of Contents

- [Features](#-features)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Setup & Installation](#-setup--installation)
- [Technologies Used](#-technologies-used)
- [License](#-license)
- [Contributing](#-contributing)
- [Connect with Me](#-connect-with-me)

## 🚀 Features

✔ **Multiple Vocabulary Levels** – Choose between two word lists (125 and 105 words) 📚
✔ **Two Learning Modes** – Word → Translation or Translation → Word 🔄
✔ **Text-to-Speech** – Click the speaker icon to hear the correct English pronunciation 🔊
✔ **SweetAlert2 Notifications** – Engaging, animated feedback after every answer 🎉
✔ **Countdown Timer** – 15 seconds per question keeps you focused ⏳
✔ **Mistake Limit** – The game resets after 5 wrong answers, adding a bit of pressure 😅
✔ **Score Tracking** – Earn 10 points per correct answer 🏅
✔ **Responsive UI** – Built with Bootstrap 5 for a clean experience on any device 🎨

## 🎯 How It Works

1️⃣ Select a vocabulary level from the dropdown menu.
2️⃣ Choose a learning mode (**Word → Translation** or **Translation → Word**).
3️⃣ Pick the correct translation out of 3 shuffled options.
4️⃣ Earn 10 points for every correct answer, but be careful — **5 mistakes reset the game!**
5️⃣ Click the 🔊 **speaker icon** to hear the English word pronounced aloud.
6️⃣ Answer all the words in the list to see your final score.

## 📂 Project Structure

```
javascript-vocabulary-quiz/
├── index.html                  # App markup + game logic (vanilla JS)
├── src/
│   ├── css/
│   │   └── style.css           # Styling and animations
│   ├── js/
│   │   ├── vocabulary8.json    # Vocabulary set 1 (125 words)
│   │   └── vocabulary9.json    # Vocabulary set 2 (105 words)
│   └── images/
│       └── banner.png          # Project banner
├── LICENSE
└── README.md
```

Each vocabulary entry follows this shape:
```json
{ "word": "Helmet", "translation": "dubulg'a", "emoji": "⛑️" }
```
> Translations are provided in Uzbek, since the app is aimed at Uzbek-speaking learners of English vocabulary.

## 🔧 Setup & Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Iqbolshoh/javascript-vocabulary-quiz.git
```

### 2️⃣ Navigate to the project directory
```bash
cd javascript-vocabulary-quiz
```

### 3️⃣ Open `index.html` in your browser and start playing! 🚀
No build tools, package installs, or server required — everything runs client-side.

## 🖥 Technologies Used
![HTML](https://img.shields.io/badge/HTML-%23F06529.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-%23563D7C.svg?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![JSON](https://img.shields.io/badge/JSON-%23000000.svg?style=for-the-badge&logo=json&logoColor=white)

## 📜 License
This project is open-source and available under the [MIT License](./LICENSE).

## 🤝 Contributing
🎯 Contributions are welcome! If you have suggestions or want to enhance the project, feel free to fork the repository and submit a pull request.

## 📬 Connect with Me
💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iqbolshoh/)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/templates_uz_support)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh_777)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_777)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@Iqbolshoh_777)

</div>
