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
- **Personal Best Tracking**: Local storage for offline high score
- **Global Leaderboards**: Top 100 players displayed, updated in real-time

### Platform Support
- **Desktop**: Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Mobile**: iOS Safari 14+, Chrome for Android 90+
- **Responsive Design**: Scales to viewport, maintains 9:16 aspect ratio

## Technical Stack

### Frontend
- **Language**: TypeScript 5.x (strict mode)
- **Game Engine**: Phaser 3.80+
- **Build Tool**: Vite
- **Asset Pipeline**: TexturePacker for sprite sheets, Aseprite export format

### Backend & Services
- **Database/Auth**: Supabase
  - PostgreSQL for leaderboard data
  - Anonymous authentication for score submission
  - Row Level Security (RLS) enabled
- **Hosting**: Vercel or Netlify (static deployment)
- **CDN**: Included via hosting provider

## Data Models

### Supabase Schema

```sql
-- Players table (anonymous users)
CREATE TABLE players (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  display_name VARCHAR(20) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Scores table
CREATE TABLE scores (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  player_id UUID REFERENCES players(id) ON DELETE CASCADE,
  score INTEGER NOT NULL CHECK (score >= 0),
  bird_skin VARCHAR(50) DEFAULT 'default',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for leaderboard queries
CREATE INDEX idx_scores_score_desc ON scores(score DESC);
CREATE INDEX idx_scores_created_at ON scores(created_at DESC);
```

### Local Storage Schema
```typescript
interface LocalGameData {
  personalBest: number;
  unlockedBirds: string[];
  soundEnabled: boolean;
  musicEnabled: boolean;
  lastPlayedAt: string; // ISO timestamp
}
```

## Non-Functional Requirements

### Performance
- **Target Frame Rate**: 60 FPS on mid-range devices (2020+ smartphones, any modern desktop)
- **Initial Load Time**: < 3 seconds on 4G connection
- **Asset Budget**: Total game assets < 2MB (compressed)
- **Memory Usage**: < 100MB RAM during gameplay
- **Input Latency**: < 16ms response time for tap/click

### Security
- **Score Validation**: Server-side validation of submitted scores
  - Maximum plausible score per session: 999
  - Rate limiting: max 1 score submission per 10 seconds per client
  - Session duration sanity check (score/time ratio validation)
- **Input Sanitization**: Display names sanitized, max 20 characters, alphanumeric + limited symbols
- **RLS Policies**: Users can only insert their own scores, read all scores
- **No Sensitive Data**: No personal information collected beyond display name

### Data Privacy
- **Anonymous Play**: No account required, anonymous Supabase auth tokens
- **Minimal Data Collection**: Only display name and score stored
- **GDPR Considerations**: No cookies for tracking, no third-party analytics
- **Data Retention**: Scores retained indefinitely for leaderboard integrity

### Offline Functionality
- **Global Leaderboard Only**: No offline mode for leaderboards
- **Offline Gameplay**: Game playable offline after initial load (PWA caching)
- **Score Sync**: Offline scores stored locally, synced when connection restored
- **Service Worker**: Cache game assets for offline play capability

### Accessibility
- **High Contrast Mode**: Optional high contrast bird/pipe colors
- **Screen Reader**: Game over screen announces final score
- **Reduced Motion**: Option to disable parallax effects

### Browser Compatibility
| Browser | Minimum Version |
|---------|-----------------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |
| Mobile Safari | 14+ |
| Chrome Android | 90+ |

## Acceptance Criteria

1. Bird responds to input within 1 frame (16ms)
2. Game maintains 60 FPS with 10+ pipes on screen
3. Leaderboard loads within 500ms
4. Score submission succeeds within 1 second
5. Game loads and is playable within 3 seconds on 4G
6. All unlockable birds persist across sessions
7. Collision detection has zero false positives/negatives
8. Audio plays without latency on first interaction