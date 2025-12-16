# AgentAI – Document QA with Web Search

Interactive React app that lets you upload PDFs, ask questions, and get two answers: one grounded in your document (RAG) and one enriched by live web search via MCP + SerpAPI.

## Features
- Upload PDFs and run retrieval-augmented answers with LangChain + OpenAI.
- Parallel web-search answer path using SerpAPI through an MCP server.
- Chat mode with speech-to-text input and text-to-speech playback.
- Clean Ant Design UI with split responses (document vs. online).

## Prerequisites
- Node.js 18+ and npm.
- OpenAI API key.
- SerpAPI API key.

## Setup
```bash
# Install root (React) deps
npm install

# Install server deps
cd server && npm install
```

Create `server/.env`:
```
OPENAI_API_KEY=your_openai_key
SERPAPI_KEY=your_serpapi_key
```

## Run
```bash
# Run frontend (http://localhost:3000)
npm start

# Run backend
cd server && npm start

# Or run both together from repo root
npm run dev
```

## Usage
1) Start backend then frontend.  
2) Upload a PDF via the dropzone.  
3) Ask a question in the input box (or enable Chat Mode to use voice).  
4) See two answers: RAG (document) and MCP (web search).

## API quick reference
- `POST /upload` — multipart form field `file`; stores PDF server-side.  
- `GET /chat?question=...` — returns `{ ragAnswer, mcpAnswer }`.

## Project structure (top level)
- `src/` — React UI (`PdfUploader`, `ChatComponent`, `RenderQA`).
- `server/` — Express API, LangChain RAG, MCP search server.
- `public/` — CRA static assets.

## Notes
- Default RAG file path falls back to `./uploads/hbs-lean-startup.pdf` if no upload has occurred.
- Voice features require microphone permissions in the browser.

## Scripts (root)
- `npm start` — start React dev server.
- `npm run server` — start Express/MCP backend (via `server/`).
- `npm run dev` — run frontend and backend concurrently.
- `npm run build` — production build of the React app.
