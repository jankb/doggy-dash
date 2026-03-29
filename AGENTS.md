# Doggy Dash - Game Documentation

## Overview

**Doggy Dash** is a side-scrolling endless runner game built with vanilla HTML5 Canvas and JavaScript. The player controls a running dog in a park environment, jumping on obstacles to destroy them and earn points, while collecting weapon upgrades as the score increases.

**Platform:** Web-based, works offline  
**Tech Stack:** HTML5, CSS3, Canvas API, Web Audio API  
**Language:** Norwegian UI

---

## File Structure

```
index.html    # Complete game (~1700 lines)
```

---

## Quick Reference

### Key Line Numbers

| Feature | Lines |
|---------|-------|
| HTML Structure & CSS | 1-223 |
| Audio System | 283-494 |
| Game State Variables | 496-510 |
| Parallax Layers (clouds/birds) | 515-550 |
| Player Object | 552-563 |
| Drawing: Background/Sky | 614-660 |
| Drawing: Clouds | 662-695 |
| Drawing: Birds/Butterflies | 697-765 |
| Drawing: Ground (Grass) | 767-790 |
| Drawing: Player (Dog) | 795-945 |
| Drawing: Obstacles | 948-1235 |
| Drawing: Projectiles | 1269-1343 |
| Drawing: Particles/Effects | 1345-1394 |
| Game Logic: Spawn Obstacles | 1397-1422 |
| Game Logic: Shoot | 1424-1436 |
| Game Logic: Projectiles | 1438-1467 |
| Game Logic: Collisions/Stomp | 1469-1520 |
| Game Logic: Lose Life | 1522-1536 |
| Game Logic: Weapon Upgrade | 1538-1548 |
| Game Loop | 1695-1770 |

---

## Game Mechanics

### Core Loop
1. Dog runs automatically (world scrolls left)
2. Player jumps with SPACE/UP/DOWN or touch
3. Stomp obstacles from above for points
4. Weapon upgrades at score thresholds
5. Player loses life on side collision
6. Game over at 0 lives

### Controls
- **SPACE / ARROW UP / ARROW DOWN:** Jump
- **X:** Shoot (when weapon equipped)
- **ESC:** Pause
- **Touch top half:** Jump
- **Touch bottom half:** Shoot

### Scoring
- Squirrel: 50 points
- Fire hydrant: 75 points
- Puddle: 40 points
- Ball: 60 points
- Bench: 100 points
- Other dog: 125 points

### Weapon Upgrades
- **0 points:** No weapon
- **1000+ points:** Tennis ball (shoots forward, 25 damage)
- **2500+ points:** Bone (shoots forward, 50 damage + explosion)

### Double Points
- 10% chance for double points on stomp (displayed as "DOBBEL! +X")

### Difficulty Levels
| Level | Speed | Spawn Rate |
|-------|-------|------------|
| Easy | 2.5 | 0.007 |
| Medium | 4.0 | 0.012 |
| Hard | 5.5 | 0.020 |

Difficulty increases with score: `speed += floor(score / 500) * 0.3`

### Lives
- Start with 3 lives
- Lose 1 life on side collision
- Keep score and weapon level when losing a life
- Game over at 0 lives

---

## Drawing System

### Coordinate System
- Canvas: 900x500 pixels
- Ground level: `canvas.height * 0.7` (350px from top)
- Player ground position: `groundY - 100`

### Drawing Order (back to front)
1. `drawBackground()` - Sky gradient
2. `drawClouds()` - Parallax clouds
3. `drawBirds()` - Birds and butterflies
4. `drawGround()` - Grass
5. `drawObstacle()` - All obstacles
6. `drawProjectile()` - All projectiles
7. `drawPlayer()` - Dog character
8. `drawParticles()` - Explosion/effect particles
9. `drawStompTexts()` - Floating point text

### Player Drawing (lines 795-945)
The dog is drawn procedurally with:
- Body (ellipse)
- Head with snout
- Floppy ears
- Eyes with shine
- Wagging tail (animated)
- Running legs (animated)
- Collar with tag
- Happy tongue

**Key coordinates (relative to player.x, player.y):**
- Body center: (0, 40)
- Head: (50, 5)
- Ground contact: y + 85

---

## Collision System

### Player Hitbox (lines 1470-1475)
```javascript
const playerBox = {
    x: player.x - 25,      // Left edge
    y: player.y - 15,      // Top edge
    width: 90,             // Full width
    height: 80             // Full height
};
```

### Obstacle Hitbox (lines 1482-1487)
```javascript
const obsBox = {
    x: obs.x - obs.width/2,
    y: obs.y - obs.height,  // Top of obstacle (obstacles store bottom y)
    width: obs.width,
    height: obs.height
};
```

### Stomp Detection (lines 1495-1498)
```javascript
const stompThreshold = 50;
const isStomp = player.velocityY > 0 && 
                playerBottom >= obsBox.y && 
                playerBottom <= obsBox.y + stompThreshold;
```
- Player must be falling (velocityY > 0)
- Player bottom must be within 50px of obstacle top

---

## Obstacle System

### Obstacle Types
```javascript
const types = ['squirrel', 'fire_hydrant', 'puddle', 'ball', 'bench', 'other_dog'];
const weights = [0.18, 0.18, 0.18, 0.18, 0.14, 0.14];
```

### Obstacle Properties
```javascript
const scales = { squirrel: 0.9, fire_hydrant: 1, puddle: 1.2, ball: 1, bench: 0.9, other_dog: 1 };
const heights = { squirrel: 45, fire_hydrant: 55, puddle: 25, ball: 35, bench: 50, other_dog: 55 };
```

### Spawn Function (lines 1397-1422)
Creates obstacles at right edge with:
- Random type (weighted)
- Scale factor
- Height factor
- Position: `x = canvas.width + 50, y = groundY`

---

## Audio System

### Web Audio API
All sounds generated procedurally - no external files needed.

### Sound Functions (lines 298-411)
- `sounds.jump()` - Rising sine wave (300→600 Hz)
- `sounds.stomp()` - Falling sine wave (150→50 Hz)
- `sounds.shoot()` - Falling sawtooth (800→200 Hz)
- `sounds.explosion()` - Filtered noise burst
- `sounds.hit()` - Low square wave (damage)
- `sounds.powerup()` - Ascending arpeggio
- `sounds.gameOver()` - Descending notes

### Ambient Music (lines 416-494)
- Bass synth (sawtooth, low-pass filtered)
- Lead synth (square wave, beat pattern)
- Hi-hat (filtered noise)

---

## Particle System

### Particle Structure (lines 1382-1393)
```javascript
{
    x, y,           // Position
    vx, vy,         // Velocity
    size,           // Radius
    color,          // CSS color
    life            // 1.0 → 0.0, decreases by 0.02 per frame
}
```

### Usage
- Stomp explosion: Green particles (`#00ff88`)
- Weapon hit: Yellow/white particles
- Damage: Red particles (`#ff0000`)

---

## High Score System

### Storage
- Key: `doggyDashHighScores`
- Format: `[{name: "ABC", score: 1234}, ...]`
- Max 10 scores
- Sorted by score descending

### localStorage Functions (lines 586-610)
- `getHighScores()` - Read from localStorage
- `saveHighScore(name, score)` - Add and sort
- `displayHighScores(container, excludeNew)` - Render to DOM

---

## UI Elements

### HUD (in-game)
- Score display (top-left): "POENG: X"
- Lives display (top-right): Heart emojis

### Menus
- **Main menu:** Title, difficulty selector, start button, high scores, instructions
- **Pause menu:** Resume, Quit
- **Game over:** Final score, name input (3 letters), high scores, restart

### Weapon Indicator
- Position: Bottom-left
- Shows current weapon level
- CSS classes: `weapon-none`, `weapon-tennis`, `weapon-bone`

---

## CSS Classes Reference

| Class | Element | Colors |
|-------|---------|--------|
| `.title` | Menu titles | Gold (#FFD700) |
| `.menu-btn` | All buttons | Green gradient |
| `.diff-btn.easy` | Easy button | Light green |
| `.diff-btn.medium` | Medium button | Gold |
| `.diff-btn.hard` | Hard button | Tomato red |
| `.weapon-indicator` | Weapon display | Border varies by level |

---

## How to Make Common Changes

### Add New Obstacle Type
1. Add to `types` array (line 1398)
2. Add weight to `weights` array (line 1399)
3. Add scale in `scales` object (line 1411)
4. Add height in `heights` object (line 1412)
5. Add points in `stompPoints` object (line ~579)
6. Add drawing case in `drawObstacle()` (line 985)

### Change Colors
- **Sky:** `drawBackground()` gradient (lines 620-626)
- **Grass:** `drawGround()` gradient (lines 772-778)
- **UI text:** CSS classes (lines 40-50)
- **Menu background:** `#menu` CSS (line 57)

### Adjust Difficulty
- Edit `difficulties` object (lines 506-510)
- Or adjust score scaling in game loop (line 1708)

### Add New Sound
1. Add function to `sounds` object (after line 411)
2. Call with `sounds.yourSound()`

### Change Language
Search for Norwegian text:
- "POENG" (score)
- "LIV" (lives)
- "VÅPEN" (weapon)
- "START SPILL" (start game)
- "GAME OVER"
- All obstacle names in stomp points

### Modify Player Character
- Drawing code in `drawPlayer()` (lines 795-945)
- Hitbox in `checkCollisions()` (lines 1470-1475)
- Physics in game loop (lines 1710-1720)

---

## Debugging Tips

1. **Stomp not working:** Check obstacle y-position storage (should be groundY, not groundY - height)
2. **Obstacles spawning wrong:** Verify spawn function y calculation (line 1416)
3. **Audio not playing:** Ensure `initAudio()` called on first interaction (line 1563)
4. **Particles not showing:** Check particle life decay (should be > 0)
5. **UI not updating:** Verify `updateUI()` called in game loop (line 1759)

---

## Performance Considerations

- Max particles: ~100 (auto-cleanup when life reaches 0)
- Max obstacles: ~20 on screen (auto-remove when off-screen left)
- Stars removed from code (clouds/birds use less intensive drawing)
- No image loading (all procedural drawing)

---

## Browser Compatibility

- Uses `ctx.roundRect()` - Modern browsers only
- Uses Web Audio API - All modern browsers
- localStorage required for high scores
- Touch events for mobile support

---

## Future Enhancement Ideas

- [ ] Add more obstacle types (cat, mailman, pond)
- [ ] Add collectible power-ups (invincibility, slow-mo)
- [ ] Add combo system for stomping multiple obstacles
- [ ] Add achievements
- [ ] Add sound toggle
- [ ] Add particle trails behind projectiles
- [ ] Add day/night cycle
- [ ] Add multiple dog breeds as unlockables
