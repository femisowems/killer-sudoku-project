# Killer Sudoku

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-18.x-blue)
![Vite](https://img.shields.io/badge/Vite-4.x-purple)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20DB-3ecf8e)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38b2ac)

A modern, responsive implementation of Killer Sudoku built with React, Tailwind CSS, and Supabase. Experience the classic puzzle game with a polished UI, smart helpers, real-time validation, and cloud-synced player profiles.

**▶ Play it live:** [killer-sudoku-project.vercel.app](https://killer-sudoku-project.vercel.app)

<p align="center">
  <img src="./public/assets/demo.webp" width="100%" alt="Killer Sudoku Gameplay Demo">
</p>

## Features

### 🧩 Core Gameplay
- **Classic Killer Sudoku Rules**: Fill the grid so that every row, column, and 3x3 box contains digits 1-9. Dashed "cages" must sum to the specified target number without repeating digits.
- **True Procedural Generation**:
    - **Dynamic Cages**: Every game generates a unique cage layout. You'll never play the same grid twice.
    - **Difficulty Scaling**: From quick "Easy" puzzles to complex "Expert" challenges.

### 👤 User Experience
- **User Accounts**: Sign up or log in to create a persistent player profile.
- **Cloud Sync**: Your game statistics and history are synced across all your devices.
- **Rich Statistics**:
    - **Detailed breakdown**: Track games started, wins, win rate, best times, and average times for each difficulty level.
    - **Visualizations**: Beautiful dashboard to view your progress.
- **Themes**: Choose from curated color themes like Platinum, Seashell, or Onyx.

### 🛠 Tools & Helpers
- **Smart Notes**: Toggle notes mode to track candidates. Includes optional "Smart Auto-Remove".
- **Cage Combinations**: View valid number combinations for any selected cage to help deduce the solution.
- **Real-time Validation**: Instantly highlights conflicts in rows, columns, boxes, or cages.

### 💻 Modern Tech
- **Responsive Design**: Optimized for desktop, tablet, and mobile.
- **PWA Support**: Installable as a native-like app on your device.
- **Smooth Animations**: Powered by Framer Motion for a premium feel.

## Tech Stack

- **Frontend**: React 18 (Vite 4)
- **Styling**: Tailwind CSS 3
- **Backend/Auth**: Supabase (`@supabase/supabase-js`) — accounts and cloud-synced statistics
- **State Management**: React Context + Hooks
- **Animations**: Framer Motion
- **Visualization**: Recharts
- **Celebrations**: canvas-confetti
- **PWA**: vite-plugin-pwa
- **Tests**: Vitest + Testing Library (run `npm test`); CI also runs ESLint and the production build

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/femisowems/killer-sudoku-project.git
   cd killer-sudoku-project
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Setup:**
   Copy `.env.example` to `.env` and fill in your own Supabase project URL
   and public anon/publishable key (Supabase Dashboard → Settings → API):
   ```bash
   cp .env.example .env
   ```
   `.env` is git-ignored — never commit it, and never use a Supabase
   service-role or secret key in this client-side app.

4. **Start the development server:**
   ```bash
   npm run dev
   ```

## Key Components

- `Board` (`src/components/game/Board.jsx`): The core grid component handling rendering and interactions.
- `UserProfileModal` (`src/components/ui/UserProfileModal.jsx`): Handles interaction with user profiles, authentication, and stats display.
- `GameContext` / `GameProvider` (`src/context/`): Centralized state management for the game board, timer, and difficulty.
- `AuthContext` (`src/context/AuthContext.jsx`): Manages user authentication state and Supabase session.
- Puzzle logic (`src/logic/`): Procedural generation, cage layout, solving, and validation, with Vitest tests alongside.

## One family, two games

Two takes on the 9×9 grid, one calm design language. Killer Sudoku and
classic Sudoku are companion games by **StarterDev** — same care for a fair
puzzle, different twists:

- **Killer Sudoku** (this repo) — the caged cousin: no givens, just dashed
  cages whose digits must sum to the clue without repeating, plus accounts
  and cloud-synced stats. [Play live](https://killer-sudoku-project.vercel.app)
- **Sudoku** — the classic, sharpened: fresh unique-solution puzzles,
  three-strike pressure, smart notes, and shareable seed links, no account
  needed. [github.com/femisowems/sudoku-game](https://github.com/femisowems/sudoku-game)

## Contributing & support

- [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md)
- [Support](SUPPORT.md) · [Security](SECURITY.md) · [Accessibility](ACCESSIBILITY.md)

## License

[MIT](LICENSE) © 2026 Femi Sowemimo

---

Developed by StarterDev
