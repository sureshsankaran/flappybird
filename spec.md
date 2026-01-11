# Flappybird - Technical Specification

## Overview

Flappy Bird is a browser-based 2D arcade game where players control a bird navigating through a series of pipes. The game features a pixel art retro aesthetic with chiptune music, delivering a nostalgic gaming experience. Built with a vibe-coding approach, focusing on creative exploration and enjoyment rather than strict timelines. The game includes unique twists on the classic formula with imaginative features, global leaderboards via Supabase, and unlockable content.

## Goals & Success Metrics

### Primary Goals
- Create an engaging web-based Flappy Bird clone with pixel art retro visuals
- Implement authentic chiptune audio experience
- Deliver global leaderboards powered by Supabase
- Support both mobile and desktop browsers seamlessly

### Success Metrics
- Page load time < 3 seconds
- 60 FPS gameplay on modern browsers
- User engagement: Average session duration > 5 minutes
- Return rate: > 30% of players return within a week

## Target Users

### Primary Persona: Casual Gamer
- **Age**: 15-35
- **Behavior**: Plays during breaks, commutes, or leisure time
- **Needs**: Quick, satisfying gameplay sessions
- **Device**: Desktop browser, mobile browser

### Secondary Persona: Competitive Player
- **Behavior**: Aims for high scores, compares with friends
- **Needs**: Global leaderboards, achievements, bragging rights
- **Motivation**: Competition and mastery

## User Journey & Workflow

### First-Time User Flow
1. User lands on game page → sees retro pixel art title screen with chiptune intro music
2. User taps/clicks "Play" → brief tutorial overlay shows tap/click to flap
3. User plays first game → learns mechanics through gameplay
4. Game over → prompted to enter 3-character initials (arcade style)
5. Score submitted to global leaderboard → user sees their rank
6. User can retry immediately or view full leaderboard

### Returning User Flow
1. User lands on game page → recognizes saved initials from local storage
2. User can jump straight into gameplay or check leaderboard
3. After game → score compared against personal best and global rankings
4. Unlock notifications appear when new content is earned

### Core Gameplay Loop
1. **Start**: Bird appears at center-left of screen
2. **Input**: Tap/click causes bird to flap upward
3. **Physics**: Gravity constantly pulls bird downward
4. **Obstacles**: Pipes scroll from right to left with gaps to navigate
5. **Scoring**: +1 point for each pipe pair successfully passed
6. **Death**: Collision with pipe, ground, or ceiling ends game
7. **Repeat**: Quick restart to try again

## Core Features

### 1. Core Gameplay Mechanics
- Bird character that responds to tap/click input with immediate visual feedback
- Gravity-based physics (acceleration: 0.5px/frame, terminal velocity: 10px/frame)
- Procedurally generated pipe obstacles with randomized gap positions
- Gap size: 120px (adjustable for difficulty)
- Pipe spawn interval: every 1.5 seconds
- Score system based on pipes passed
- Game over on collision with pipes or ground/ceiling

### 2. Visual Style - Pixel Art Retro
- **Resolution**: 288x512 base resolution, scaled to fit screen
- **Color Palette**: Limited 16-32 color palette per theme
- **Pixel Density**: 8x8 or 16x16 pixel sprites
- **Animation**: Frame-by-frame sprite animations (4-8 frames per animation)
- **Effects**: Pixel-perfect rendering, optional CRT scanline filter
- **Backgrounds**: Parallax scrolling with 2-3 layers
- **UI Elements**: Bitmap fonts matching retro aesthetic

### 3. Audio - Chiptune Music & SFX
- **Background Music**: 
  - Looping chiptune tracks (30-60 seconds each)
  - Different tracks per themed world
  - 8-bit synthesized sound using Web Audio API
- **Sound Effects**:
  - Flap sound (short blip)
  - Score increment (ascending arpeggio)
  - Collision/death (descending tone + noise)
  - Menu navigation (click/beep)
  - Achievement unlock (celebratory jingle)
- **Audio Controls**: Mute toggle, separate music/SFX volume sliders

### 4. Creative Twists (Imaginative Enhancements)
- **Multiple Bird Characters**: Unlockable birds with unique pixel art appearances
- **Power-ups**: Shield (one-hit protection), Slow-motion, Magnet (score multiplier)
- **Themed Worlds**: Different visual themes (day, night, underwater, space)
- **Dynamic Difficulty**: Pipes adjust based on player performance

### 5. Global Leaderboards (Supabase)
- **Single Global Leaderboard**: All-time high scores across all players
- **Display**: Top 100 scores visible
- **Entry Format**: 3-character initials + score + timestamp
- **Anti-cheat**: Server-side score validation
- **Real-time Updates**: Scores appear immediately after submission
- **Player Rank**: Show current player's position even if outside top 100

### 6. Unlockable Content
- New bird characters (unlocked at score milestones: 10, 25, 50, 100)
- Visual themes/skins (unlocked through cumulative play)
- Special power-ups

## User Actions & Operations

### Primary Actions
| Action | Input (Desktop) | Input (Mobile) | Result |
|--------|-----------------|----------------|--------|
| Flap | Click, Spacebar, Up Arrow | Tap anywhere | Bird moves upward |
| Pause | Escape, P key | Pause button | Game pauses |
| Resume | Escape, P key, Click Resume | Tap Resume | Game continues |
| Restart | R key, Click Retry | Tap Retry | New game starts |
| Submit Score | Enter after typing initials | Tap Submit | Score saved to leaderboard |

### Menu Actions
| Action | Description |
|--------|-------------|
| Start Game | Begin new gameplay session |
| View Leaderboard | Display global top 100 scores |
| Select Character | Choose from unlocked bird characters |
| Toggle Audio | Mute/unmute music and sound effects |
| Adjust Volume | Separate sliders for music and SFX |

### Leaderboard Actions
| Action | Description |
|--------|-------------|
| View Top Scores | See global top 100 players |
| Find My Rank | Highlight current player's position |
| Refresh | Fetch latest scores from server |

## User Interface

### Screens

1. **Main Menu**
   - Pixel art logo with animation
   - Play button (prominent, centered)
   - Leaderboard button
   - Settings button (audio controls)
   - Character select carousel
   - Chiptune music playing

2. **Game Screen**
   - Bird and pipes in pixel art style
   - Current score display (top center, large bitmap font)
   - Pause button (top corner, unobtrusive)
   - Parallax scrolling background

3. **Pause Overlay**
   - Semi-transparent overlay
   - Resume button
   - Restart button
   - Quit to menu button
   - Music continues (muted or quieter)

4. **Game Over Screen**
   - Final score (large display)
   - Personal best comparison (NEW! indicator if beaten)
   - 3-character initial input (arcade style)
   - Submit to leaderboard button
   - Retry button
   - Global rank display
   - Share button
   - Return to menu

5. **Leaderboard Screen**
   - Top 100 scores in scrollable list
   - Rank, Initials, Score, Date columns
   - Current player highlighted if on list
   - "Your Rank: #X" if outside top 100
   - Refresh button
   - Back to menu

## Technical Architecture

### Tech Stack
- **Frontend**: TypeScript, Phaser 3 (game engine)
- **Backend**: Supabase (PostgreSQL database, REST API, real-time subscriptions)
- **Audio**: Web Audio API for chiptune synthesis, Howler.js for sound management
- **Hosting**: Vercel or Netlify (static hosting with edge functions)
- **Build**: Vite for bundling and development

### Key Components
```
src/
├── main.ts                 # Entry point
├── game/
│   ├── Game.ts            # Main game class
│   ├── scenes/
│   │   ├── BootScene.ts   # Asset loading
│   │   ├── MenuScene.ts   # Main menu
│   │   ├── PlayScene.ts   # Core gameplay
│   │   ├── GameOverScene.ts
│   │   └── LeaderboardScene.ts
│   ├── entities/
│   │   ├── Bird.ts        # Player character
│   │   ├── Pipe.ts        # Obstacle
│   │   └── PowerUp.ts     # Collectibles
│   ├── systems/
│   │   ├── Physics.ts     # Gravity, collision
│   │   ├── Scoring.ts     # Score management
│   │   └── Difficulty.ts  # Dynamic difficulty
│   └── managers/
│       ├── AudioManager.ts    # Chiptune & SFX
│       ├── AssetManager.ts    # Sprite loading
│       └── StateManager.ts    # Game state
├── services/
│   ├── supabase.ts        # Supabase client
│   └── leaderboard.ts     # Leaderboard API
├── ui/
│   ├── components/        # UI elements
│   └── styles/            # Pixel-perfect styling
└── assets/
    ├── sprites/           # Pixel art spritesheets
    ├── audio/             # Chiptune tracks & SFX
    └── fonts/             # Bitmap fonts
```

### Supabase Integration
- **Authentication**: Anonymous sessions for score submission
- **Database**: PostgreSQL for leaderboard storage
- **API**: Auto-generated REST endpoints
- **Real-time**: Optional live leaderboard updates
- **Security**: Row Level Security (RLS) policies

## Data Models

### Supabase Tables

#### scores
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PRIMARY KEY, DEFAULT uuid_generate_v4() | Unique identifier |
| initials | varchar(3) | NOT NULL | Player's 3-character name |
| score | integer | NOT NULL, CHECK (score >= 0) | Points earned |
| created_at | timestamptz | DEFAULT now() | When score was achieved |
| device_id | varchar(64) | | Hashed device identifier for rate limiting |

#### Indexes
- `idx_scores_score_desc` on (score DESC) for leaderboard queries
- `idx_scores_created_at` on (created_at) for time-based queries

### Local Storage Schema

#### Player Progress
```typescript
interface LocalPlayerData {
  initials: string;           // Last used initials
  highScore: number;          // Personal best
  unlockedBirds: string[];    // Bird IDs unlocked
  unlockedThemes: string[];   // Theme IDs unlocked
  totalGames: number;         // Games played
  totalScore: number;         // Cumulative score
  settings: {
    musicVolume: number;      // 0-1
    sfxVolume: number;        // 0-1
    selectedBird: string;     // Current bird ID
    selectedTheme: string;    // Current theme ID
  };
}
```

### Score Validation Rules
- Score must be positive integer
- Maximum reasonable score: 9999 (prevents obvious cheating)
- Rate limit: Maximum 10 submissions per minute per device
- Initials: Exactly 3 alphanumeric characters

## Non-Functional Requirements

### Performance
- 60 FPS on Chrome, Firefox, Safari, Edge (desktop and mobile)
- Initial load < 3 seconds on 3G connection
- Game assets < 2MB total (compressed)
- < 50ms input latency
- Leaderboard fetch < 500ms

### Platform Support

#### Desktop Browsers
| Browser | Minimum Version | Features |
|---------|-----------------|----------|
| Chrome | 90+ | Full support |
| Firefox | 88+ | Full support |
| Safari | 14+ | Full support |
| Edge | 90+ | Full support |

#### Mobile Browsers
| Browser | Minimum Version | Features |
|---------|-----------------|----------|
| Chrome Mobile | 90+ | Touch, responsive |
| Safari iOS | 14+ | Touch, responsive |
| Firefox Mobile | 88+ | Touch, responsive |
| Samsung Internet | 14+ | Touch, responsive |

### Responsive Design
- **Mobile Portrait**: 288x512 viewport, scaled to fit
- **Mobile Landscape**: Letterboxed or adjusted layout
- **Tablet**: Scaled with touch controls
- **Desktop**: Centered game canvas, max 576x1024
- **Touch Targets**: Minimum 44x44px for all interactive elements

### Input Support
| Platform | Primary Input | Secondary Input |
|----------|---------------|-----------------|
| Desktop | Mouse click | Spacebar, Up Arrow |
| Mobile | Touch tap | N/A |
| Tablet | Touch tap | N/A |

### Security
- Anonymous Supabase auth for score submission
- Rate limiting: 10 submissions/minute/device
- Server-side score validation
- RLS policies to prevent unauthorized data access
- No sensitive user data stored

## Error Handling & Edge Cases

### Network Errors
| Scenario | Handling |
|----------|----------|
| Offline during gameplay | Game continues normally, scores cached locally |
| Offline score submission | Queue score, retry when online, notify user |
| Leaderboard fetch fails | Show cached data with "offline" indicator, retry button |
| Supabase timeout | 3 retry attempts with exponential backoff |

### Gameplay Edge Cases
| Scenario | Handling |
|----------|----------|
| Browser tab loses focus | Auto-pause game |
| Browser resize mid-game | Pause and rescale canvas |
| Rapid tap spam | Input throttling (max 10 inputs/second) |
| Device rotation | Pause, adjust layout, resume option |

### Score Validation
| Check | Action |
|-------|--------|
| Score > 9999 | Reject submission |
| Score < 0 | Reject submission |
| Invalid initials | Prompt re-entry |
| Duplicate rapid submissions | Ignore duplicates within 1 second |

### Asset Loading
| Scenario | Handling |
|----------|----------|
| Image load failure | Retry 3x, then use placeholder sprite |
| Audio load failure | Continue without sound, show muted icon |
| Font load failure | Fall back to system monospace font |

## Future Considerations

- Multiplayer mode (race or competitive)
- Daily challenges with unique modifiers
- Social sharing features
- Mobile app versions (PWA)
- Seasonal events and limited-time content
- Friend leaderboards (requires auth upgrade)
- Replay system for top scores