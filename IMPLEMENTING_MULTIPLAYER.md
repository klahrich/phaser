# Implementing Multiplayer in Phaser Games

This guide outlines the process of adding multiplayer functionality to Phaser games using PlayroomKit. It covers key concepts, implementation strategies, and common pitfalls based on our experience converting a single-player Phaser game to multiplayer.

## Table of Contents

1. [Multiplayer Architecture Overview](#multiplayer-architecture-overview)
2. [Setting Up PlayroomKit](#setting-up-playroomkit)
3. [Host/Client Architecture](#hostclient-architecture)
4. [Player Management](#player-management)
5. [State Synchronization](#state-synchronization)
6. [Input Handling](#input-handling)
7. [Physics Considerations](#physics-considerations)
8. [Common Pitfalls](#common-pitfalls)
9. [Best Practices](#best-practices)

## Multiplayer Architecture Overview

When implementing multiplayer in Phaser games, we typically use a host/client architecture:

- **Host**: One player acts as the host, running the authoritative game simulation
- **Clients**: Other players connect to the host and receive game state updates
- **State Synchronization**: Game state is synchronized from host to clients
- **Input Synchronization**: Player inputs are sent from clients to host

This approach minimizes latency and simplifies implementation while ensuring consistent gameplay across all players.

## Setting Up PlayroomKit

PlayroomKit is a lightweight multiplayer framework that integrates well with Phaser. To set it up:

1. Include the PlayroomKit script in your HTML:
   ```html
   <script src="https://unpkg.com/playroomkit/multiplayer.full.umd.js" crossorigin="anonymous"></script>
   ```

2. Import the necessary functions:
   ```javascript
   const { onPlayerJoin, insertCoin, isHost, myPlayer } = Playroom;
   ```

3. Initialize the multiplayer session:
   ```javascript
   insertCoin().then(() => {
       const game = new Phaser.Game(config);
   });
   ```

## Host/Client Architecture

Implementing a host/client architecture involves:

1. **Determining the host**:
   ```javascript
   if (isHost()) {
       // Host-specific code
   } else {
       // Client-specific code
   }
   ```

2. **Host responsibilities**:
   - Running the authoritative physics simulation
   - Processing player inputs
   - Updating game state
   - Broadcasting state to clients

3. **Client responsibilities**:
   - Sending player inputs to the host
   - Applying state updates from the host
   - Rendering the game state

Example of host-specific code:
```javascript
if (isHost()) {
    // Only host spawns objects
    this.time.addEvent({
        delay: this.spawnDelay,
        callback: this.spawnObject,
        callbackScope: this,
        loop: true,
    });
}
```

## Player Management

Managing players in a multiplayer game involves:

1. **Handling player connections**:
   ```javascript
   onPlayerJoin((playerState) => this.addPlayer(playerState));
   ```

2. **Creating player objects**:
   ```javascript
   addPlayer(playerState) {
       // Create player sprite
       const sprite = this.physics.add.sprite(x, y, 'player');
       
       // Add player to players array
       this.players.push({
           sprite,
           state: playerState,
           score: 0
       });
       
       // Handle player quitting
       playerState.onQuit(() => {
           sprite.destroy();
           this.players = this.players.filter(p => p.state !== playerState);
       });
   }
   ```

3. **Identifying the local player**:
   ```javascript
   const localPlayer = this.players.find(p => p.state === myPlayer());
   ```

## State Synchronization

Synchronizing game state between host and clients:

1. **Host sends state updates**:
   ```javascript
   // Host code
   const gameState = {
       players: this.players.map(player => ({
           id: player.state.id,
           x: player.sprite.x,
           y: player.sprite.y,
           score: player.score
       })),
       gameObjects: this.gameObjects.map(obj => ({
           id: obj.id,
           x: obj.x,
           y: obj.y,
           type: obj.type
       }))
   };
   
   Playroom.setState("gameState", gameState);
   ```

2. **Clients receive state updates**:
   ```javascript
   // Client code
   const gameState = Playroom.getState("gameState");
   if (gameState) {
       this.updateGameState(gameState);
   }
   ```

3. **Applying state updates**:
   ```javascript
   updateGameState(gameState) {
       // Update player positions
       gameState.players.forEach(playerState => {
           const player = this.players.find(p => p.state.id === playerState.id);
           if (player) {
               player.sprite.x = playerState.x;
               player.sprite.y = playerState.y;
               player.score = playerState.score;
           }
       });
       
       // Update game objects
       gameState.gameObjects.forEach(objState => {
           // Update game object positions and states
       });
   }
   ```

## Input Handling

Handling player input in a multiplayer game:

1. **Capturing local player input**:
   ```javascript
   const localPlayer = this.players.find(p => p.state === myPlayer());
   if (localPlayer) {
       const input = {
           left: this.cursors.left.isDown,
           right: this.cursors.right.isDown,
           up: this.cursors.up.isDown
       };
       
       // Send input to host
       localPlayer.state.setState("input", input);
   }
   ```

2. **Processing input on the host**:
   ```javascript
   // Host code
   for (const player of this.players) {
       const input = player.state.getState("input") || {};
       
       if (input.left) {
           player.sprite.setVelocityX(-160);
       } else if (input.right) {
           player.sprite.setVelocityX(160);
       } else {
           player.sprite.setVelocityX(0);
       }
       
       if (input.up && player.sprite.body.touching.down) {
           player.sprite.setVelocityY(-330);
       }
   }
   ```

## Physics Considerations

When implementing multiplayer with physics:

1. **Physics authority**: The host should be the authority for physics calculations
   ```javascript
   if (isHost()) {
       // Only host updates physics
       this.physics.world.update(time, delta);
   }
   ```

2. **Colliders**: Ensure all necessary colliders are set up
   ```javascript
   // Add colliders for all game objects
   this.physics.add.collider(this.players, this.platforms);
   this.physics.add.collider(this.stars, this.platforms);
   this.physics.add.collider(this.bombs, this.platforms);
   ```

3. **Synchronizing physics state**: Include velocity and other physics properties in state updates
   ```javascript
   const objectState = {
       x: object.x,
       y: object.y,
       velocityX: object.body.velocity.x,
       velocityY: object.body.velocity.y
   };
   ```

4. **Interpolation**: Smooth movement on clients
   ```javascript
   // Smoothly interpolate to target position
   object.x = Phaser.Math.Linear(object.x, targetX, 0.3);
   object.y = Phaser.Math.Linear(object.y, targetY, 0.3);
   ```

## Common Pitfalls

1. **Missing colliders**: Ensure all necessary physics colliders are set up on both host and client
   ```javascript
   this.physics.add.collider(this.stars, this.platforms);
   ```

2. **Inconsistent physics**: Make sure physics properties are properly synchronized
   ```javascript
   // When enabling a physics body, ensure gravity is set correctly
   object.enableBody(true, x, y, true, true);
   object.body.setAllowGravity(true);
   ```

3. **Over-synchronization**: Don't synchronize too frequently or with too much data
   ```javascript
   // Only update if input has changed
   if (input.left !== currentInput.left || 
       input.right !== currentInput.right || 
       input.up !== currentInput.up) {
       playerState.setState("input", input);
   }
   ```

4. **Initialization order**: Ensure game objects are created before adding colliders
   ```javascript
   // Create objects first
   this.createGameObjects();
   
   // Then add colliders
   this.setupColliders();
   ```

## Best Practices

1. **Separate host and client code**:
   ```javascript
   if (isHost()) {
       this.updateHost();
   } else {
       this.updateClient();
   }
   ```

2. **Minimize network traffic**:
   - Only send changes
   - Compress data when possible
   - Prioritize important updates

3. **Handle disconnections gracefully**:
   ```javascript
   playerState.onQuit(() => {
       // Clean up player resources
       sprite.destroy();
       this.players = this.players.filter(p => p.state !== playerState);
   });
   ```

4. **Add visual indicators**:
   ```javascript
   // Show host/client status
   this.hostText = this.add.text(16, 60, isHost() ? 'Host' : 'Client', { 
       fontSize: '24px', 
       fill: '#fff',
       backgroundColor: isHost() ? '#00aa00' : '#0000aa'
   });
   ```

5. **Test with different network conditions**:
   - Test with artificial latency
   - Test with packet loss
   - Test with multiple clients

By following these guidelines, you can successfully implement multiplayer functionality in your Phaser games while maintaining smooth gameplay and consistent physics across all players.

## Recent Implementation Details

This section details recent improvements made to the multiplayer implementation, focusing on platform synchronization and player sprite consistency.

### Platform Synchronization

To address issues with moving platforms becoming out of sync between the host and clients, the authoritative platform state is now synchronized from the host.

-   **Host-side:** In the `update()` loop, the host iterates through all platform objects, extracts their current `x`, `y` positions, and `body.velocity.x`, `body.velocity.y`. This data is compiled into a `platforms` array within the main game state object, which is then broadcast to all clients using `Playroom.setState("gameState", {...})`.

-   **Client-side:** Clients receive the updated `gameState`. In their `update()` loop, they check for the presence of `gameState.platforms`. If available, a dedicated `updatePlatformsFromState` method is called. This method iterates through the local platform objects and updates their positions by smoothly interpolating towards the received host positions using `Phaser.Math.Linear(currentPos, targetPos, 0.3)`. To ensure accurate collision detection after interpolation, the platform's physics `body.position` is explicitly updated to match the interpolated sprite position. The velocity is applied directly from the host state.

### Player Sprite Consistency

To ensure players have consistent sprites ('dude' or 'dude2') across all machines, the host now manages and synchronizes a global mapping of player IDs to sprite keys.

-   **Host-side:** In the `addPlayer` function, when a new player joins, the host determines the `spriteKey` based on the local player count (the first player gets 'dude', subsequent players get 'dude2'). This `spriteKey` is stored in a global `playerSpriteMapping` object, keyed by the player's unique `playerState.id`. The `playerSpriteMapping` is then synchronized to all clients using `Playroom.setState("playerSpriteMapping", playerSpriteMapping)`. The host also ensures this mapping is included in the main game state synchronization in the `update()` loop.

-   **Client-side:** Clients receive the `playerSpriteMapping` via state synchronization. In their `update()` loop, they iterate through their local player objects. For each player, they retrieve the assigned `spriteKey` from the `playerSpriteMapping` using the player's `playerState.id`. If the assigned `spriteKey` is different from the player's current sprite texture key (`player.sprite.texture.key`), the client updates the sprite's texture using `player.sprite.setTexture(assignedSpriteKey)`. The `animPrefix` used for animations is then dynamically set based on the player's *current* sprite texture key ('dude' results in '', 'dude2' results in '2'). This ensures animations correctly correspond to the displayed sprite.

### Gift and Bomb Synchronization

To ensure consistent visibility and state of dynamically spawned gifts and bombs across all clients, a unique ID system was implemented.

-   **Host-side:** When a gift or bomb is spawned, the host assigns it a unique ID using dedicated counters (`nextGiftId`, `nextBombId`). This unique ID is included along with the object's position and velocity in the `giftsState` and `bombsState` arrays within the main game state synchronized via `Playroom.setState("gameState", {...})`.

-   **Client-side:** Clients receive the updated `gameState` including the unique IDs. In the `updateGiftsFromState` and `updateBombsFromState` methods, clients now use these unique IDs to manage their local sprites. They create a map of the received state objects keyed by ID. They then iterate through their local gift/bomb sprites and destroy any whose IDs are not present in the received state map (indicating they were destroyed on the host). Finally, they iterate through the received state objects; for each, they attempt to find a local sprite with a matching ID. If found, the local sprite's position and velocity are updated. If not found, a new sprite is created on the client with the assigned unique ID and initial state. This ID-based approach provides robust synchronization for dynamic objects. The methods for removing objects when they go off-screen (`resetGifts`, `resetBombs`) were also updated to iterate backward through the sprite arrays to safely destroy objects during iteration without causing errors.