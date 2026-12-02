# InteractUp — Accelerating Potential
### Campus Press Redesign

A seven-page interactive web redesign of [InteractUp](https://www.interactup.in/), built around a distinctive **Campus Press & Tactile Risograph** visual identity.

The project reimagines InteractUp's student community platform by bringing together communication practice, peer engagement, institutional immersion, entrepreneurship, and community impact in one cohesive interactive experience.

Built as a standalone web application, the redesign features dedicated routes, interactive dashboards, live simulations, registration flows, and persistent user activity tracking.

---

## 🎨 Visual & UX Direction

The interface follows a Campus Press aesthetic inspired by editorial publications and tactile print design.

- **Color palette:** Unbleached cotton paper (`#F7F4EC`) with ink-inspired contrast.
- **Typography:** Fraunces for editorial headings, Plus Jakarta Sans for body text, and IBM Plex Mono for telemetry.
- **Visual details:** Subtle paper-grain textures, 1.5px ink borders, and tactile offset-print shadows.
- **Stage Mode:** Toggle between daylight editorial styling and a dark performance-inspired theme.
- **Live HUD:** Persistent InteractUp Credits (CR) and daily practice streak tracking across sessions.

## 🚀 Features & Application Architecture

The application consists of seven dedicated interactive routes.

### 1. Home Lounge — `#/home`

The central landing page introducing the InteractUp ecosystem.

- Interactive manifesto and community impact metrics.
- Community statistics:
  - 5,000+ students empowered
  - 45+ colleges
  - 120+ showcases
  - 14+ initiatives
- Fluency Batch Ticket Desk for Mrs. Shweta Shukla's small-group sessions.
- Registration modals for:
  - Impromptu Debates
  - Connect Circle Wellness Mixers
  - Collaborative Soft Skills Casing
- Three Pillars overview and seven-wing directory.

### 2. 30-Second Speaker Booth — `#/speak-booth`

An interactive communication and spontaneous-speaking practice environment.

- Spontaneous prompt deck with custom prompt input.
- 30-second countdown timer.
- Canvas-based vocal waveform visualizer.
- Studio Voice Simulation and Live Mic Mode.
- Microphone stream cleanup and resource management.
- Live filler-word detection for:
  - Um
  - Uh
  - Like
  - Basically
- Performance diagnostic scorecard measuring:
  - Fluency
  - Topic Relevance
  - Words Per Minute (WPM)
  - Filler Words

### 3. Circles, Streaks & Noticeboard — `#/circles`

A dedicated space for peer engagement and consistent personal development.

- Seven-day habit-stamping board.
- Track-filtered Circle Matches.
- Interactive peer waves.
- Live Peer Check-In Board.
- Filterable Announcements Noticeboard.
- Bookmark and RSVP interactions.

### 4. University Immersion Program — `#/immersion`

A comprehensive interactive experience for the New Delhi University Immersion Program.

Organized into four major sections:

**Pedagogy & Credits**
- Four-stage experiential learning cycle.
- Twelve behavioral competencies.
- Department filters for Management, Engineering, Law, and Liberal Arts.
- Interactive InteractUp Credits ledger simulator.

**Delhi Market & 10 Mind Games**
- Overview of The Real Delhi Market Challenge.
- All ten strategic mind games.
- Category-based filtering.
- Interactive tactical rule modals.

**Delhi Circuit & Schedule**
- Day-by-day schedule switcher covering Day 1 through Days 4–7.
- Customizable 12-stop New Delhi circuit.

**Cohort Budget Estimator**
- Student capacity slider: 20–200 students.
- Duration selector: 2, 4, or 7 days.
- Accommodation tier selection:
  - ₹3,000/day
  - ₹3,800/day
- Live INR budget calculation.
- Interactive proposal request form.

### 5. Community Live Archive — `#/event-gallery`

A showcase of InteractUp's community events and experiences.

- Category-filtered event gallery.
- Mock Press: Samay Raina Simulation.
- Interactive Stage Reel.
- Chapter Player modal.
- Applause counter.

### 6. Launch & Mind Nutrients — `#/hub`

Combines student entrepreneurship with personal wellness tools.

**Startup Launch Board**
- Stage-filterable startup pitches.
- Interactive pitch backing.
- Live pitch publishing.

**Mind Nutrients**
- 60-second 4-4-4-4 Box-Breathing Timer.
- Guided breathing experience.
- Personal reflection notes.

### 7. Impact & National Core — `#/impact`

Highlights InteractUp's national presence and student leadership network.

- Regional campus coverage across India.
- Department-filterable National Core Committee directory.
- Chapter lead application modal.

---

## 🔐 Security & Client-Side Safeguards

The application incorporates several client-side safeguards and resource-management practices.

- Uses DOM node creation and `textContent` for dynamic content instead of unsafe raw HTML injection.
- Implements honeypot fields in forms to help detect automated submissions.
- Validates external link targets before opening them.
- Releases active microphone streams when Live Mic Mode is stopped.
- Cleans up active timers and microphone resources on route changes.
- Uses persistent client-side state for credits and streak tracking.

---

## 🛠️ Technology & Implementation

The project is designed as a lightweight, standalone frontend application.

- HTML5
- CSS3
- JavaScript
- HTML Canvas API
- Web Audio API
- Browser Media APIs
- Client-side state persistence
- Hash-based routing

---

---

*InteractUp — Accelerating Potential | Campus Press Redesign*
