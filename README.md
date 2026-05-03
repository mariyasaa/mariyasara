# Marketing Site with AI Assistant

An interactive marketing site featuring an AI-powered product assistant. Built with TanStack Start and deployed on Netlify.

## Tech Stack

- **Framework**: TanStack Start (React 19, TanStack Router v1)
- **Build**: Vite 7
- **Styling**: Tailwind CSS 4
- **UI Components**: Radix UI + custom components
- **AI**: TanStack AI with multi-provider support (Anthropic, OpenAI, Gemini, Ollama)
- **Language**: TypeScript 5.7 (strict mode)
- **Deployment**: Netlify

## Features

- Product catalog with detail pages
- AI chat assistant for product recommendations
- Responsive design with mobile navigation

## Getting Started

### Prerequisites

- Node.js v22+
- An AI provider API key (see Environment Variables)

### Environment Variables

Set one of the following in a `.env` file:

```
ANTHROPIC_API_KEY=your_key
OPENAI_API_KEY=your_key
GEMINI_API_KEY=your_key
OLLAMA_BASE_URL=http://localhost:11434
```

### Install & Run

```bash
npm install
npm run dev
```

The dev server starts at `http://localhost:3000` (or `http://localhost:8888` via Netlify CLI).

### Build

```bash
npm run build
```

## Project Structure

```
src/
├── components/     # UI components (Header, AI assistant, product cards)
├── data/           # Product catalog data
├── lib/            # Hooks and AI tool definitions
├── routes/         # File-based routes (TanStack Router)
├── store/          # Zustand global state
└── styles.css      # Global styles and Tailwind config
```
