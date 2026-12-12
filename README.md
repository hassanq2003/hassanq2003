<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi,%20I'm%20Hassan%20👋&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Software%20Engineering%20%40%20FAST-NUCES%20Islamabad&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/hassanq2003">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=AI+%26+RAG+Systems+Builder+🤖;Multiplayer+App+Developer+🃏;Unity+%26+Browser+Game+Dev+🎮;Always+building+something+new+🚀" alt="Typing SVG" />
</a>

<p>
  <img src="https://komarev.com/ghpvc/?username=hassanq2003&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />
  <img src="https://img.shields.io/github/followers/hassanq2003?label=Followers&style=flat&color=36BCF7" alt="followers" />
</p>

I build AI systems, multiplayer apps, and games: RAG chatbots, a real-time card game, browser games and Unity titles.

</div>

---

## 🙋 About me

- 👀 I'm interested in game development
- 🌱 I'm currently learning Unity
- 💞️ I'm looking to collaborate on game development projects
- 📫 How to reach me: Instagram
- ⚡ Fun fact: I love to play football and cricket

---

## 🛠️ Skills

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly%20(x86)-654FF0?logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

**AI / ML**
![RAG](https://img.shields.io/badge/RAG-retrieval--augmented%20generation-6E40C9)
![FAISS](https://img.shields.io/badge/FAISS-0467DF)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?logo=huggingface&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Whisper](https://img.shields.io/badge/faster--whisper-412991)
![OpenAI API](https://img.shields.io/badge/OpenAI%20%2F%20OpenRouter%20%2F%20Groq-412991?logo=openai&logoColor=white)

**Web, mobile & backend**
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![React](https://img.shields.io/badge/React%20%2B%20Vite-646CFF?logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black)

**Game development**
![Unity](https://img.shields.io/badge/Unity-000000?logo=unity&logoColor=white)
![HTML5 Canvas](https://img.shields.io/badge/Browser%20games-HTML5%20%2B%20JS-E34F26)

**Tools**
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)

---

## 🚀 Projects

### 🤖 AI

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

---

### 🃏 Apps

#### [Rang](https://github.com/hassanq2003/rang)
A real-time 4-player trump card game for **Android, iOS and the web**: two teams, a secret trump suit and 13 rounds.
- **Online rooms** with 4-digit codes over a hosted Socket.io server, plus local Wi-Fi play and an offline mode against AI
- **Cheat-proof server:** it validates every move and sends each player only their own hand
- Auto-reconnect, with a bot that plays for anyone who drops out until they rejoin
- **Firebase** email sign-in, and every finished game saved to Firestore with win stats
- Animated dealing and card throws, synthesized sound effects, and 26 passing tests

`TypeScript` `React Native` `Expo` `Socket.io` `Firebase` `Render`

---

### 🎮 Games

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

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=hassanq2003&show_icons=true&theme=tokyonight&hide_border=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hassanq2003&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

<img src="https://streak-stats.demolab.com?user=hassanq2003&theme=tokyonight&hide_border=true" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=hassanq2003&theme=tokyo-night&hide_border=true&area=true" width="100%" />

<img src="https://github-profile-trophy.vercel.app/?username=hassanq2003&theme=tokyonight&no-frame=true&no-bg=true&margin-w=6&row=1" />

</div>

---

<div align="center">

⭐ Thanks for visiting! Check out a project above, and feel free to reach out.

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%"/>
