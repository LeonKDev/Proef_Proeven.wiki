# Ball System Design

## Overview
The Ball is a core gameplay element that can be controlled by either the Player or Boss, featuring dynamic movement, boost mechanics, and collision handling.

## Components

### BallController
The main controller class that orchestrates all ball-related functionality.

#### Properties
- **Base Speed**: 5 units/second
- **Initial Direction**: Random or specified vector
- **Owner State**: Player or Boss
- **Visual Feedback**: Dynamic material changes based on ownership
- **Perfect Hit System**: Special state for optimal player hits

### Movement System
Handled by `BallMovementHandler`

#### Features
- Constant velocity maintenance
- Horizontal plane movement restriction
- Dynamic curving behavior
- Speed-based directional adjustments
- Real-time velocity updates via Rigidbody

### Boost System
Managed by `BallBoostHandler`

#### Characteristics
- **Boost Multiplier**: 3x base speed
- **Duration**: 0.5 seconds
- **Decay**: Smooth transition back to base speed
- **Direction Control**: Maintains or updates movement vector

### Collision System
Implemented in `BallCollisionHandler`

#### Features
- Collision detection and response
- Spark effects at high speeds (>35 units/s)
- Screen effects on major impacts (>40 units/s):
  - Hit stop effect
  - Screen shake
- Score system integration
- Perfect hit state management

## Ownership Mechanics

### States
- **Player Owned**
  - Blue material/trail
  - Timeout system (3 seconds)
  - Perfect hit possibilities
  
- **Boss Owned**
  - Red material/trail
  - Default state

### Transition Rules
- Player gains ownership through successful bat hits
- Ball reverts to Boss ownership after player timeout
- Ownership affects visual appearance and behavior

## Player Interaction

### Hit Detection
- Maximum hit distance: 4 units
- Perfect hit threshold: 0.3 units from max distance
- Bounce multipliers:
  - Normal hit: 2x
  - Close range: 3.5x
  - Perfect hit: 3x (plus enhanced targeting)

### Perfect Hit Mechanics
- Triggered near maximum hit distance
- Increased curve strength toward boss
- Enhanced speed boost
- Special targeting system

## Technical Features

### Registration System
- Automatic registration with `BallRegistrationManager`
- Dynamic player-ball relationship tracking
- Multi-ball support
- Scene persistence handling

### Performance Optimizations
- Component-based architecture
- Efficient physics calculations
- Minimal Update cycle usage
- Rigidbody-based movement

## Visual Effects

### Core Effects
- Dynamic trail renderer
- Owner-based material swapping
- Collision spark effects
- Screen feedback on impacts

### Feedback Systems
- Visual ownership indication
- Impact feedback
- Speed-based effects
- Perfect hit indicators