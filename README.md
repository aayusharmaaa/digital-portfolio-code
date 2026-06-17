# Next.js AI Portfolio (Code-Only)

Clean public codebase for an interactive AI-powered portfolio built with Next.js.

This repository is intentionally sanitized:
- no `.env.local`
- no real API keys
- no personal files (resume/media dumps)

## Features

- Animated portfolio homepage
- AI chat endpoint with fallback behavior
- Voice synthesis endpoint
- Speech transcription endpoint
- 3D/ASCII avatar components
- Project, experience, and achievements sections

## Tech Stack

- Next.js 14
- React 18 + TypeScript
- Tailwind CSS
- Framer Motion
- Optional integrations: Gemini, ElevenLabs, Supabase, OpenAI

## Getting Started

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment Variables

Use `.env.example` as a template. All values are placeholders.

Required keys depend on which features you enable:
- chat
- voice cloning/synthesis
- embeddings/vector search
- transcription

## Scripts

```bash
npm run dev
npm run build
npm run start
```

## Project Structure

```text
app/            # App Router pages + API routes
components/     # UI and avatar components
lib/            # shared utilities (audio, rag, reveal, etc.)
public/         # minimal public assets
```

## Notes

- This repo is meant as a reusable code reference/template.
- Replace placeholder text, branding, and links with your own before publishing your live version.
