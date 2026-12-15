# Vibe Card

**Live app:** [vibe-mu-silk.vercel.app](https://vibe-mu-silk.vercel.app)

**Show the world your mood.** Vibe Card is a small web app for making a shareable card that captures how you are feeling right now. Add your photo, pick a mood and a style, watch the card update as you go, and download it as an image to share.

## What it does

- **Landing page** that explains the idea and invites you to make a card.
- **Card creator** with a live preview: upload a photo, choose a mood, and style the card.
- **Download as an image** so the card can be posted anywhere.
- **Saved cards** stored in a Supabase database.

## Built with

- [Next.js 16](https://nextjs.org) and React 19, written in TypeScript
- Tailwind CSS 4 and Lucide icons
- html-to-image for exporting cards
- [Supabase](https://supabase.com) for storing cards
- Deployed on [Vercel](https://vercel.com)

## Run it locally

You need Node.js 20 or newer.

```bash
git clone https://github.com/iamnikhil7/vibe-card.git
cd vibe-card
npm install
cp .env.example .env.local
```

Fill in your Supabase project URL and anon key in `.env.local`, and run the SQL in `supabase/migrations/` in your Supabase SQL editor. Then start the app:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The landing page and card preview work without Supabase; saving cards needs it.

## Deploy

Import the repository into Vercel, add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` as environment variables, and deploy.

## Background

Vibe Card started as an experiment inside a design-tools repository and now lives in its own repository.
