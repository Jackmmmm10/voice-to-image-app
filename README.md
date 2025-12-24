# Voice to Image Web Application

## Overview
This application converts a short voice message into a high-quality AI-generated image.

## Workflow
1. Record voice
2. Transcribe audio (Whisper)
3. Expand prompt using LLM
4. Generate image (Flux / Stable Diffusion)
5. Display all intermediate steps

## Tech Stack
- Backend: Node.js + Express
- Frontend: Next.js
- Models: Whisper, GPT-4, Flux/SD

## Setup

### Backend
```bash
cd backend
npm install
npm start
