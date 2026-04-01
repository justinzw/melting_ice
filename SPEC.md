# Melting Ice - Game Specification

## Project Overview
- **Name**: Melting Ice
- **Type**: Browser-based HTML5 Canvas game
- **Core Functionality**: Player uses different heat tools to melt an ice block as fast as possible
- **Target Users**: Casual gamers looking for a quick, satisfying experience

## Gameplay

### Objective
Melt the giant ice block completely in the shortest time possible using various tools.

### Tools (Selectable)
1. **Hair Dryer** - Slow but steady heat, unlimited use
2. **Heat Lamp** - Medium speed, limited battery
3. **Hot Water** - Fast but limited pours
4. **Laser** - Very fast but overheats quickly
5. **Flamethrower** - Fast but very short runtime

### Mechanics
- Click and hold to apply the selected tool to the ice
- Each tool has a resource bar (battery/heat/fuel) that depletes with use
- Resources regenerate slowly when not in use
- Ice melts progressively with visual dripping effect
- Game ends when ice is completely melted

### Visual Design
- **Background**: Dark arctic theme with aurora borealis gradient
- **Ice**: Large crystalline ice block with blue/white gradient, refraction effects
- **Tools**: Illustrated icons at bottom of screen
- **Effects**: Steam particles, water droplets, glow effects

### UI Elements
- Timer (MM:SS.ms format)
- Selected tool highlight
- Resource bars for each tool
- Ice melt percentage indicator
- "New Game" button
- Best time display (localStorage)

## Acceptance Criteria
1. Ice block renders and visually melts when tools are applied
2. All 5 tools are selectable and functional
3. Resource bars deplete and regenerate correctly
4. Timer tracks elapsed time accurately
5. Game ends when ice reaches 0%
6. Best time is saved and displayed
7. Particle effects show melting/dripping
8. Game is playable and satisfying