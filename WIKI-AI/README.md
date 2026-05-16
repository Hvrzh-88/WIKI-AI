# WIKI-AI

AI-powered personalized Wikipedia learning platform.

WikiAI transforms Wikipedia into an interactive study experience with persona-based explanations, AI chat, quizzes, bookmarks, notes, analytics, and educational media recommendations.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Local Setup](#local-setup)
- [Environment Variables](#environment-variables)
- [Running Locally](#running-locally)
- [Testing](#testing)
- [GitHub Actions CI](#github-actions-ci)
- [Notes](#notes)

## Overview

This repo contains two main applications:

- `wikiai-backend/`: Express + TypeScript API, AI services, RAG pipeline, authentication, analytics, quizzes, and content retrieval.
- `wikiai-frontend/`: Vite + React + TypeScript web client with onboarding, chat, topic reader, and profile screens.

## Features

- Wikipedia search, summaries, and full topic pages
- Persona-aware explanations for different learner types
- AI chat powered by retrieved Wikipedia content
- Quiz generation and study note support
- Bookmarks, search history, and learning analytics
- YouTube learning recommendation support
- RAG pipeline with chunked article embeddings for grounded responses

## Tech Stack

### Frontend

- React 19
- Vite
- TypeScript
- React Router
- Axios
- Zustand

### Backend

- Node.js
- Express
- TypeScript
- MongoDB + Mongoose
- Redis
- JWT authentication
- OpenAI / Ollama / Groq integration
- YouTube Data API

## Repository Structure

- `wikiai-backend/`
  - API routes, middleware, models, services, and AI logic
- `wikiai-frontend/`
  - Web application, screens, components, hooks, and services
- `README.md`
  - Project documentation and setup instructions

## Prerequisites

- Node.js 20+
- npm
- MongoDB
- Redis
- Optional: Ollama or OpenAI access for AI features
- Optional: YouTube API key for video recommendations

## Local Setup

### Backend

```bash
cd wikiai-backend
cp .env.example .env
npm install
npm run dev
```

### Frontend

```bash
cd wikiai-frontend
npm install
npm run dev
```

## Environment Variables

Create `wikiai-backend/.env` using `wikiai-backend/.env.example` and update the values for your local setup.

Example values:

```env
PORT=3000
API_VERSION=v1
JWT_SECRET=your-long-secret
MONGODB_URI=mongodb://localhost:27017/wikiai_db
REDIS_URL=redis://localhost:6380
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_CHAT_MODEL=qwen2.5:3b
OLLAMA_EMBEDDING_MODEL=qwen2.5:3b
YOUTUBE_API_KEY=your-youtube-api-key
ALLOWED_ORIGINS=http://localhost:8081
```

## Running Locally

1. Start the backend.
2. Start the frontend.
3. Open the frontend URL shown by Vite.

Example:

```bash
# Terminal 1
cd wikiai-backend
npm run dev

# Terminal 2
cd wikiai-frontend
npm run dev
```

## Testing

### Backend

```bash
cd wikiai-backend
npm test
```

### Frontend

```bash
cd wikiai-frontend
npm run build
```

## GitHub Actions CI

A GitHub Actions workflow is included to build the backend and frontend on push and pull request.

## Notes

- Do not commit `.env` or other local secret files.
- Ignore `node_modules/`, build output, and runtime logs.
- Keep the backend and frontend folders as the main source directories.
