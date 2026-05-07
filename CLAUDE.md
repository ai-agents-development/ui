# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

React-based UI that integrates with an AI-powered backend. This is the frontend layer of a larger AI agents system located at the parent directory (`../`).

## Commands

> Update this section once the project is scaffolded. Typical commands for a Vite + React setup:

```bash
npm install          # install dependencies
npm run dev          # start dev server (usually http://localhost:5173)
npm run build        # production build
npm run lint         # run ESLint
npm run test         # run tests
npm run test -- --run src/path/to/file.test.tsx  # run a single test file
```

## Architecture

> This section should be updated as the project grows. Key things to document here:
> - How the app communicates with the AI backend (REST vs WebSocket vs SSE)
> - State management approach (Zustand, Redux, React Context, etc.)
> - Auth/session handling
> - Key data flows (e.g., user sends prompt → streaming response → rendered output)

## Backend Integration

The AI backend lives in the parent directory. API base URL is typically configured via environment variable (e.g., `VITE_API_URL` in `.env`). See `.env.example` for required variables.
