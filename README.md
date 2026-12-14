# CoupleQuest

A trivia game for two people on one phone. You take turns answering, a right answer scores a point, and the first to 10 wins.

**Play it:** [couple-smart-game.vercel.app](https://couple-smart-game.vercel.app)

![CoupleQuest home screen](docs/screenshot.png)

## How it plays

1. Both players type their names.
2. Each turn shows one question with four answers. The player whose turn it is picks one.
3. A right answer adds a point. The turn passes either way.
4. First to 10 points wins, and the win screen throws confetti.

No question repeats until all of them have been asked. There are 35 questions in three groups: couples and relationships (12), general knowledge (11) and quirky facts (12). They live in `src/lib/questions.ts`, so adding your own takes one object each.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Framer Motion for the transitions, canvas-confetti for the win screen. No backend and no accounts: the whole game state sits in the page.

## Run it locally

```bash
pnpm install
pnpm dev
```

Then open http://localhost:3000.

## Files

| Path | What it holds |
|---|---|
| `src/app/page.tsx` | Game state and the turn logic |
| `src/components/` | Home, player setup, game and win screens |
| `src/lib/questions.ts` | The question bank |
| `src/lib/game-types.ts` | Types for questions, players and game state |
