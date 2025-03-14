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

# AI Integration System Design

## Overview
The AI Integration system provides dynamic dialogue generation for the boss character using OpenAI's GPT model, creating an engaging and unpredictable boss encounter experience.

## Core Components

### ChatGPTIntegration
The primary interface for OpenAI API communication.

#### Configuration
- Model: GPT-4-mini
- Temperature: 0.7
- Max Tokens: 300
- Endpoint: OpenAI Chat Completions API
- Manual Trigger: K key (configurable)

#### Features
- Asynchronous API communication
- Conversation history management
- Error handling and fallback system
- Event-based response system

### Boss Dialogue System

#### Components
1. **BossDialogueManager**
   - Message queue management
   - State machine for dialogue flow
   - Typewriter effect
   - Sound effect integration
   - ChatGPT integration handling

2. **BossDialogueUI**
   - Dynamic text box sizing
   - Auto-wrapping text
   - Visual feedback configuration
   - Background panel management

#### States
1. Waiting
   - Cooldown period between messages
   - Message queue preparation
2. Typing
   - Character-by-character reveal
   - Sound effects per character
   - Variable delays for punctuation
3. Displaying
   - Message display duration control
   - Dynamic box sizing
   - Visual feedback

## Integration Points

### Boss State Machine Integration
- Dialogue triggers on state changes
- Contextual messages based on boss behavior
- Integration with boss animations

### Audio Integration
- Dialogue start sound effects
- Typing sounds with pitch variation
- Volume control system

## Prompt System

### Base Prompt
Default prompt configuration:
- Role: Malevolent AI
- Personality: Cold, calculating, contemptuous
- Style: Technical terminology with menacing imagery
- Length: Maximum 6 words
- Focus: Threats and psychological manipulation

### Fallback System
Built-in fallback messages when API is unavailable:
- Pre-written threatening messages
- Varied tone and intensity
- Seamless fallback transition

## Technical Features

### Performance Optimizations
- Asynchronous API calls
- Message queuing system
- Efficient state management
- Dynamic UI updates

### Error Handling
- API connection failure recovery
- Timeout management
- Fallback message system
- Debug logging system

### Message Processing
- Queue-based message management
- Dynamic timing system
- Message cooldown control
- Display duration management

## Visual Presentation

### UI Components
- Dynamic dialogue box
- Auto-sizing background
- Configurable padding
- Maximum width constraints

### Text Effects
- Typewriter animation
- Punctuation delays
- Sound synchronization
- Color theming support

## Configuration Options

### Dialogue Settings
- Display duration: 10 seconds
- Cooldown period: 10 seconds
- Initial message toggle
- Typewriter effect toggle

### Audio Settings
- Sound volume: 0.5 (adjustable)
- Pitch variation: 0.8-1.2
- Multiple sound effect support
- Independent volume control

## Integration Requirements

### Dependencies
- TextMeshPro
- Unity UI system
- OpenAI API key storage
- Audio source component

### Scene Setup
- Boss object with proper tags
- UI canvas configuration
- Audio source assignment
- API key configuration