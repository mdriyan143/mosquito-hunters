# Mosquito Hunters 🦟

**Mosquito Hunters** is an interactive browser-based arcade game where players aim and shoot mosquitoes using a simple hold-and-release mechanic. Challenge yourself to achieve the highest score and compete with other players through the global leaderboard.

## 🌐 Live Demo

[Play Mosquito Hunters](https://sleepless-mdriyan.vercel.app/)

## ✨ Features

- **Interactive Gameplay:** Hold the screen to aim and release to shoot.
- **Real-Time Scoring:** Earn points for every successful mosquito hit.
- **Global Leaderboard:** Compete with other players and view the top 50 rankings.
- **Personal Ranking:** Check your position on the global leaderboard.
- **Best Score Tracking:** Only your highest-scoring run is saved.
- **Sound Effects:** Enjoy immersive mosquito buzzing and shooting sounds.
- **Pause & Resume:** Pause the game anytime using the pause button, `Esc`, or `P`.
- **Responsive Design:** Play on desktop and mobile devices.
- **Automatic Pause:** The game pauses when you switch browser tabs.

## 🛠️ Technologies Used

- Next.js
- React
- JavaScript
- HTML5 Canvas
- Tailwind CSS
- MongoDB
- Next.js API Routes
- Vercel

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account (optional, required for global rankings)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/mdriyan143/mosquito-hunters.git
   ```

2. Navigate to the project directory:

   ```bash
   cd mosquito-hunters
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env.local` file in the project root and add your MongoDB connection string:

   ```env
   MONGODB_URI=your_mongodb_connection_string
   MONGODB_DB=hitmachar
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🏆 Global Leaderboard

The leaderboard allows players to compete based on their highest scores.

- Players can enter their names before starting a game.
- Name registration is optional.
- Scores are automatically submitted when a game is paused or the browser tab becomes hidden.
- Rankings are based on total kills, with faster completion times breaking ties.
- Each player is identified by a unique anonymous ID stored in the browser.

**Note:** The game can be played without MongoDB, but database connectivity is required for global rankings.

## 📂 Project Structure

```text
mosquito-hunters/
├── app/
│   └── api/
├── components/
├── lib/
├── public/
│   ├── img/
│   └── sounds/
├── .gitignore
├── next.config.js
├── package.json
└── README.md
```

## ☁️ Deployment

[Live Application](https://sleepless-mdriyan.vercel.app/)

## 👨‍💻 Developer

**Md Riyan Biswas**

- GitHub: [@mdriyan143](https://github.com/mdriyan143)
- Project Repository: [Mosquito Hunters](https://github.com/mdriyan143/mosquito-hunters)

---

If you enjoy the game, consider giving the repository a ⭐ on GitHub!
