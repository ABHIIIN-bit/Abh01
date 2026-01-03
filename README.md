# AI-Driven Enemy Adaptation Game

A real-time action game where enemies observe, learn, and adapt to the player's behavior during a single run and across runs. Built with TypeScript, PixiJS, and a custom lightweight AI system.

## Features

### Core Gameplay
- **Real-time Action Combat**: Fast-paced arena combat with projectiles and movement
- **Three Game Modes**:
  - **Arena Survival**: Wave-based survival mode
  - **Boss Rush**: Boss battles with adaptive AI
  - **Endless Mode**: Infinite scaling difficulty

### AI System
- **Player Behavior Profiling**: Tracks movement patterns, attack frequency, dodge rate, and more
- **Strategy Classification**: Identifies player archetypes (Aggressive Rusher, Defensive Kiter, Burst DPS, Camper, Random/Chaotic)
- **Adaptive Enemy AI**: Enemies dynamically adjust behavior based on player strategy
- **Lightweight Learning**: Uses bandit algorithms (ε-greedy, UCB1) instead of heavy ML frameworks
- **Memory System**: 
  - Short-term memory (per run adaptation)
  - Long-term memory (persistent across sessions via IndexedDB)

### Mobile-First Design
- **Virtual Joysticks**: Left thumb for movement, right thumb for aiming
- **Touch Controls**: Attack and dodge buttons with gesture support
- **Haptic Feedback**: Vibration on dodge (when supported)
- **Responsive UI**: Adapts to different screen sizes
- **60 FPS Performance**: Optimized for mobile devices

### Technical Architecture
- **ECS (Entity Component System)**: Clean, modular architecture
- **Fixed Timestep Loop**: Consistent physics and AI updates
- **Object Pooling**: Memory optimization
- **PixiJS Rendering**: Hardware-accelerated graphics
- **PWA Ready**: Installable as a web app with offline support

## Getting Started

### Prerequisites
- Node.js 18+ and npm

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Development

The game runs on `http://localhost:3000` by default.

## Architecture

### Core Systems

```
src/
├── core/           # ECS, Game Loop, Object Pooling
├── ai/             # AI Systems (Profiling, Classification, Learning, Memory)
├── game/           # Game Logic (Components, Systems, Modes)
├── controls/       # Mobile Control System
├── rendering/      # PixiJS Renderer
└── main.ts         # Entry Point
```

### AI System Flow

1. **Player Behavior Profiling**: Collects snapshots every 0.1s
2. **Strategy Classification**: Analyzes behavior and assigns strategy weights
3. **Enemy Brain Adaptation**: Updates enemy behavior parameters
4. **Learning Updates**: Bandit algorithms optimize counter-strategies
5. **Memory Persistence**: Saves patterns to IndexedDB

### Enemy Adaptation Examples

- **Aggressive Rusher** → Enemies increase distance, use AoE, wait for openings
- **Defensive Kiter** → Enemies close distance, flank aggressively
- **Burst DPS** → Enemies increase dodge rate, use patience
- **Camper** → Enemies flank and use AoE attacks
- **High Dodge Rate** → Enemies delay attacks, use area damage

## Performance Optimizations

- Fixed timestep prevents frame rate issues
- Object pooling reduces garbage collection
- Efficient ECS queries
- AI updates throttled to 0.5s intervals
- PixiJS hardware acceleration
- Adaptive resolution for different devices

## Browser Support

- Modern browsers with ES2020 support
- IndexedDB for memory persistence
- Touch events for mobile controls
- WebGL for PixiJS rendering

## Future Enhancements

- Multiplayer support
- More enemy types and behaviors
- Weapon variety and upgrades
- Visual effects and animations
- Sound effects and music
- Leaderboards
- Replay system

## License

MIT License - feel free to use this as a portfolio project or learning resource.

## Credits

Built as a professional-grade game project demonstrating:
- Advanced AI system design
- Mobile web game development
- Performance optimization
- Clean architecture patterns

