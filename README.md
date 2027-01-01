# 🏆 JavaScript Vocabulary Quiz

A small **English vocabulary quiz** for Uzbek-speaking learners. Pick a word list, see an English word (with an emoji hint), and choose its Uzbek translation from three answers — or play it the other way round. Every question has a 15-second timer, you can hear the word pronounced, and five mistakes restart the game. Plain **HTML, CSS and JavaScript**: one page, no build step, no backend.

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Bootstrap-5.3-%237952B3.svg?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5.3">
  <img src="https://img.shields.io/badge/Words-230-orange.svg?style=for-the-badge" alt="230 words">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [Features](#-features)
- [Screenshots](#-screenshots)
- [How to play](#-how-to-play)
- [Getting started](#️-getting-started)
- [Structure](#-structure)
- [Adding your own words](#️-adding-your-own-words)
- [Tech](#-tech)
- [Contributing](#-contributing)
- [License](#-license)
- [Connect with Me](#-connect-with-me)

## 🚀 Features

- 📚 **Two word lists** — *Vocabulary 8* (125 words) and *Vocabulary 9* (105 words), each word with an Uzbek translation and an emoji hint.
- 🔄 **Two modes** — **Word → Translation** (English word, pick the Uzbek meaning) or **Translation → Word** (Uzbek meaning, pick the English word). You can switch mode during a game.
- 🎯 **Three answers per question** — the right one plus two random answers from the same list, shuffled every time.
- ⏳ **15-second timer** — when time runs out, the game moves on to the next word.
- 🏅 **Score** — 10 points for every right answer; the top line shows time, question number and score.
- ❌ **Five mistakes and you start over** — a wrong answer keeps you on the same word, the fifth one restarts the list.
- 🔊 **Pronunciation** — the speaker icon reads the English word aloud (browser speech synthesis, `en-US`); it is also spoken after every right answer.
- 🎉 **Instant feedback** — SweetAlert2 pop-ups for right, wrong, time-up and the final result.
- 📱 **Responsive** — works on desktop and phones.

## 👀 Screenshots

| Start | Question |
| :---: | :---: |
| ![Start screen](./screenshots/start.webp) | ![A question](./screenshots/question.webp) |

| Right answer | Wrong answer |
| :---: | :---: |
| ![Right answer](./screenshots/correct.webp) | ![Wrong answer](./screenshots/wrong.webp) |

| Final result |
| :---: |
| ![Final result](./screenshots/results.webp) |

| Mobile: question | Mobile: right answer | Mobile: wrong answer | Mobile: result |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/mobile-question.webp" alt="Mobile question" width="200"> | <img src="./screenshots/mobile-correct.webp" alt="Mobile right answer" width="200"> | <img src="./screenshots/mobile-wrong.webp" alt="Mobile wrong answer" width="200"> | <img src="./screenshots/mobile-results.webp" alt="Mobile final result" width="200"> |

## 🎮 How to play

1. **Choose a dictionary** — *Vocabulary 8* or *Vocabulary 9*. The game starts right away.
2. **Choose a mode** (optional) — *Word → Translation* is the default, *Translation → Word* turns it around.
3. **Read the word** and look at the emoji hint. Click 🔊 to hear the English word.
4. **Click the right answer** out of three, within 15 seconds.
   - ✅ Right: +10 points, the word is spoken, the next one comes up.
   - ❌ Wrong: the mistake counter goes up and you try the same word again. **Five mistakes restart the game.**
   - ⏳ Time is up: you move on to the next word without points.
5. **Finish the list** to see how many words you got right and your total score, then click **Play again**.

## 🛠️ Getting started

```sh
git clone https://github.com/Iqbolshoh/javascript-vocabulary-quiz.git
cd javascript-vocabulary-quiz
python3 -m http.server 8000
# then open http://127.0.0.1:8000/
```

Use a local server (any static server works): the word lists are loaded with `fetch()`, which browsers block on `file://`. It also runs as is on GitHub Pages or any static host.

Bootstrap 5.3, Font Awesome 6 and SweetAlert2 are loaded from public CDNs, so the page needs an internet connection.

## 📂 Structure

```
javascript-vocabulary-quiz/
├── index.html                # page markup + all the game logic (vanilla JS)
├── src/
│   ├── css/style.css         # gradient background, card, answer buttons, animations, phone layout
│   ├── js/vocabulary8.json   # word list "Vocabulary 8" (125 words)
│   ├── js/vocabulary9.json   # word list "Vocabulary 9" (105 words)
│   └── images/banner.png     # old project banner
├── screenshots/              # pictures used in this README
├── LICENSE
└── README.md
```

## ✍️ Adding your own words

Every word list is a JSON array of objects:

```json
[
  { "word": "Accommodation", "translation": "turar joy", "emoji": "🏠" },
  { "word": "Coast", "translation": "sohil", "emoji": "🌊" }
]
```

To add a new list, put a file such as `vocabulary10.json` into `src/js/` (at least three words with different translations) and add an option for it to the dictionary dropdown in `index.html`:

```html
<option value="vocabulary10.json">Vocabulary 10</option>
```

## 🖥 Tech

- **HTML5 + CSS3** — one page, CSS animations, a gradient theme.
- **Vanilla JavaScript** — game state, timer, answer shuffling, `fetch()` for the word lists, the Web Speech API (`speechSynthesis`) for pronunciation.
- **[Bootstrap 5.3](https://getbootstrap.com)** — form controls and layout helpers.
- **[SweetAlert2](https://sweetalert2.github.io)** — feedback pop-ups.
- **[Font Awesome 6](https://fontawesome.com)** — the speaker icon.

## 🤝 Contributing

Ideas and fixes are welcome — for example: more word lists, random word order, a "review my mistakes" round, keyboard shortcuts (1/2/3) for the answers, or saving the best score in `localStorage`.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit your changes and push the branch.
4. Open a pull request.

## 📜 License

MIT — see [LICENSE](LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
