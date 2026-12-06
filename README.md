# 🐍 Venom-Sprint 2.1

### Slither. Survive. Dominate.

![Venom-Sprint Game Preview](./assets/images/Neon Venom Sprint Arcade Splash.png)

### Gameplay Preview

![Venom-Sprint Gameplay](./assets/screenshots/venom-sprint-gameplay-thumbnail.png)

**Venom-Sprint 2.1** is a modern, arcade-inspired Snake game built entirely with **vanilla JavaScript, HTML5, and CSS3**.

Featuring a neon-inspired interface, responsive game board, dynamic difficulty, and interactive player controls, Venom-Sprint brings a fresh visual experience to the classic Snake game.

Venom-Sprint 2.1 is a portfolio-ready browser game showcasing modular JavaScript architecture, HTML5 Canvas rendering, responsive design, accessibility improvements, arcade audio, customizable visual settings, a global leaderboard, and automated regression testing.

## 🎮 Live Demo

Play Venom-Sprint 2.1 directly in your browser:

**[Play Venom-Sprint 2.1](https://venomsprint.com/)**

No installation required. Supports desktop and mobile devices.

**[View Source Code](https://github.com/Geniozx/Venom-Sprint)**

---

## 🎮 Features

### ✨ Venom-Sprint 2.0 Arcade Enhancements

Phase 5 introduces a polished arcade experience with enhanced visuals, sound effects, customizable settings, and improved result screens.

#### Visual Enhancements

- Neon green snake with a directional head and rounded body segments.
- Glowing purple food with a soft radial halo.
- Refined Canvas rendering and arcade-inspired visual effects.
- Custom neon arcade splash artwork.
- Responsive gameplay presentation across desktop and mobile devices.

#### Arcade Audio

- Sound effects for starting, pausing, and resuming gameplay.
- Food collection feedback.
- Distinct Game Over and Victory sounds.
- Dedicated Sound On/Off control.
- Sound preferences saved using browser local storage.

#### Customizable Settings

- Settings modal accessible from the main controls.
- Show Grid option to enable or disable the game-board grid.
- Visual Effects option to enable or disable snake and food glow effects.
- Settings saved automatically using browser local storage.
- Preferences restored when the page reloads.
- Keyboard-accessible settings with focus management and Escape key support.

#### Enhanced Result Screens

- Dedicated Game Over and Victory overlays.
- Final score displayed prominently.
- Neon arcade styling and animations.
- Play Again functionality.
- Keyboard focus management for result interactions.

### 🐍 Classic Snake Gameplay

- Control the snake using the arrow keys.
- Collect food to increase your score.
- Grow longer each time food is collected.
- Avoid collisions with walls and the snake's body.
- Experience progressively faster gameplay as your score increases.

### ⚡ Dynamic Difficulty

- The game begins at a manageable speed.
- Movement speed increases as food is collected.
- The speed increase introduces progressively greater challenges.

### 🏆 Scoring System

Venom-Sprint 2.0 features a movement-based scoring system that rewards both survival and food collection.

- **+1 point** for every successful movement.
- **+10 bonus points** for collecting food.
- Collecting food awards **11 points total** for that movement.
- No points are awarded for movements that result in a collision.
- Real-time score tracking throughout gameplay.
- High-score tracking using browser local storage.
- High scores persist between browser sessions.

High scores are stored using the `venomSprint_v2_highScore` local storage key.

### 🎛️ Interactive Game Controls

Venom-Sprint supports both desktop keyboard controls and touchscreen gameplay.

- **Desktop:** Use the arrow keys to move the snake.
- **Space Bar:** Start, pause, or resume gameplay.
- **Mobile:** Use the on-screen directional controls to move the snake.
- **Mobile Start:** Tap the "Tap Here to Start" button to begin gameplay.
- **Restart:** Begin a new game.
- **Pause / Resume:** Temporarily stop or continue gameplay.
- **End:** Stop the current game.
- **Help:** Open an instructional modal explaining gameplay and controls.
- **Settings:** Open the settings modal to customize grid visibility and visual effects.
- **Sound On / Off:** Toggle arcade sound effects without interrupting gameplay.

Directional input includes reverse-direction protection and movement-tick locking to prevent invalid or excessively rapid direction changes.

On mobile devices, the six primary action controls are arranged in two rows of three buttons for improved accessibility and usability.

### 🎨 Neon Arcade Interface

Venom-Sprint 2.0 introduces a redesigned visual experience featuring:

- Dark arcade-inspired backgrounds.
- Neon green and purple accent colors.
- Glowing game-board borders.
- Redesigned scoreboard.
- Modern interactive buttons.
- Styled instructional modal.
- Updated Venom-Sprint branding.

### 🔒 Direction Locking

- Prevents multiple direction changes within a single movement tick.
- Blocks immediate reverse-direction movement.
- Accepts valid direction changes when the direction lock is released.
- Helps prevent accidental self-collisions caused by rapid keyboard input.

### 🏆 Full-Board Victory

- Detects when the snake occupies every available grid cell.
- Recognizes when no additional food can be generated.
- Ends gameplay with a dedicated Victory overlay.
- Provides a Play Again button to start a new game.

### 🎯 Gameplay Feedback

- Displays the current gameplay status: Ready, Playing, Paused, Game Over, or Victory.
- Uses a dedicated Game Over overlay instead of a browser alert.
- Provides distinct Game Over and Victory messages.
- Keeps gameplay status synchronized with game events.

### 📱 Responsive Design

Venom-Sprint 2.0 includes a responsive gameplay interface optimized for desktop and mobile devices.

- Responsive game board that adapts to available viewport dimensions.
- Compact mobile header and gameplay layout.
- Dedicated mobile directional controls.
- Two-row mobile D-pad with comfortable touchscreen targets.
- Mobile action controls arranged in two rows of three buttons for improved usability.
- Responsive scoreboard and gameplay status indicators.
- Viewport-aware game board sizing.
- Mobile start button integrated into the game board.
- Reduced unnecessary vertical spacing and scrolling.
- Verified responsive layouts at 360 × 640, 390 × 844, and 430 × 932 viewport dimensions.

### ♿ Accessibility Improvements

Venom-Sprint includes accessibility features designed to improve keyboard navigation, screen-reader compatibility, and touchscreen usability.

- Semantic HTML structure and explicit button types.
- Descriptive Canvas labeling and fallback text.
- Visible keyboard focus indicators.
- Keyboard-accessible gameplay controls.
- Accessible Help modal with dialog semantics.
- Automatic focus management when opening and closing the Help modal.
- Keyboard focus containment while the Help modal is open.
- Escape key support for closing the Help modal.
- Accessible labels for mobile directional controls.
- ARIA status announcements configured using `role="status"` and `aria-live="polite"`.
- Accessible Game Over and Victory dialog markup.
- Support for reduced-motion preferences.
- Touchscreen controls designed to prevent accidental page scrolling during directional input.

Keyboard interaction, accessibility attributes, and mobile usability have been manually verified. Full screen-reader announcement testing remains a future enhancement.

---

## 🕹️ How to Play

1. Open Venom-Sprint in your browser.
2. Press **Space** to begin playing.
3. Use the arrow keys to control the snake.
4. Collect food to earn points and grow longer.
5. Avoid colliding with the walls or your own body.
6. Survive as long as possible and attempt to beat your high score.

### Keyboard Controls

| Key | Action |
|---|---|
| ↑ | Move up |
| ↓ | Move down |
| ← | Move left |
| → | Move right |
| Space | Start the game |
| Space (during gameplay) | Pause the game |
| Space (while paused) | Resume the game |

Holding Space does not repeatedly toggle the pause state.

The game can also be started or restarted using the **Restart** button.

### Mobile Controls

Venom-Sprint supports touchscreen gameplay on mobile devices.

1. Open Venom-Sprint in a mobile browser.
2. Tap **Tap Here to Start** to begin gameplay.
3. Use the on-screen directional buttons to control the snake.
4. Collect food to increase your score.
5. Avoid collisions with walls and your snake's body.
6. Use the Restart, Pause, End, and Help buttons as needed.

#### Mobile Directional Controls

| Button | Action |
|---|---|
| ▲ | Move up |
| ▼ | Move down |
| ◀ | Move left |
| ▶ | Move right |

The mobile directional controls share the same movement validation and direction-locking behavior as desktop keyboard controls.

The mobile interface automatically adjusts the game board and controls to fit different viewport sizes.

### Interface Controls

| Button | Action |
|---|---|
| Restart | Start a new game |
| Pause / Resume | Pause or resume gameplay |
| End | End the current game |
| Help | Display gameplay instructions |

---

## 🛠️ Technology Stack

Venom-Sprint is intentionally built without JavaScript frameworks.

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and game canvas |
| CSS3 | Styling, animations, and responsive layouts |
| JavaScript (ES Modules) | Modular gameplay logic and user interactions |
| Canvas API | Rendering the snake, food, grid, and visual effects |
| Web Audio API | Generating arcade sound effects |
| Local Storage API | Persisting high scores, audio preferences, and visual settings |
| Node.js Test Runner | Automated gameplay and control regression tests |
| Git | Version control |
| GitHub | Source code hosting and GitHub Pages deployment |

---

## 📁 Project Structure

```text
Venom-Sprint/
│
├── assets/
│   ├── images/
│   │   └── Neon Venom Sprint Arcade Splash.png
│   └── screenshots/
│       └── venom-sprint-gameplay-thumbnail.png
│
├── css/
│   └── style.css
│
├── js/
│   ├── app.js
│   ├── audio.js
│   ├── config.js
│   ├── controls.js
│   ├── food.js
│   ├── game.js
│   ├── main.js
│   ├── renderer.js
│   ├── settings.js
│   ├── snake.js
│   └── storage.js
│
├── tests/
│   ├── controls.test.js
│   ├── food.test.js
│   ├── game.test.js
│   └── snake.test.js
│
├── index.html
├── package.json
└── README.md
```

### JavaScript Architecture

Venom-Sprint 2.0 uses native JavaScript ES modules to separate application responsibilities and improve maintainability.

| Module | Responsibility |
|---|---|
| `main.js` | Application entry point |
| `app.js` | Coordinates gameplay events, audio, settings, and browser interface updates |
| `audio.js` | Generates arcade sound effects using the Web Audio API and manages sound preferences |
| `config.js` | Centralizes grid dimensions and speed configuration |
| `controls.js` | Manages keyboard input, game buttons, and modal interactions |
| `food.js` | Generates food in unoccupied grid cells |
| `game.js` | Manages game state, scoring, timers, and lifecycle |
| `renderer.js` | Renders the snake, food, grid, and visual effects using HTML5 Canvas |
| `settings.js` | Manages persistent visual preferences, including grid visibility and effects |
| `snake.js` | Handles snake initialization, movement, growth, and collision detection |
| `storage.js` | Manages persistent high-score storage |

### Architecture Overview

```text
index.html
    │
    ▼
  main.js
    │
    ▼
  app.js
    │
    ├── controls.js
    │
    ├── audio.js
    │
    ├── settings.js
    │
    ├── game.js
    │     ├── snake.js
    │     ├── food.js
    │     └── config.js
    │
    ├── renderer.js
    │
    └── storage.js
```

The application coordinator connects user input, gameplay logic, rendering, and persistent storage.

The game engine communicates gameplay events through callbacks, allowing rendering and interface updates to remain separate from core game rules.

### Directory Overview

**`assets/images/`**
Contains the neon arcade splash artwork and game branding assets.

**`assets/screenshots/`**
Contains the active gameplay screenshot used for the README and developer portfolio.

**`css/`**
Contains the arcade design system, responsive layouts, animations, and component styling.

**`js/`**
Contains the modular JavaScript application, including gameplay logic, Canvas rendering, audio, settings, and browser interactions.

**`tests/`**
Contains automated regression tests for gameplay, snake movement, food generation, and controls.

**`index.html`**
Provides the main application structure, game canvas, controls, Help modal, and Settings modal.

**`package.json`**
Defines project metadata and the automated test command.

**`README.md`**
Documents the project's features, architecture, setup instructions, testing, and development roadmap.

---

## 🚀 Getting Started

### Prerequisites

You need:

- A modern web browser.
- Python 3 or another local HTTP server.
- Git, if you want to clone the repository.
- A code editor such as Visual Studio Code (optional).
- Node.js 20 or later (only required for automated testing).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Geniozx/Venom-Sprint.git
```

**2. Navigate into the project**

```bash
cd Venom-Sprint
```

**3. Start a local development server**

Using Python 3:

```bash
python3 -m http.server 5500 --bind 0.0.0.0
```

**4. Open the application**

Visit:

`http://localhost:5500`

**5. Start playing**

Press **Space** or click **Restart** to begin.

### Development Notes

Venom-Sprint uses native JavaScript ES modules.

The application should be served over HTTP rather than opened directly using the `file://` protocol.

No npm installation, JavaScript framework, or build process is required to play the game.

### Automated Testing

Venom-Sprint includes a permanent automated regression test suite built with Node.js and its native test runner.

No third-party testing libraries are required.

To run the tests, navigate to the project directory and execute:

```bash
npm test
```

The test command executes all test files inside the `tests/` directory.

The regression suite covers:

- Snake movement, growth, and collision detection.
- Food generation and full-board detection.
- Scoring and victory conditions.
- Game state resets and lifecycle management.
- Pause/resume functionality and timer behavior.
- Direction locking and keyboard input validation.
- Speed acceleration and minimum delay enforcement.

**Latest verification (Phase 5):** 32 automated tests passed with zero failures.

Phase 5 final quality assurance also confirmed:

- **32/32 automated regression tests passed.**
- **7/7 JavaScript syntax checks passed.**
- **60/60 manual QA checks passed**, covering gameplay, arcade audio, customizable settings, mobile responsiveness, and splash artwork.

These results were verified before preparing the Venom-Sprint 2.0 release.

The automated suite covers core gameplay and keyboard input behavior. Mobile touchscreen interactions and modal accessibility were additionally verified through manual browser and physical-device testing.

Node.js is required for automated testing but is not required to run the game in a browser.

---

## 🎨 Design System

Venom-Sprint 2.0 uses a centralized CSS design system.

### Primary Colors

| Color | Hex | Purpose |
|---|---|---|
| Dark Background | `#080b12` | Primary background |
| Surface | `#141a26` | UI containers |
| Neon Green | `#39ff88` | Primary accent |
| Neon Purple | `#a855f7` | Secondary accent |
| Neon Red | `#ff4d6d` | Danger actions |
| Primary Text | `#f1f5f9` | Main typography |
| Secondary Text | `#94a3b8` | Supporting typography |

The stylesheet also defines reusable variables for borders, glow effects, border radii, and transitions.

---

## 🗺️ Development Roadmap

### ✅ Phase 1 — Project Foundation & Arcade UI

**Status: Complete**

- Reorganized project directories.
- Introduced the Venom-Sprint 2.0 branding.
- Created a centralized CSS design system.
- Modernized the HTML structure.
- Redesigned the game board.
- Redesigned the scoreboard.
- Redesigned the control buttons.
- Redesigned the Help modal.
- Implemented viewport-responsive sizing.
- Improved narrow-screen layouts.
- Added initial accessibility enhancements.
- Verified existing gameplay functionality.

### ✅ Phase 2 — JavaScript Architecture

**Status: Complete**

Refactored Venom-Sprint into a modular JavaScript application using native ES modules.

#### Architecture Improvements

- Introduced nine dedicated JavaScript modules.
- Established `main.js` as the application entry point.
- Centralized game configuration.
- Centralized gameplay state and lifecycle management.
- Separated snake movement and collision detection.
- Isolated food generation.
- Separated Canvas rendering from gameplay logic.
- Centralized keyboard and button controls.
- Extracted persistent high-score management.
- Introduced callback-based communication between gameplay logic and the application interface.

#### Gameplay Improvements

- Implemented movement-based scoring.
- Added a 10-point food collection bonus.
- Prevented food from spawning inside the snake.
- Improved timer management to prevent duplicate intervals.
- Implemented Space Bar start, pause, and resume controls.
- Prevented repeated Space Bar events from rapidly toggling pause.
- Fixed Restart behavior before the initial game starts.
- Synchronized the Pause/Resume button with gameplay state.
- Improved game-over lifecycle cleanup.
- Preserved high scores between browser sessions.

#### Testing and Verification

- Completed module-by-module functionality testing.
- Verified gameplay state transitions.
- Verified scoring and collision behavior.
- Verified timer creation and cleanup.
- Verified pause/resume behavior.
- Verified module loading through browser DevTools.
- Completed 20 final gameplay regression checks.
- Verified responsive layout and browser console behavior.

**Result:** Phase 2 established a maintainable foundation for future gameplay enhancements without introducing JavaScript frameworks.

### ✅ Phase 3 — Gameplay Improvements

**Status: Complete**

Phase 3 focused on strengthening gameplay reliability, improving player feedback, and introducing permanent automated regression testing.

The improvements build upon the modular JavaScript architecture established during Phase 2.

#### Direction Locking

- Implemented direction locking to prevent multiple direction changes within a single movement tick.
- Prevented rapid keyboard input from bypassing reverse-direction protection.
- Automatically releases the direction lock after each movement tick.
- Preserved valid directional input when the game is active and the direction lock is released.
- Verified direction locking and reverse-direction protection through automated regression tests.

#### Movement and Collision Reliability

- Verified movement in all four directions.
- Strengthened testing around wall and self-collisions.
- Confirmed that the snake grows correctly when food is consumed.
- Verified that unsuccessful movements do not award points.
- Preserved the movement-based scoring system introduced during Phase 2.

#### Full-Board Victory

- Implemented victory detection when the snake occupies every available grid cell.
- Updated food generation to return `null` when no unoccupied cells remain.
- Integrated victory detection into the game engine.
- Added a dedicated victory callback to the gameplay lifecycle.
- Verified full-board victory through automated regression testing.

#### Game Over and Victory Interface

- Replaced browser-alert game-over feedback with a dedicated result overlay.
- Introduced distinct Game Over and Victory messages.
- Added a Play Again action to restart gameplay.
- Integrated result overlays with the existing game lifecycle.
- Verified overlay behavior through manual browser testing.

#### Gameplay Status Indicators

- Introduced visible gameplay status indicators.
- Added support for Ready, Playing, Paused, Game Over, and Victory states.
- Synchronized status indicators with gameplay events.
- Improved player feedback during game transitions.
- Verified status behavior through manual browser testing.

#### Permanent Automated Regression Testing

Introduced a permanent automated test suite using Node.js and its built-in test runner.

The suite covers:

- Snake initialization and directional movement.
- Snake growth and collision detection.
- Food generation and full-board detection.
- Movement scoring and food collection bonuses.
- Collision scoring protection.
- Full-board victory detection.
- Game state initialization and reset behavior.
- Speed restoration and acceleration limits.
- Pause and resume functionality.
- Inactive game protection.
- Game-over lifecycle cleanup.
- Timer startup and shutdown.
- Paused gameplay protection.
- Direction locking and keyboard input validation.

The project includes a dedicated `tests/` directory and an npm test command.

Run the automated regression suite with:

```bash
npm test
```

**Final Phase 3 regression results:**

```text
Tests: 31
Passed: 31
Failed: 0
```

#### Phase 3 Verification

- Completed manual browser verification of the Game Over and Victory result overlay.
- Completed manual browser verification of gameplay status indicators.
- Verified core gameplay functionality through automated regression testing.
- Confirmed that all 31 permanent regression tests pass.

**Result:** Phase 3 improved gameplay reliability, introduced clearer player feedback, and established a permanent automated testing foundation for future development.

### ✅ Phase 4 — Accessibility & Mobile Controls

**Status: Complete**

Phase 4 focused on improving accessibility, introducing touchscreen gameplay, and optimizing the mobile experience while preserving existing desktop functionality.

#### Help Modal Accessibility

- Added accessible dialog semantics to the Help modal.
- Implemented automatic keyboard focus management.
- Added keyboard focus containment within the modal.
- Added Escape key support for closing the modal.
- Restored focus to the Help button when the modal closes.
- Verified keyboard navigation using Tab and Shift + Tab.
- Confirmed visible keyboard focus indicators.

#### Mobile Directional Controls

- Introduced a dedicated mobile D-pad.
- Added Up, Down, Left, and Right directional buttons.
- Implemented shared direction validation for keyboard and mobile input.
- Preserved reverse-direction protection.
- Preserved movement-tick direction locking.
- Added descriptive accessibility labels to directional buttons.
- Prevented unwanted page scrolling during D-pad interaction.
- Verified directional gameplay on a physical mobile device.

#### Mobile Start Interaction

- Added a responsive mobile start instruction.
- Preserved the desktop Space Bar instruction.
- Introduced a dedicated "Tap Here to Start" button.
- Connected the mobile Start button to the existing gameplay lifecycle.
- Verified mobile game initialization and desktop keyboard compatibility.

#### Responsive Mobile Layout

- Reorganized the CSS stylesheet for improved maintainability.
- Consolidated mobile responsive rules.
- Reduced unnecessary mobile header spacing.
- Optimized the mobile D-pad into a compact two-row layout.
- Initially organized mobile action controls into a single row; later refined the layout to two rows of three buttons during Phase 5.
- Introduced viewport-aware mobile game board sizing.
- Eliminated vertical overflow at the tested 668px viewport height.
- Verified layouts at 360 × 640, 390 × 844, and 430 × 932.
- Confirmed that the game board and controls remain accessible.
- Verified Game Over overlay readability and Play Again functionality.

#### Accessibility Verification

- Verified Help modal keyboard navigation.
- Verified keyboard gameplay controls.
- Confirmed visible focus indicators.
- Verified accessible labels for mobile directional controls.
- Confirmed ARIA attributes for gameplay status updates.
- Verified accessible Help and result dialog markup.
- Completed physical mobile usability testing.

#### Regression Testing

Completed the permanent automated regression suite using Node.js.

**Final Phase 4 automated test results:**

```text
Tests: 31
Passed: 31
Failed: 0

```

### ✅ Phase 5 — Arcade Polish, Final QA & Deployment

**Status: Complete — Venom-Sprint 2.0 Released**

Phase 5 transforms Venom-Sprint into a polished, portfolio-ready arcade game with enhanced visuals, audio, customizable settings, and comprehensive quality assurance.

#### 5.1 — Gameplay Visual Polish ✅

- Introduced a neon arcade visual style.
- Enhanced the snake with directional eyes and rounded, glowing body segments.
- Redesigned food with a glowing circular appearance.
- Refined the game board and grid rendering.
- Added polished arcade splash artwork.

#### 5.2 — Arcade Sound Effects ✅

- Introduced sound effects using the Web Audio API.
- Added audio feedback for gameplay events, including food collection, game over, victory, and pause/resume.
- Added a dedicated sound toggle.
- Persisted sound preferences using local storage.

#### 5.3 — Result Screen Polish ✅

- Enhanced Game Over and Victory overlays.
- Improved score presentation and visual animations.
- Refined Play Again interactions.
- Improved keyboard focus management and accessibility.

#### 5.4 — Settings & Customization ✅

- Introduced a dedicated Settings modal.
- Added Show Grid and Visual Effects preferences.
- Persisted visual preferences using local storage.
- Implemented accessible modal keyboard navigation.
- Integrated settings into Canvas rendering.

#### 5.5 — Final QA & Testing ✅

- Passed all 32 automated regression tests.
- Passed all 7 JavaScript syntax checks.
- Completed 60 manual QA checks.
- Verified gameplay, audio, settings, mobile controls, and splash artwork.
- Removed temporary testing code.

#### 5.6 — Portfolio Preparation & Deployment ✅

- Completed production-readiness checks.
- Configured GitHub Pages deployment from `main` and `/(root)`.
- Prepared a dedicated gameplay screenshot for the README and portfolio.
- Completed final project documentation.
- Committed and pushed the Venom-Sprint 2.0 release to GitHub.
- Successfully deployed Venom-Sprint 2.0 to GitHub Pages.
- Verified that the live game loads and functions correctly.

**Live Demo:** [Play Venom-Sprint 2.0](https://geniozx.github.io/Venom-Sprint/)


**Release target:** Venom-Sprint 2.0 — portfolio-ready arcade game.

---

## Venom-Sprint 2.1 — Improvements & Enhancements ✅

Venom-Sprint 2.1 builds upon the completed 2.0 release, focusing on improved mobile compatibility, more responsive controls, balanced gameplay progression, and expanded competitive features.

### 2.1.1 — Cross-Platform Mobile Directional Controls ✅

- Replaced Unicode directional triangles with inline SVG graphics.
- Resolved inconsistent directional-arrow rendering on iPhone browsers.
- Preserved the existing neon arcade styling across devices.
- Maintained accessible labels and directional button attributes.
- Verified correct rendering of all four directional arrows on mobile devices.

### 2.1.2 — Mobile Input Responsiveness ✅

- Updated mobile directional controls to use `pointerdown` for immediate input handling.
- Preserved keyboard accessibility through the existing click fallback.
- Prevented duplicate direction handling from pointer-generated click events.
- Retained shared direction validation and movement-locking behavior.
- Verified mobile responsiveness during extended gameplay.
- Confirmed desktop keyboard controls continue functioning correctly.

### 2.1.3 — Gameplay Speed Balancing ✅

- Reduced the speed increment from 10ms to 3ms per food pickup.
- Preserved the initial movement interval of 200ms.
- Preserved the minimum movement interval of 50ms.
- Extended progression to maximum speed from 15 to 50 food pickups.
- Improved the difficulty curve by introducing more gradual acceleration.
- Manually tested and approved the updated speed progression.

### 2.1.4 — Global Leaderboard 🚧 In Progress

**Objective:** Introduce a persistent global leaderboard powered by a custom Node.js/Express API and PostgreSQL database while preserving the existing vanilla JavaScript frontend and GitHub Pages deployment.

#### Confirmed Leaderboard Requirements

- Players enter arcade nicknames without registering or signing in.
- Every valid submitted game run is stored in PostgreSQL.
- Individual runs are ranked independently.
- Duplicate nicknames are permitted, including multiple appearances in the Top 10.
- The public leaderboard displays the 10 highest-scoring runs.
- Score submissions are validated by the backend before persistence.
- The existing local high-score functionality remains available.

#### Phase 2.1.4B — Express Backend Foundation ✅ Complete

A separate Node.js backend has been initialized in the `server/` directory.

**Technology stack:**
- Node.js
- Express 5
- ES Modules
- Nodemon for development
- Native Node.js testing planned
- PostgreSQL integration planned

**Completed implementation:**
- Initialized the independent `venom-sprint-api` npm package.
- Installed Express and Nodemon.
- Configured `npm start` and `npm run dev`.
- Created `src/app.js` for Express application configuration.
- Created `src/server.js` as the HTTP server entry point.
- Enabled JSON request parsing.
- Implemented `GET /api/health`.
- Verified that the health endpoint returns HTTP 200 and valid JSON.
- Added `.gitignore` to exclude dependencies and environment secrets.
- Added `.env.example` for backend configuration.

**Verified health response:**

```json
{
  "status": "ok",
  "service": "venom-sprint-api",
  "version": "1.0.0"
}
```


#### Phase 2.1.4C — PostgreSQL Database Foundation ✅

Implemented and verified the PostgreSQL foundation for the
Venom Sprint global leaderboard.

**Database setup**
- PostgreSQL 17.6
- Database: `venom_sprint`
- Application role: `venom_sprint_user`
- Dedicated database ownership and authenticated access

**Leaderboard schema**
- Created `leaderboard_scores` table
- `id`: auto-generated BIGINT primary key
- `nickname`: VARCHAR(12), required
- `score`: INTEGER, required
- `created_at`: timestamp with time zone, defaults to NOW()
- Nicknames restricted to 3–12 letters, numbers, or underscores
- Scores must be nonnegative
- Duplicate nicknames are permitted

**Ranking**
- Highest score ranks first
- Earlier submission wins score ties
- Record ID provides deterministic final tie-breaking
- Added composite ranking index for efficient Top 10 queries

**Backend integration**
- Installed `pg` and `dotenv`
- Created reusable PostgreSQL connection pool
- Database credentials loaded from local environment variables
- Added `GET /api/health/db` endpoint
- Database errors return HTTP 503 without exposing credentials
- Saved schema in `server/src/db/migrations/001_create_leaderboard_scores.sql`

**Verification**
- PostgreSQL authentication: passed
- Table structure and constraints: passed
- Ranking index: passed
- Top 10 query: passed (empty table expected)
- Node.js database connection: passed
- `GET /api/health`: HTTP 200
- `GET /api/health/db`: HTTP 200


**Next:** Integrate the leaderboard API with the vanilla JavaScript frontend, then prepare the backend for deployment.

#### Phase 2.1.4D — Global Leaderboard API ✅ Complete

Implemented and tested the Express API for persistent global leaderboard rankings, individual game sessions, and validated score submissions.

**API endpoints**
- `GET /api/leaderboard` — Returns the 10 highest-scoring runs.
- `POST /api/runs` — Creates a game session with a unique UUID.
- `POST /api/scores` — Validates and submits a score for an active session.

**Leaderboard behavior**
- Scores are ranked highest first.
- Earlier submissions win score ties.
- Record IDs provide deterministic final tie-breaking.
- Duplicate nicknames and multiple entries from the same player are permitted.
- Individual completed runs are stored in PostgreSQL.

**Game session tracking**
- Added migration `002_create_game_runs.sql`.
- Created `game_runs` with UUID identifiers, start and expiration timestamps, completion timestamps, statuses, and linked score IDs.
- Sessions expire after 24 hours.
- Completed sessions must reference a saved leaderboard score.
- Database constraints enforce valid statuses and completion consistency.

**Score submission validation**
- Run IDs must use a valid UUID format.
- Nicknames must contain 3–12 letters, numbers, or underscores.
- Scores must be safe integers between 0 and 1,000,000.
- Nonexistent sessions return HTTP 404.
- Previously completed or abandoned sessions return HTTP 409.
- Expired sessions return HTTP 410.
- Scores exceeding the theoretical gameplay limit return HTTP 422.

**Transaction protection**
- Score submissions use PostgreSQL transactions.
- `SELECT ... FOR UPDATE` locks the game session during submission.
- A score is inserted and its session marked completed within the same transaction.
- Failed submissions are rolled back.
- Concurrent submissions cannot successfully complete the same session twice.

**Rate limiting**
- Game session creation: 20 requests per 15 minutes.
- Score submissions: 30 requests per 15 minutes.
- Excessive requests return HTTP 429.
- Standard rate-limit response headers are enabled.

**Gameplay plausibility**
- Added `src/utils/scorePlausibility.js`.
- Uses a theoretical minimum movement interval of 50ms.
- Allows up to 11 points per movement for a conservative upper bound.
- Includes a two-second timing tolerance.
- Rejects scores that exceed the calculated maximum for the elapsed session time.

This is a preliminary anti-abuse measure, not proof of legitimate gameplay. A modified client could still fabricate plausible scores or wait before submitting. Stronger verification, potentially including deterministic gameplay replay, remains under consideration before public release.

**Verification**
- Leaderboard ranking and duplicate nicknames: passed.
- Valid game session creation: HTTP 201.
- Valid score submission: HTTP 201.
- Invalid request validation: HTTP 400.
- Nonexistent game session: HTTP 404.
- Completed and abandoned session rejection: HTTP 409.
- Expired session rejection: HTTP 410.
- Impossible-score rejection: HTTP 422.
- Rate-limit enforcement: HTTP 429.
- Duplicate submission protection: passed.
- Concurrent submission protection: passed.
- Transaction rollback and database integrity: passed.
- Gameplay plausibility boundary tests: passed.
- JavaScript syntax checks: passed.
- Development test records removed from PostgreSQL.

**Next phase**
- Frontend leaderboard integration is documented in Phase 2.1.4E.
- Production deployment and security configuration remain outstanding.
- Stronger server-verifiable score validation remains under consideration.



#### Phase 2.1.4E — Frontend Global Leaderboard Integration ✅ Complete

Integrated the Global Top 10 leaderboard into the existing vanilla JavaScript frontend, connecting gameplay sessions, score submissions, and live rankings to the Express/PostgreSQL backend.

**Frontend API integration**
- Added `js/leaderboardApi.js` for centralized API communication.
- `createGameRun()` creates a unique backend session when gameplay begins.
- `submitGameScore()` submits completed runs with an arcade nickname.
- `fetchLeaderboard()` retrieves the Global Top 10 rankings.
- API errors are handled without crashing the game.
- Gameplay remains available in local-only mode if session creation fails.

**Score submission**
- Added an arcade nickname form to the Game Over and Victory screens.
- Nicknames must contain 3–12 letters, numbers, or underscores.
- Scores are submitted using the completed game's session UUID.
- The Submit Score button is disabled while a request is processing.
- Failed submissions display an error and allow retrying.
- Successful submissions hide the nickname form and display confirmation.
- The Global Top 10 opens automatically after successful submission.
- Existing local high-score functionality remains unchanged.

**Global Top 10 interface**
- Added a Global Top 10 button to the splash screen.
- The button disappears when gameplay begins.
- The button reappears while gameplay is paused and disappears when resumed.
- Added a dedicated leaderboard modal with neon arcade styling.
- Displays rank, arcade nickname, and score.
- Supports up to 10 ranked runs.
- Handles empty leaderboard responses and API errors.
- Fetches updated rankings whenever the leaderboard is opened.
- Closing the leaderboard during a paused game does not resume gameplay.
- The leaderboard can appear above the Game Over overlay after score submission.

**Accessibility and responsive design**
- Added keyboard-accessible leaderboard controls.
- Supports closing the leaderboard using Escape or the X button.
- Keeps keyboard focus inside the leaderboard dialog.
- Restores focus to the appropriate control when the dialog closes.
- Optimized leaderboard presentation for desktop and mobile.
- Adjusted mobile Start button sizing and positioning.
- Updated Help instructions while preserving the no-scroll game layout.

**Verification**
- Backend session creation during gameplay: passed.
- Successful score submission and PostgreSQL persistence: passed.
- Duplicate submission prevention: passed.
- Failed submission and retry handling: passed.
- Global Top 10 API retrieval: passed.
- Leaderboard ranking and table rendering: passed.
- Splash-screen leaderboard visibility: passed.
- Pause/resume leaderboard visibility: passed.
- Automatic leaderboard display after score submission: passed.
- Game Over and Play Again functionality: passed.
- Escape-to-close and keyboard focus handling: passed.
- Desktop and mobile responsiveness: passed.
- Help modal layout and no-scroll behavior: passed.
- Final frontend regression testing: passed.

**Remaining work**
- Deploy the Express/PostgreSQL backend to a production hosting provider.
- Configure the production API URL for the GitHub Pages frontend.
- Configure production CORS and environment variables.
- Verify the complete leaderboard workflow against the deployed backend.
- Evaluate stronger server-verifiable score validation before public release.




#### Phase 2.1.4F — Production Deployment & Integration ✅ Complete

Prepare the Global Top 10 leaderboard backend for production deployment using Render and Neon PostgreSQL while retaining GitHub Pages for the vanilla JavaScript frontend.

**Production hosting architecture**
- Frontend: GitHub Pages.
- Backend: Render free-tier Node.js/Express web service.
- Database: Neon free-tier PostgreSQL.
- The frontend and backend remain independently hosted.
- Production API communication will use HTTPS.

**Neon PostgreSQL configuration**
- Created the `venom-sprint` Neon database project.
- Configured the backend to use Neon's pooled PostgreSQL connection.
- Successfully verified database connectivity using `/api/health/db`.
- Executed the existing leaderboard and game-run migrations.
- Verified database tables, indexes, and foreign-key relationships.
- Tested session creation, score submission, and leaderboard retrieval against Neon.
- Confirmed successful frontend leaderboard integration with Neon.
- Removed temporary test records after verification.

**Render deployment preparation**
- Selected the `Geniozx/Venom-Sprint` GitHub repository.
- Configured the Render web service as `venom-sprint-api`.
- Branch: `main`.
- Root directory: `server`.
- Build command: `npm ci`.
- Start command: `npm start`.
- Instance type: Free.
- Configured `DATABASE_URL` using the Neon pooled connection string.
- Configured `NODE_ENV=production`.
- Successfully deployed the Express API to Render.
- Production API: https://venom-sprint-api.onrender.com
- Verified the production API health endpoint.
- Verified Render-to-Neon PostgreSQL connectivity.
- Updated PostgreSQL SSL configuration to use sslmode=verify-full while preserving required channel binding.
- Confirmed successful redeployment and database connectivity after the SSL update.

**Production CORS and reverse-proxy configuration**
- Preserved localhost access for frontend development.
- Added `http://127.0.0.1:5500` as an additional development origin.
- Added `https://geniozx.github.io` as the production frontend origin.
- Restricted CORS to the configured origins and supported request methods.
- Configured Express to trust one reverse-proxy hop.
- Preserved existing game-session and score-submission rate limiters.
- Production client-IP forwarding and rate-limiting behavior require verification after deployment.

**Local production-readiness verification**
- JavaScript syntax check: passed.
- Express server startup: passed.
- API health endpoint: passed.
- Authorized GitHub Pages origin CORS test: passed.
- Unauthorized origin CORS test: passed.
- Existing application routes and middleware preserved.

**Frontend production API configuration**
- Updated js/leaderboardApi.js to select the backend automatically based on the frontend hostname.
- Local development uses http://localhost:3000.
- GitHub Pages uses https://venom-sprint-api.onrender.com.
- Preserved the existing game-session, score-submission, and leaderboard API functions.
- Verified JavaScript syntax.
- Verified local frontend leaderboard requests return HTTP 200.
- Verified the production leaderboard endpoint returns valid JSON.
- Published GitHub Pages frontend successfully connected to the production Render API.
- Verified production leaderboard retrieval returns HTTP 200 and valid JSON.
- Verified production game-session creation returns HTTP 201 and a valid run UUID.
- Verified production score submission and Global Top 10 display through the live game.
- Removed production test records and confirmed the test entry disappeared from the live leaderboard.

**Production security verification**
- Verified production CORS permits the GitHub Pages origin.
- Verified production CORS does not grant access to the tested unauthorized origin.
- Confirmed game-session creation returns HTTP 201 with rate-limit headers.
- Reviewed Render logs; no express-rate-limit proxy warnings were observed.
- Verified the production dependency audit reports zero known vulnerabilities.
- Identified two moderate-severity findings in development dependencies.
- Confirmed Express 5.3.0 and express-rate-limit 8.7.1 configurations.
- Verified local Express proxy behavior with a simulated X-Forwarded-For chain.
- Reviewed Render's documented client-IP forwarding behavior.
- Confirmed production rate-limit headers include an opaque partition key.
- Verified the production score-submission limiter returns the configured 30-request limit within a 15-minute window.
- Confirmed intentionally invalid score submissions return HTTP 400 without reaching the score-insertion path.
- Compared production rate-limit partition keys across normal requests and requests containing client-supplied X-Forwarded-For headers.
- Confirmed consecutive normal requests shared a rate-limit partition and decremented the remaining-request counter.
- Confirmed a subsequent request with a different supplied X-Forwarded-For address retained the same partition and continued decrementing the counter.
- Observed an earlier unexplained partition-key change; the tests do not conclusively establish correct client-IP attribution or complete forwarded-header spoofing resistance.
- Accepted the remaining proxy-attribution uncertainty for this release, with further verification recommended during future security maintenance.
- Retained the existing Express trust proxy configuration without production changes.


**Dependency security audit**
- Ran `npm audit` and identified two moderate-severity findings in the development dependency chain involving `nodemon` and `minimatch`.
- The reported `minimatch` advisory concerns potential denial of service through glob-pattern processing.
- Ran `npm audit --omit=dev` and confirmed zero reported production dependency vulnerabilities.
- Reviewed npm's suggested automatic fix, which would install `nodemon@1.0.2` and introduce a breaking dependency change.
- Decided not to run `npm audit fix --force` during the production release review.
- Accepted the remaining development-only findings for this release, with dependency remediation deferred to a future maintenance update.
- These findings remain unresolved and should be reviewed again when compatible dependency updates are available.



**Server-side score validation and leaderboard abuse review**
- Reviewed the complete frontend game-session lifecycle, including session creation, game completion, and manual score submission.
- Improved the server-side score-plausibility calculation to account for the game's initial 200 ms movement interval, 50 ms minimum interval, and 3 ms acceleration after food collection.
- Preserved the existing 2-second timing tolerance.
- Used a generous theoretical maximum of 11 points per movement to avoid rejecting legitimate scores unnecessarily.
- Added automated tests using Node.js's built-in test runner.
- Confirmed all 11 score-plausibility unit tests pass.
- Verified the exact theoretical boundary at zero elapsed time: 110 points accepted and 111 rejected.
- Completed a local 24-hour session benchmark without identifying a performance problem in that single test.
- Reviewed the existing 24-hour game-session expiration policy and retained it for version 2.1.
- Confirmed that players manually submit scores after gameplay ends, so shorter expiration periods could reject delayed legitimate submissions.
- Confirmed that database transactions and session row locking protect against duplicate submissions of the same run.
- Recognized that client-generated scores remain susceptible to fabrication within the theoretical timing limits.
- Score-plausibility validation is an abuse-mitigation measure, not proof of legitimate gameplay.
- Stronger server-verifiable gameplay validation may be considered for a future version.


**Production regression testing**
- Completed all eight desktop gameplay regression checks.
- Completed all ten mobile gameplay regression checks.
- Verified keyboard and touch controls, scoring, pause/resume, restart, Help modal, and Game Over.
- Verified responsive mobile layout without unwanted scrolling.
- Confirmed production leaderboard integration remained functional.


**Completed security review**
- Reviewed server-side score validation and leaderboard abuse risks.
- Implemented speed-aware score-plausibility validation.
- Added and passed 11 automated unit tests.
- Reviewed and retained the 24-hour session expiration policy.
- Documented the limitations of client-generated scores.
- Reviewed and documented the two moderate-severity development dependency findings; remediation deferred to a future maintenance update.

**Final production release verification**
- Confirmed commit `6ea2b89` deployed successfully to Render.
- Verified production Render-to-Neon PostgreSQL connectivity.
- Verified Global Top 10 leaderboard retrieval.
- Verified production game-session creation and rate-limit headers.
- Confirmed impossible scores return HTTP 422.
- Confirmed rejected scores do not appear on the leaderboard.
- Removed the temporary production test session.
- Completed final live frontend gameplay and leaderboard checks.
- Confirmed all 11 automated score-plausibility tests pass.
- Accepted and documented the remaining security limitations for future maintenance.



**Development status:** Venom Sprint 2.1 has completed its planned development, production deployment, integration testing, and final release verification. The vanilla JavaScript frontend is publicly available through GitHub Pages, the Node.js/Express backend is deployed on Render, and PostgreSQL is hosted on Neon. The Global Top 10 leaderboard, game-session tracking, score submission, server-side score-plausibility validation, and desktop/mobile gameplay have passed their planned verification checks. Remaining security limitations and future improvements are documented separately.



---

### ⏳ Future Enhancements

Potential additions include:

- Dedicated pause overlay.
- Expanded scoring features and achievements.
- Additional game modes and difficulty presets.
- Optional music and expanded arcade soundtracks.
- Screen-reader testing with VoiceOver and TalkBack.
- Expanded automated browser interaction testing.
- Additional cross-browser compatibility testing.

These features are planned or under consideration and are not part of the current implementation.

---

## ⚠️ Known Limitations

Venom-Sprint 2.0 has completed its planned development, final quality assurance, and production deployment. The game is publicly available through GitHub Pages and has been verified to function correctly in the tested environments.

The following areas remain opportunities for future improvement:

- Full screen-reader verification using VoiceOver and TalkBack.
- Broader browser and device compatibility testing.
- Expanded automated testing for browser-specific interactions and interface behavior.
- Further responsive optimization for unusually small mobile viewports.
- Additional gameplay modes, scoring features, and customization options.

These limitations do not prevent the game from functioning in the environments tested during development.

### Development Milestones

**Phase 3** resolved direction-locking, full-board victory, and browser-alert game-over limitations.

**Phase 4** introduced mobile touchscreen controls, improved keyboard and modal accessibility, and optimized responsive gameplay layouts.

**Phase 5** introduced neon arcade visuals, sound effects, customizable settings, enhanced result screens, and comprehensive final quality assurance.

Future development will focus on continued accessibility improvements, gameplay enhancements, and broader browser compatibility.




---

## Venom Sprint 2.1 — Custom Domain Migration

**Target domain:** https://venomsprint.com

### Phase 1 — Repository and Deployment Inspection

- Verified the main branch was synchronized with GitHub.
- Confirmed the existing GitHub Pages frontend and Render backend configuration.
- Identified hostname-dependent API selection and production CORS requirements.
- Confirmed no existing CNAME file was configured.

### Phase 2 — API Compatibility Preparation

- Expanded frontend production hostname detection to support:
  - geniozx.github.io
  - venomsprint.com
  - www.venomsprint.com
- Expanded backend CORS configuration to authorize both custom domain origins.
- Preserved existing production and local development origins.
- Retained the existing Render API and PostgreSQL database.
- No gameplay, scoring, leaderboard schema, or database changes.

**Validation:**

- Root test suite: 43/43 passed.
- Backend test suite: 11/11 passed.
- Git diff whitespace validation: passed.
- Production deployment and CORS verification: pending.


### Phase 2 — Production Verification

- API compatibility changes deployed successfully to Render.
- Implementation commit: 6bd98ad.
- Production API health check: HTTP 200.
- Global leaderboard: HTTP 200, all 10 records returned.
- CORS authorization verified for:
  - https://venomsprint.com
  - https://www.venomsprint.com
  - https://geniozx.github.io
- Unauthorized origin received no CORS origin authorization.
- Initial database health check returned HTTP 503.
- Render logs confirmed a database connection timeout.
- Three consecutive database health retests returned HTTP 200.
- Database connectivity recovered without configuration changes.
- Underlying timeout cause remains unconfirmed.
- Monitor for recurring database connection timeouts.

**Phase 2 status:** Complete.


### Phase 3 — Cloudflare DNS Configuration

- Verified domain ownership through GitHub Pages.
- Added and retained the GitHub ownership verification TXT record.
- Configured four IPv4 A records.
- Configured four IPv6 AAAA records.
- Configured the www CNAME record pointing to geniozx.github.io.
- Configured all hosting records as DNS only with automatic TTL.
- Verified DNS resolution through Cloudflare (1.1.1.1)
  and Google (8.8.8.8).

**Phase 3 status:** Complete.

### Phase 4 — GitHub Pages Custom Domain

- Assigned venomsprint.com as the primary custom domain.
- Preserved deployment from the main branch and root directory.
- GitHub generated the CNAME file in commit d4055a0.
- Synchronized the local repository with origin/main.
- GitHub Pages DNS verification passed.

**Phase 4 status:** Complete.

### Phase 5 — HTTPS and Domain Verification

- TLS certificate successfully provisioned.
- Enabled HTTPS enforcement in GitHub Pages.
- Verified HTTPS primary domain returns HTTP 200.
- Verified HTTP primary domain redirects to HTTPS.
- Verified www subdomain redirects to the primary domain.
- Verified legacy GitHub Pages URL redirects to the primary domain.
- Initial HTTP redirect delay resolved without further configuration changes.

**Phase 5 status:** Complete.

### Phase 6 — Gameplay and Leaderboard Verification

- Desktop manual testing: 10/10 passed.
- Mobile manual testing: 16/16 passed.
- Combined manual testing: 26/26 passed.
- Verified keyboard and touchscreen controls.
- Verified portrait and landscape layouts.
- Verified scoring, audio, settings, and game lifecycle.
- Verified global leaderboard retrieval and score submission.
- Existing Render API and PostgreSQL database preserved.
- No gameplay regressions reported during testing.

**Phase 6 status:** Complete.

**Production URL:** https://venomsprint.com


### Phase 7 — SEO and Discoverability

#### Phase 7A–7F — Implementation and Local Validation

- Updated the meta description to target players.
- Retained the Venom-Sprint browser page title.
- Configured the canonical URL as https://venomsprint.com/.
- Added Open Graph metadata for social sharing.
- Added Twitter/X large-image card metadata.
- Created dedicated social sharing artwork (1200x630).
- Created a master branding icon (512x512).
- Generated browser icons (32x32 and 192x192).
- Generated an Apple touch icon (180x180).
- Optimized image assets using ImageMagick.
- Preserved the original arcade splash artwork.
- Created robots.txt with sitemap discovery.
- Created sitemap.xml containing the canonical production URL.
- Validated sitemap XML using Python's standard library.
- Completed local browser validation: 7/7 passed.
- Completed automated regression testing: 43/43 passed.
- No gameplay or backend logic changes.
- No gameplay or visual regressions reported.
- No additional project dependencies introduced.

**Phase 7A–7F status:** Complete.

**Production SEO verification:** Pending deployment.

**Google Search Console verification:** Pending.


#### Phase 7H — Production SEO Verification

- Successfully deployed SEO changes in commit da5ad85.
- Verified all eight production resources returned HTTP 200.
- Verified appropriate production content types.
- Verified canonical URL and social sharing metadata.
- Verified production robots.txt and sitemap.xml.
- Validated production sitemap XML syntax.
- Completed production visual verification: 6/6 passed.
- Confirmed favicon and social sharing artwork.
- Confirmed social sharing preview title, description, and image.
- No production SEO regressions reported.

**Phase 7H status:** Complete.

#### Phase 7I — Google Search Console and Indexing

- Created the venomsprint.com Domain property.
- Verified domain ownership through Cloudflare.
- Successfully submitted https://venomsprint.com/sitemap.xml.
- Completed Google's live URL inspection.
- Confirmed the production URL is available to Google.
- Confirmed the page is eligible for indexing.
- Successfully requested indexing on December 6, 2026.
- Actual Google indexing and sitemap processing remain pending.
- No additional migration expenses incurred.

**Phase 7I status:** Complete.

**Phase 7 — SEO and Discoverability:** Complete.


### Phase 8 — Final Documentation and Release Verification

#### Documentation Audit

- Audited all production and legacy domain references.
- Updated the primary README heading and introduction to version 2.1.
- Updated the primary live demo link to https://venomsprint.com/.
- Added the global leaderboard to the project introduction.
- Preserved historical version 2.0 release documentation.
- Retained legacy frontend hostname and CORS compatibility.
- Confirmed completion of the version 2.1 enhancements.

#### Final Production Verification

- Primary HTTPS domain returned HTTP 200.
- HTTP requests redirected to HTTPS with HTTP 301.
- WWW domain redirected to the primary domain with HTTP 301.
- Legacy GitHub Pages URL redirected to the primary domain with HTTP 301.
- Production API health endpoint returned HTTP 200.
- Production database health endpoint confirmed connectivity.
- Global leaderboard returned ten ranked records.
- Confirmed previously submitted scores remained available.
- Verified the production CNAME configuration.

#### Final Quality Assurance

- Automated regression tests: 43/43 passed.
- Desktop gameplay validation: 10/10 passed.
- Mobile gameplay validation: 16/16 passed.
- Local SEO browser validation: 7/7 passed.
- Production SEO resource validation: 8/8 passed.
- Production visual validation: 6/6 passed.
- No migration-related regressions reported.
- Git whitespace validation passed.

#### Post-Migration Follow-Up

- Monitor Google indexing and sitemap processing.
- Monitor production API and database availability.
- Review leaderboard nickname moderation during version 3.0 development.
- Review package version alignment during a future release.
- Update portfolio and promotional links during Phase 9.

**Official production URL:** https://venomsprint.com/

**Release version:** Venom-Sprint 2.1

**Verification date:** December 6, 2026

**Additional migration expenses:** $0.00

**Phase 8 status:** Complete.


---

## Phase 9 — Portfolio and Promotional Link Migration

### Completed Integrations

- Developer portfolio updated to use the official game domain.
- Legacy portfolio-hosted game URLs permanently redirected.
- Redundant portfolio-hosted game files removed.
- Rodriguez Legacy Ventures Ventures page updated.
- Play Venom Sprint, View GitHub, and Get in Touch actions verified.
- GitHub repository About website URL updated.
- Linktree game destination updated.
- Existing social media references updated.

### Deferred Integration

Freelance platform link updates have been intentionally deferred
until the dedicated freelance platform onboarding initiative.

### Final Production Verification

- Official HTTPS domain returned HTTP 200.
- HTTP requests permanently redirect to the official HTTPS domain.
- WWW requests permanently redirect to the apex domain.
- Legacy GitHub Pages requests permanently redirect to the official domain.
- Production backend API health check passed.
- Production PostgreSQL connectivity check passed.
- All 43 automated regression tests passed.
- Zero automated test failures.
- No reported gameplay or integration regressions.

---

## Venom Sprint 2.1 — Custom Domain Migration Complete

**Official website:** https://venomsprint.com/

**Release:** Venom Sprint 2.1

**Completion date:** December 6, 2026

**Migration status:** Complete within the approved active scope.

### Financial Summary

- Original domain registration: $11.17.
- Additional migration expenses: $0.00.
- Total direct domain and migration expenses: $11.17.

### Post-Migration Follow-Up

- Monitor Google Search Console indexing and sitemap processing.
- Monitor production API and database availability.
- Update freelance platform links during onboarding.
- Review package version alignment in a future maintenance release.
- Evaluate leaderboard nickname moderation in a future release.

Venom Sprint 2.1 remains operational as a free browser-based
arcade game with a global leaderboard.

Future mobile development and monetization initiatives will be
planned separately under Venom Sprint 3.0.
