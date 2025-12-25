# electron template

An Electron app built with React, TypeScript, and Vite.

## Tech Stack

*   **Runtime:** [Electron](https://www.electronjs.org/)
*   **Frontend:** [React](https://reactjs.org/)
*   **Language:** [TypeScript](https://www.typescriptlang.org/)
*   **Bundler:** [Vite](https://vitejs.dev/) & [Electron Vite](https://electron-vite.org/)
*   **Styling:** [Tailwind CSS](https://tailwindcss.com/)
*   **Package Manager:** [Bun](https://bun.sh/)

## Project Structure

*   `src/main`: Main process code
*   `src/preload`: Preload scripts
*   `src/renderer`: Renderer process (React app)

## Getting Started

### Prerequisites

*   Install [Bun](https://bun.sh/)
*   Install [Node.js](https://nodejs.org/) (for Electron)

### Installation

```bash
bun install
```

### Development

To start the development server:

```bash
bun run dev
```

## Building

To build the application for production:

```bash
bun run build
```

### Platform Specific Builds

*   **Windows:** `bun run build:win`
*   **macOS:** `bun run build:mac`
*   **Linux:** `bun run build:linux`

## Scripts

*   `format`: Format code with Prettier
*   `lint`: Lint code with ESLint
*   `typecheck`: Run TypeScript type checking
*   `start`: Preview the built application