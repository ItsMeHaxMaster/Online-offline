# Online-Offline Detector

A simple React application that detects and displays the browser's online/offline status using the `navigator.onLine` API.

## Features

- Real-time browser connectivity status detection
- Minimal and clean UI
- Built with React 19 and Vite

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:

```bash
git clone https://github.com/ItsMeHaxMaster/Online-offline.git
cd Online-offline
```

2. Install dependencies:

```bash
npm install
```

### Running the Application

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (or another port if 5173 is in use).

### Building for Production

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Tech Stack

- **React** 19.2.0 - UI library
- **Vite** 7.2.4 - Build tool and dev server
- **ESLint** - Code linting

## How It Works

The application uses the browser's built-in `navigator.onLine` property to determine the current network connectivity status. This property returns `true` when the browser is online and `false` when offline.

## License

This project is private and not licensed for public use.
