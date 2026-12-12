<div align="center">

<img src="assets/header.svg" width="100%" alt="Player 1: Hassan, press start"/>

<a href="https://github.com/hassanq2003">
  <img src="https://readme-typing-svg.demolab.com?font=Press+Start+2P&size=18&duration=3000&pause=800&color=FEDE5D&center=true&vCenter=true&width=760&height=50&lines=%3E+LOADING+PLAYER+DATA...;%3E+CLASS%3A+GAME+DEV+%2F+AI+ENGINEER;%3E+SPECIAL+MOVE%3A+RAG+CHATBOTS+%F0%9F%A4%96;%3E+CURRENT+WORLD%3A+UNITY+%26+BROWSER+GAMES+%F0%9F%8E%AE;%3E+READY+PLAYER+ONE%3F" alt="Typing intro" />
</a>

<p>
  <img src="https://komarev.com/ghpvc/?username=hassanq2003&label=PLAYERS%20JOINED&color=ff3864&style=for-the-badge" alt="profile views" />
  <img src="https://img.shields.io/github/followers/hassanq2003?label=PARTY%20MEMBERS&style=for-the-badge&color=36f9f6&labelColor=0b0221" alt="followers" />
  <img src="https://img.shields.io/badge/STATUS-ONLINE-72f1b8?style=for-the-badge&labelColor=0b0221" alt="online" />
</p>

I build AI systems, multiplayer apps, and games: RAG chatbots, a real-time card game, browser games and Unity titles.

</div>

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

## 🕹️ Player Profile

<div align="center"><img src="assets/player-card.svg" width="640" alt="Character sheet"/></div>


- 👀 I'm interested in game development
- 🌱 I'm currently learning Unity
- 💞️ I'm looking to collaborate on game development projects
- 📫 How to reach me: Instagram
- ⚡ Fun fact: I love to play football and cricket

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

## 🎒 Inventory (Skills)

**⚔️ Weapons (Languages)**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly%20(x86)-654FF0?logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

**🔮 Magic (AI / ML)**
![RAG](https://img.shields.io/badge/RAG-retrieval--augmented%20generation-6E40C9)
![FAISS](https://img.shields.io/badge/FAISS-0467DF)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?logo=huggingface&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Whisper](https://img.shields.io/badge/faster--whisper-412991)
![OpenAI API](https://img.shields.io/badge/OpenAI%20%2F%20OpenRouter%20%2F%20Groq-412991?logo=openai&logoColor=white)

**🛡️ Gear (Web, mobile & backend)**
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![React](https://img.shields.io/badge/React%20%2B%20Vite-646CFF?logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black)

**🎮 Game engines**
![Unity](https://img.shields.io/badge/Unity-000000?logo=unity&logoColor=white)
![HTML5 Canvas](https://img.shields.io/badge/Browser%20games-HTML5%20%2B%20JS-E34F26)

**🧰 Tools**
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

## 🗺️ Quest Log (Projects)

### 🤖 World 1 · AI

#### [UniGuide AI](https://github.com/hassanq2003/UniGuide-AI)
A multilingual admissions assistant for FAST-NUCES Islamabad. It answers in **English, Urdu and Roman Urdu**, by text or voice, using only verified official sources. Every claim carries a citation and a "last verified" date, and when the sources don't cover a question it says so and gives the admissions office contact.
- Hybrid retrieval: **BM25 + FAISS** over scraped and OCR'd official pages
- A **RoBERTa** query classifier and **SigLIP 2** image search
- Voice in and out with **faster-whisper** and edge-tts / gTTS
- **FastAPI** backend and a **React + Vite + TypeScript** frontend, with tests
- Switches to another university by editing one config file

`Python` `FastAPI` `FAISS` `BM25` `Transformers` `PyTorch` `React` `TypeScript`

#### [PDF RAG Chatbot](https://github.com/hassanq2003/pdf_rag)
A Django web app where you upload a PDF and chat with it. It extracts the text, stores embeddings in **ChromaDB**, and answers from the document using GPT-4o through **OpenRouter**.

`Python` `Django` `ChromaDB` `OpenRouter`

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

### 🃏 World 2 · Apps

#### [Rang](https://github.com/hassanq2003/rang)
A real-time 4-player trump card game for **Android, iOS and the web**: two teams, a secret trump suit and 13 rounds.
- **Online rooms** with 4-digit codes over a hosted Socket.io server, plus local Wi-Fi play and an offline mode against AI
- **Cheat-proof server:** it validates every move and sends each player only their own hand
- Auto-reconnect, with a bot that plays for anyone who drops out until they rejoin
- **Firebase** email sign-in, and every finished game saved to Firestore with win stats
- Animated dealing and card throws, synthesized sound effects, and 26 passing tests

`TypeScript` `React Native` `Expo` `Socket.io` `Firebase` `Render`

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

### 🎮 World 3 · Games

#### [HordeBreak](https://github.com/hassanq2003/HordeBreak)
A browser horde-survival shooter with nothing to install.
- **50+ abilities** for different builds, and three modes: Endless, Campaign and Boss Rush
- Boss fights with telegraphed attacks, laser sweeps, dashes and enrage phases, ending with the superboss **The Sovereign**
- **2-player co-op**, a persistent upgradable base, daily rewards and achievements

`JavaScript` `HTML5`

#### [Platformer](https://github.com/hassanq2003/Platformer)
A 2D platformer made in **Unity 6**, with a player controller, camera follow, animated UI and **CrazyGames SDK** integration for web publishing.

`C#` `Unity`

#### [Merge Fruits](https://github.com/hassanq2003/Merge_Fruits)
A fruit-merging puzzle game in Unity: drop fruits, merge matching ones into bigger fruits, and use power-ups to chase a high score.

`C#` `Unity`

#### [Space Shooter](https://github.com/hassanq2003/SpaceShooter)
A 2D Unity shooter with enemy waves that follow paths, health and damage systems, a scrolling background, score keeping and retry menus.

`C#` `Unity`

#### [Snow Boarder](https://github.com/hassanq2003/SnowBoarder)
A Unity snowboarding game with physics-based riding, crash detection, a finish line, sound effects and scoring.

`C#` `Unity`

#### [BrickBreaker-ASM](https://github.com/hassanq2003/BrickBreaker-ASM)
A console Brick Breaker written entirely in **x86 Assembly**, for a Computer Organization and Assembly Language (COAL) course. It has three levels that speed up as you go, different tile patterns, sound effects, and a top-10 scoreboard saved to a file.

`Assembly`

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

## 📊 High Scores

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=hassanq2003&show_icons=true&theme=radical&hide_border=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hassanq2003&layout=compact&theme=radical&hide_border=true&langs_count=8" />

<img src="https://streak-stats.demolab.com?user=hassanq2003&theme=radical&hide_border=true" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=hassanq2003&theme=redical&hide_border=true&area=true" width="100%" />

</div>

## 🏆 Achievements Unlocked

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=hassanq2003&theme=radical&no-frame=true&no-bg=true&margin-w=6&row=1" />

</div>


## 🐍 Snake Eats My Contributions

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hassanq2003/hassanq2003/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/hassanq2003/hassanq2003/output/github-snake.svg" alt="Snake eating contributions" />
</picture>
</div>

<img src="assets/pacman-divider.svg" width="100%" alt=""/>

<div align="center">

<img src="assets/game-over.svg" width="100%" alt="Game over? Insert coin to continue"/>

⭐ Thanks for playing! Check out a quest above, and feel free to reach out.

</div>

