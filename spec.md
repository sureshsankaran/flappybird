# Based on the spec provided in your message, here's the updated specification with the new answers integrated:

# Flappybird - Technical Specification

## Overview
Browser-based 2D arcade game where players control a bird navigating through procedurally generated pipe obstacles. Features authentic pixel art retro aesthetic with chiptune music. Supports both mobile and desktop browsers with global leaderboards powered by Supabase.

## Features

### Core Gameplay
- **Tap/Click to Flap**: Single input control - tap on mobile, click or spacebar on desktop
- **Gravity Physics**: Constant downward acceleration (gravity: 1200 px/s²), flap provides upward impulse (velocity: -400 px/s)
- **Procedural Pipe Generation**: Pipes spawn at random heights with consistent gap size (150px), horizontal spacing (300px)
- **Collision Detection**: Pixel-perfect collision with pipes and ground/ceiling boundaries
- **Score System**: +1 point per pipe pair successfully passed

### Visual & Audio
- **Pixel Art Graphics**: 16x16 or 32x32 sprite resolution, limited color palette (max 32 colors)
- **Animation**: Bird wing flap animation (3 frames), pipe and background parallax scrolling
- **Chiptune Audio**: 8-bit style sound effects (flap, score, collision, game over) and background music loop
- **Retro UI**: Pixelated fonts, CRT-style optional filter

### Progression System
- **Unlockable Birds**: 5+ bird character skins earned through score milestones
- **Global Leaderboards**: Top 100 players displayed, updated in real-time via Supabase

### Platform Support
- **Desktop**: Chrome, Firefox, Safari, Edge
- **Mobile**: iOS Safari, Android Chrome with touch input

## Technical Stack
- **Engine**: Vanilla JavaScript with HTML5 Canvas
- **Backend**: Supabase (authentication, leaderboards, real-time subscriptions)
- **Audio**: Web Audio API for chiptune synthesis
- **Assets**: Pixel art sprites, chiptune audio files

## Constraints
- **Art Style**: Pixel art only (16x16 or 32x32 sprites, max 32 color palette)
- **Audio**: Chiptune/8-bit audio exclusively
- **Database**: Supabase for all backend services

## Analytics & Monitoring
- **Player Analytics**: Session duration, games played, score distribution
- **Technical Monitoring**: Error tracking, performance metrics, load times

## Success Metrics
- **Global Leaderboard Engagement**: Active leaderboard participation, returning players
- **Player Retention**: Daily/weekly active users competing for high scores
- **Leaderboard Distribution**: Score spread across top 100 players

## Architecture
```
┌─────────────┐     ┌─────────────┐
│   Browser   │────▶│  Supabase   │
│  (Canvas)   │◀────│  Backend    │
└─────────────┘     └─────────────┘
      │                    │
      ▼                    ▼
 Local Storage      Leaderboards
 (offline cache)    (real-time)
```

## Data Model
```
users: { id, username, created_at }
scores: { id, user_id, score, created_at }
unlocks: { user_id, bird_skin, unlocked_at }
```