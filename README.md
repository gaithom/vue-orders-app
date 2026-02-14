# Vue Orders App

A Vue.js application with Tailwind CSS for managing orders.

## Project Structure

```
vue-orders-app/
├── public/                 # Static assets
├── src/
│   ├── assets/            # CSS and other assets
│   │   └── main.css       # Tailwind CSS imports
│   ├── components/        # Vue components
│   ├── router/            # Vue Router configuration
│   │   └── index.js       # Router setup
│   ├── views/             # Page components
│   │   └── Orders.vue     # Orders page
│   ├── App.vue            # Root component
│   └── main.js            # Application entry point
├── index.html             # HTML entry point
├── package.json           # Dependencies and scripts
├── vite.config.js         # Vite configuration
├── tailwind.config.js     # Tailwind CSS configuration
└── postcss.config.js      # PostCSS configuration
```

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Features

- Vue 3 with Composition API
- Vue Router for navigation
- Tailwind CSS for styling
- Responsive design
- Orders management interface

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
