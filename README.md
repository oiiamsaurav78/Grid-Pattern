🎮 Pattern Grid - React + Vite

A gaming-inspired, responsive neon grid built with React + Vite.
Create colorful animated patterns with interactive controls for rows and columns.

🚀 Live Demo

Check out the live demo: https://game-selection-page-mwla.vercel.app/

✨ Features

Responsive, centered grid layout

Neon-style cells: green, blue, red

Animated red zigzag pattern

Interactive controls for rows and columns

Modern gaming-inspired UI with hover effects

Works seamlessly on desktop and mobile

📂 Project Structure
pattern-grid/
├─ src/
│  ├─ App.jsx          # Main React component
│  ├─ index.css        # Neon, responsive, gaming styles
│  └─ pattern.js       # Grid pattern generation
├─ public/             # Static assets (images if any)
├─ index.html
├─ package.json
└─ vite.config.js

💻 Tech Stack

React - Frontend UI library

Vite - Lightning-fast build tool with HMR

CSS - Custom neon and responsive styling

Google Fonts: Orbitron - Futuristic gaming font

⚡ Getting Started
1. Clone the repository
git clone https://github.com/yourusername/pattern-grid.git
cd pattern-grid

2. Install dependencies
npm install

3. Run the development server
npm run dev


Open http://localhost:5173


4. Build for production
npm run build


Preview production build:

npm run preview

🎨 Customization

Modify colors in index.css:

.cell.green { ... }
.cell.blue  { ... }
.cell.red   { ... }


Adjust grid animation speed in App.jsx (currently 300ms per tick)

Change default rows and columns via useState in App.jsx









Follow instructions to deploy
