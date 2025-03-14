I'll analyze all the scripts and create a detailed markdown documentation of their functionality. Let me first search for and gather information about all the scripts.I'll create a comprehensive markdown documentation of all the scripts. Let me analyze each main system and its components.

# Unity Game Technical Documentation

## 1. Core Management Systems

### GameManager
- **Purpose**: Central game state and scene management
- **Key Components**:
  - Game State Management:
    - `isGameActive`: Controls active gameplay state
    - `isTutorialMode`: Manages tutorial mode state
    - `isVictoryState`: Handles victory conditions
  - Core Methods:
    - `StartGame()`: Initiates normal gameplay
    - `StartTutorial()`: Starts tutorial mode
    - `ReturnToMainMenu()`: Handles menu transitions
    - `HandleBossDefeated()`, `HandlePlayerDeath()`: Manages game end states
  - Event System:
    - `OnGameStarted`: Triggered when game begins
    - `OnReturnToMenu`: Fired when returning to menu

### TutorialManager
- **Purpose**: Manages tutorial flow and UI guidance
- **Features**:
  - Tutorial UI element control
  - Interactive guidance system
  - Tutorial-specific game state management

## 2. Ball System

### BallController
- **Purpose**: Core ball behavior management
- **Properties**:
  - `BaseSpeed`: Base movement speed
  - `BoostMultiplier`: Speed boost factor
  - `BoostDuration`: Duration of speed boosts
  - `CurveStrength`, `CurveResponse`: Ball trajectory control
- **Features**:
  - Owner system (Player/Boss switching)
  - Dynamic material changes based on owner
  - Trail renderer management

### BallMovementHandler
- **Purpose**: Handles ball physics and movement
- **Key Methods**:
  - `Initialize()`: Sets up movement parameters
  - `ApplyVelocity()`: Updates ball velocity
  - Direction and speed management

### BallCollisionHandler
- **Purpose**: Processes ball collisions and effects
- **Features**:
  - Collision detection and response
  - Hit effects triggering (screen shake, hit stop)
  - Score generation on impacts
  - Spark effect management

## 3. Boss System

### BossStats
- **Purpose**: Boss health and state management
- **Properties**:
  - `Health`: Current boss health
  - `HasBall`: Ball possession state
- **Methods**:
  - `DamageBoss()`: Handles damage application
  - Boss defeat event management

### BossDialogueManager
- **Purpose**: Manages boss dialogue and taunts
- **Features**:
  - Dynamic dialogue system
  - Typewriter text effect
  - ChatGPT integration for dialogue
  - Sound effects for typing
- **States**:
  - Waiting
  - Displaying
  - Typing

### StateMachine & States
- **Components**:
  - `IdleState`: Default boss behavior
  - `AttackState`: Offensive actions
  - `StaggeredState`: Vulnerable state
- **Base Class**: `State`
  - Abstract methods: `Enter()`, `Tick()`
  - State transition management

## 4. Player System

### PlayerController
- **Purpose**: Player input and interaction management
- **Features**:
  - Ball targeting system
  - Hit distance calculations
  - Perfect hit mechanics
- **Key Values**:
  - `maxHitDistance`: Maximum hitting range
  - `perfectHitThreshold`: Perfect hit detection range
  - `bounceMultipliers`: Different power levels based on hit type

### PlayerBatHandler
- **Purpose**: Manages bat swinging mechanics
- **Features**:
  - Swing animation control
  - Hit detection
  - Interaction with ball system

## 5. UI System

### MainMenuUI
- **Purpose**: Main menu interface management
- **Components**:
  - Play button
  - Tutorial button
  - Exit button
- **Features**:
  - Button text customization
  - Event handling for menu actions

### UIFadeManager
- **Purpose**: Smooth UI transitions
- **Features**:
  - Fade in/out effects
  - Multiple UI panel management
  - Transition timing control

## 6. Effects System

### SparkEffectHandler
- **Purpose**: Visual impact effects management
- **Features**:
  - Multiple spark prefab variants
  - Position and rotation offset control
  - Automatic cleanup

### HitStop Effect
- **Purpose**: Creates dramatic pause on impacts
- **Methods**:
  - `Pause()`: Freezes time
  - `Resume()`: Restores time
  - `HitStopCoroutine()`: Manages effect duration

## 7. Audio System

### MusicManager
- **Purpose**: Game music management
- **Features**:
  - Three distinct music states:
    - Menu music
    - Gameplay music
    - Boss music
  - Smooth cross-fading
  - Scene-based music switching
- **Methods**:
  - `PlayMenuMusic()`
  - `PlayGameplayMusic()`
  - `PlayBossMusic()`
  - `TriggerBossMusicManually()`

## 8. Score System

### ScoreManager
- **Purpose**: Score tracking and display
- **Features**:
  - High score persistence
  - Multiple score displays
  - Score popup effects
- **Methods**:
  - `AddPoints()`: Updates score
  - `InstantiateScoreObject()`: Creates score popups
  - `UpdateAllScoreDisplays()`: Refreshes UI

## 9. Resolution System

### ResolutionManager
- **Purpose**: Screen resolution handling
- **Features**:
  - Resolution setting management
  - Display mode control
  - Settings persistence

This technical documentation covers all major systems and their interactions in the game. Each system is designed to be modular while maintaining clear communication channels with other systems through events and direct method calls.