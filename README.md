# Vue Calculator App

A modern calculator built with Vue 3 and Vite.

## Features

- 🧮 Full calculator functionality
- 🎨 Modern dark theme design
- 📱 Responsive layout
- ⚡ Fast Vue 3 performance
- 🚀 Vite build system

## Tech Stack

- **Vue 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **CSS Grid** - Modern layout system
- **Netlify** - Deployment platform

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
cd vue-calculator
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build

```bash
npm run build
```

### Preview Build

```bash
npm run preview
```

## Project Structure

```
vue-calculator/
├── src/
│   ├── components/
│   │   └── Calculator.vue    # Calculator component
│   ├── App.vue               # Main app component
│   ├── main.js               # App entry point
│   └── style.css             # Global styles
├── index.html                 # HTML entry point
├── vite.config.js            # Vite configuration
├── netlify.toml              # Netlify deployment config
└── package.json              # Dependencies
```

## Deployment

This project is configured for Netlify deployment:

1. Connect your GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy!

## Calculator Features

- **Basic Operations**: +, -, ×, ÷
- **Clear Functions**: AC (All Clear), C (Clear)
- **Decimal Support**: . for decimal numbers
- **Error Handling**: Graceful error display
- **Input Validation**: Prevents invalid expressions

## Styling

- **Dark Theme**: Modern dark calculator design
- **Responsive**: Works on all screen sizes
- **Hover Effects**: Interactive button animations
- **CSS Grid**: Clean, organized layout
