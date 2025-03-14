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
- Model: GPT-4o-mini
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

# Boss System Design

## Overview
The Boss is a dynamic opponent that employs a state-based AI system, spawning mechanics, and an advanced dialogue system powered by ChatGPT integration for a unique and challenging player experience.

## Core Components

### State Machine System
The boss operates using a robust state machine architecture.

#### States
1. **Idle State**
   - Base state with attack countdown timer
   - Monitors for player ball hits
   - Transitions to Attack state when timer expires
   - Transitions to Staggered state on perfect hit

2. **Attack State**
   - Handles ball spawning and throwing
   - Manages attack animations
   - Returns to Idle state after attack
   - Requires ball possession to enter

3. **Staggered State**
   - Activated when hit by perfect shots
   - Triggers damage animation
   - Applies damage to boss health
   - Times recovery period

### Boss Statistics
Managed by `BossStats` component:
- Health system with UI integration
- Ball possession tracking
- Death event handling
- Victory state management

### Spawn System
Managed by `SpawnBoss` component:
- Score-based spawn trigger
- Position management
- UI activation
- Music system integration
- Dialogue system initialization

## AI Integration

### Dialogue System
Advanced dialogue management with:
- ChatGPT integration for dynamic responses
- Typewriter text effects
- Sound effect system
- Fallback message system

#### Dialogue States
1. **Waiting**
   - Message cooldown period
   - Queue management
   - New message preparation

2. **Typing**
   - Character-by-character reveal
   - Dynamic sound effects
   - Punctuation-based timing

3. **Displaying**
   - Message duration control
   - UI scaling
   - Transition management

## Combat Mechanics

### Attack Pattern
- Timer-based attack system
- Ball spawning and throwing
- State-based decision making
- Ball possession management

### Vulnerability System
- Perfect hit detection
- Stagger state activation
- Health reduction
- Recovery timing

### Health System
- UI slider integration
- Damage calculation
- Death event broadcasting
- Victory state trigger

## Technical Features

### Animation System
Animator controller with states:
- Idle animation
- Attack animation
- Damage animation
- State transitions

### Event System
- Boss defeated event
- Health change events
- State change events
- Dialogue triggers

### Music Integration
- Boss theme music
- Dynamic music transitions
- Audio state management
- Volume control

## Visual Presentation

### UI Elements
- Health bar display
- Dialogue system
- Dynamic text sizing
- Background effects

### Visual Feedback
- State animations
- Damage effects
- Attack indicators
- Health bar updates

## Configuration Options

### Combat Settings
- Initial health value
- Attack wait time
- Stagger duration
- Spawn conditions

### Dialogue Settings
- Message display duration: 10 seconds
- Message cooldown: 10 seconds
- Typing speed: 0.05 seconds per character
- Punctuation delay: 0.2 seconds

### Audio Settings
- Typing sound effects
- Dialogue start sound
- Volume control
- Pitch variation: 0.8-1.2

## Integration Requirements

### Scene Setup
- Boss spawn point
- Ball spawn point
- UI canvas configuration
- Score threshold setting

### Dependencies
- TextMeshPro
- ChatGPT Integration
- Animation system
- Audio system

# Main Menu System Design

## Overview
The Main Menu system provides a polished user interface for game navigation, featuring smooth transitions, multiple game modes, and seamless integration with the game's state management system.

## Core Components

### MainMenuUI
Primary UI controller handling menu presentation and interaction.

#### UI Elements
- Play Button (Start Game)
- Tutorial Button
- Exit Button
- Customizable button text
- Dynamic cursor management

#### Features
- Automatic GameManager integration
- Tag-based UI identification
- Event-driven button system
- Cross-platform exit handling

### GameManager Integration

#### State Management
- Menu state tracking
- Scene transition handling
- UI fade system integration
- Game mode selection

#### UI Control
- Dynamic UI switching
- Fade transitions
- Menu-to-gameplay transitions
- Victory/Game Over state handling

## Navigation System

### Menu Flow
1. **Initial State**
   - Main menu displayed
   - Cursor enabled and visible
   - Other game elements hidden
   - Background music active

2. **Game Start**
   - Menu fade out
   - Gameplay UI fade in
   - Game elements activation
   - Cursor state management

3. **Tutorial Mode**
   - Tutorial UI activation
   - Special game settings
   - Reduced ball speed
   - Enhanced player guidance

### Return Logic
- Victory state handling
- Game Over state handling
- Menu return transitions
- Scene state reset

## Technical Features

### UI Management
- Fade manager integration
- Dynamic UI scaling
- Button state management
- Text component handling

### Scene Management
- Scene reloading system
- Persistent object handling
- Game state preservation
- Clean state transitions

### Input Handling
- Button click events
- Keyboard shortcuts
- Focus management
- Platform-specific controls

## Visual Presentation

### UI Elements
- Custom button styling
- Text configuration
- Background elements
- Transition effects

### Cursor Management
- Automatic visibility control
- Lock state handling
- Context-aware switching
- Platform-specific behavior

## Configuration Options

### Button Settings
- Customizable text
- Position configuration
- Interaction events
- Visual feedback

### Transition Settings
- Fade durations
- Animation triggers
- UI element timing
- State change delays

### Game Mode Settings
- Tutorial speed multiplier
- Initial game state
- UI visibility options
- Cursor behavior

## Integration Requirements

### Scene Setup
- Required UI elements
- Tag configuration
- Camera settings
- Audio system integration

### Dependencies
- Unity UI system
- TextMeshPro integration
- Animation system
- Scene management system

## Event System

### Button Events
- Play game trigger
- Tutorial mode trigger
- Exit application
- Menu return

### State Events
- Game start events
- Tutorial start events
- Return to menu events
- Scene reload events

## Platform Support

### Editor Integration
- Play mode handling
- Scene management
- Debug features
- Testing support

### Build Support
- Platform-specific exit handling
- Screen resolution management
- Input system adaptation
- Performance optimization