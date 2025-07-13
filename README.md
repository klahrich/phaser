# Phaser 3 Platformer Game

A multiplayer platformer game built with Phaser 3 and PlayroomKit, featuring dynamic platforms, collectibles, and competitive gameplay.

## Table of Contents

- [Game Overview](#game-overview)
- [How to Play](#how-to-play)
- [Game Mechanics](#game-mechanics)
- [Multiplayer Features](#multiplayer-features)
- [Technical Implementation](#technical-implementation)
- [Project Structure](#project-structure)
- [Ideas for Enhancement](#ideas-for-enhancement)

## Game Overview

This game is a 2D platformer where players compete to collect stars and gifts while avoiding bombs. The game features:

- Multiple moving platforms at different heights
- Collectible stars that respawn when all are collected
- Special gift items that provide bonus points
- Dangerous bombs that deduct points when touched
- Multiplayer support for competitive play
- Dynamic scoring system

The objective is to collect as many stars and gifts as possible to achieve the highest score, while avoiding bombs and falling off platforms.

## How to Play

### Controls

- **Player 1** (Arrow Keys):
  - Left/Right Arrow: Move left/right
  - Up Arrow: Jump

- **Player 2** (WASD):
  - A/D: Move left/right
  - W: Jump

### Scoring

- **Stars**: +10 points
- **Gifts**: +50 points
- **Bombs**: -50 points
- **Falling off screen**: -100 points

### Multiplayer

The game supports network multiplayer using PlayroomKit:
1. The first player to join becomes the host
2. Additional players join as clients
3. Each player controls their own character
4. Scores are tracked individually for each player

## Game Mechanics

### Platforms

The game features several platforms at different heights. Some platforms move horizontally, creating a dynamic environment that requires timing and precision to navigate. Platforms have these properties:

- Immovable (players and objects bounce off them)
- Some have horizontal movement with boundary collision
- Arranged to create interesting paths and challenges

### Collectibles

#### Stars

- Appear in groups across the top of the level
- Give 10 points when collected
- Respawn as a group when all stars are collected
- Have slight bounce variation for visual interest

#### Gifts

- Spawn randomly at timed intervals
- Give 50 points when collected
- Create a visual effect (green highlight) when collected
- Have physics properties (bounce, gravity, friction)

### Hazards

#### Bombs

- Spawn randomly at timed intervals
- Deduct 50 points when touched
- Create a visual effect (red tint) when hit
- Bounce around the level unpredictably

### Player Mechanics

- Players can move left/right and jump
- Players bounce slightly when landing
- Players have different colored sprites to distinguish them
- Players respawn at the top after falling off screen
- Players have visual indicators for different states (hit, collecting items)

## Multiplayer Features

The game implements a host/client multiplayer architecture:

- **Host**: Controls the authoritative game simulation
- **Clients**: Send inputs and receive state updates
- **State Synchronization**: Game state is synchronized from host to clients
- **Dynamic Player Management**: Players can join and leave at any time
- **Visual Indicators**: Shows which player is the host vs. clients

## Technical Implementation

The game is built with:

- **Phaser 3**: For game engine, physics, rendering, and animation
- **PlayroomKit**: For multiplayer networking
- **ES6 Classes**: For object-oriented code organization
- **Arcade Physics**: For collision detection and physics simulation

Key technical features:

- Host-controlled physics for consistent gameplay
- Input synchronization for responsive controls
- State synchronization for game objects
- Collision handling for gameplay mechanics
- Sound effects and music integration

For detailed information on the multiplayer implementation, see [IMPLEMENTING_MULTIPLAYER.md](IMPLEMENTING_MULTIPLAYER.md).

## Project Structure

The project includes several versions of the game:

- **part10.html**: Original functional-style implementation
- **part10-oop.html**: Refactored object-oriented implementation
- **part10-multiplayer.html**: Multiplayer-enabled version

Each version builds upon the previous one, demonstrating the evolution of the codebase from a simple single-player game to a fully-featured multiplayer experience.

## Ideas for Enhancement

Here are some ideas to make the game even more fun:

1. **Power-ups and Special Abilities**:
   - Speed boost power-up
   - Double jump ability
   - Temporary invincibility
   - Magnet to attract stars
   - Freeze bomb that temporarily stops all bombs

2. **Environmental Hazards and Features**:
   - Disappearing platforms that fade in and out
   - Bounce pads to reach high areas
   - Wind zones that affect player movement
   - Teleporters to different parts of the level
   - Switches that activate/deactivate platforms

3. **Gameplay Modes**:
   - Time Attack: Collect as many stars as possible in a time limit
   - Survival: Last player standing wins
   - Capture the Flag: Teams compete to capture and return flags
   - Boss Battles: Cooperative play against a large enemy
   - Race Mode: First to reach a goal wins

4. **Progression System**:
   - Multiple levels with increasing difficulty
   - Unlockable characters with unique abilities
   - Skill tree for upgrading player abilities
   - Daily challenges with special rewards
   - Achievement system for completing specific tasks

5. **Visual and Audio Enhancements**:
   - Particle effects for jumps, landings, and collectibles
   - Dynamic lighting based on game events
   - Weather effects (rain, snow, fog)
   - More varied sound effects and music tracks
   - Screen shake for dramatic moments

6. **Social Features**:
   - Global leaderboard
   - Spectator mode
   - In-game chat
   - Custom player avatars and names
   - Replay system to share great moments

7. **Technical Improvements**:
   - Mobile touch controls
   - Gamepad support
   - Level editor for creating custom levels
   - AI opponents for single-player practice
   - Improved physics for more precise control

These enhancements would add depth, variety, and replayability to the game, making it more engaging for players of all skill levels.