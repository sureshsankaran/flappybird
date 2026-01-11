# Flappybird - Technical Specification

## Overview
Browser-based 2D arcade game where players control a bird navigating through procedurally generated pipe obstacles. Features authentic pixel art retro aesthetic with chiptune music. Supports both mobile and desktop browsers with global leaderboards powered by Supabase.

## MVP Features

### Core Gameplay (Must-Have)
- **Tap/Click to Flap**: Single input control - tap on mobile, click or spacebar on desktop
- **Simple Physics**: Gravity pulls bird down, flap gives upward velocity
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
- **Global Leaderboards**: Top 100 players displayed, powered by Supabase

### Platform Support
- **Desktop**: Chrome, Firefox, Safari, Edge (latest versions)
- **Mobile**: iOS Safari, Android Chrome with touch controls

## Technical Stack
- **Frontend**: HTML5 Canvas or WebGL
- **Audio**: Web Audio API for chiptune sounds
- **Backend**: Supabase for leaderboards and user data
- **Hosting**: Static site deployment (Vercel/Netlify)

## Game Constants
| Parameter | Value |
|-----------|-------|
| Gravity | 1200 px/s² |
| Flap Velocity | -400 px/s |
| Pipe Gap | 150px |
| Pipe Spacing | 300px |
| Color Palette | Max 32 colors |

## Success Metrics
- Playable game loop with consistent 60fps
- Functional leaderboard with score submission
- Mobile and desktop browser compatibility