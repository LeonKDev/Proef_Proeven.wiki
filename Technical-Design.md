# ChatGPT Integration

## Overview
The ChatGPT integration is implemented through the `ChatGPTIntegration` component, which provides a bridge between Unity and OpenAI's GPT API. The system supports conversation history, asynchronous communication, and customizable parameters.

## Configuration

### API Settings
```markdown
- `apiKeyStorage`: Reference to the API key storage component
- `model`: ChatGPT model to use (default: "gpt-4o-mini")
- `endpoint`: OpenAI API endpoint URL
- `temperature`: Response creativity (0.0-1.0, default: 0.7)
- `maxTokens`: Maximum tokens per response (default: 300)
```

### Input Settings
```markdown
- `triggerKey`: Keyboard key to trigger prompt (default: K)
- `systemMessage`: Initial system context message
- `promptToSend`: Default prompt template
```

## Core Features

### Message Handling
```markdown
- Maintains conversation history
- Supports system, user, and assistant message types
- Automatic conversation management
- Event-based response system
```

### API Communication
```markdown
#### Request Format
- JSON-based communication
- Automatic header management
- Bearer token authentication
- Asynchronous web requests

#### Response Handling
- JSON deserialization
- Error handling and logging
- Response validation
- Event notification system
```

## Public Methods

### SendPromptToChatGPT
```markdown
Asynchronous method to send prompts to ChatGPT.

Parameters:
- prompt: string - The message to send to ChatGPT

Returns:
- IEnumerator for coroutine execution

Features:
- Input validation
- Request throttling
- Conversation history management
- Error handling
```

### GetLastResponse
```markdown
Retrieves the most recent ChatGPT response.

Returns:
- string: The last received response
```

### IsProcessing
```markdown
Checks if a request is currently being processed.

Returns:
- bool: True if processing, false if ready
```

### ClearConversation
```markdown
Resets the conversation history.

Features:
- Maintains system message
- Clears user and assistant messages
- Resets last response
```

## Events

### OnResponseReceived
```markdown
Event triggered when a response is received from ChatGPT.

Parameters:
- string: The received response text

Usage:
- Subscribe to receive real-time responses
- Automatically unsubscribes on component destruction
```

## Internal Classes

### Message
```markdown
Structure for API messages:
- role: string (system/user/assistant)
- content: string (message content)
```

### RequestBody
```markdown
API request structure:
- model: string
- messages: List<Message>
- temperature: float
- max_tokens: int
```

### ResponseData
```markdown
API response structure:
- choices: Array of responses
- error: Error information
```

## Integration Example

### Basic Usage
```markdown
1. Add ChatGPTIntegration component to a GameObject
2. Configure API settings in Inspector
3. Set up APIKeyStorage with valid OpenAI key
4. Subscribe to OnResponseReceived event
5. Call SendPromptToChatGPT to interact
```

### Error Handling
```markdown
The system includes comprehensive error handling:
- API key validation
- Network error detection
- Response parsing validation
- Rate limiting management
- Meaningful error logging
```

# Audio System

## Overview
The audio system is built around a robust music management system that handles dynamic music transitions, scene-based music changes, and boss encounter music triggers. The system uses Unity's AudioSource components with cross-fading capabilities and support for intro sequences.

## Core Components

### MusicManager
```markdown
### Location
`Assets/Scripts/Audio/MusicManager.cs`

### Configuration
- Implements Singleton pattern for global access
- Manages three music states: Menu, Gameplay, and Boss

#### Music Track Settings
Each music track can be configured with:
- Track name
- Main audio clip
- Optional intro clip
- Volume (0-1 range)
- Loop settings

#### Transition Settings
- Cross-fade duration (default: 1.5s)
- Boss transition time (default: 60s)
- Auto boss transition toggle

### Core Features
1. Dynamic Music System
   - Smooth cross-fading between tracks
   - Intro clip support with automatic transition to loop
   - Scene-aware music selection
   - Volume control per track

2. State Management
   - Automatic scene detection
   - Game state tracking
   - Boss encounter detection

3. Integration Points
   - GameManager event subscription
   - Scene loading hooks
   - Manual trigger support
```

### Scene Integration

```markdown
### SceneTransitionHandler
Location: `Assets/Scripts/Audio/SceneTransitionHandler.cs`

#### Features
- Scene-specific music triggering
- Menu/Game state music handling
- Manual boss music triggering
- Scene transition management
```

### Boss Music Integration

```markdown
### BossMusicTrigger
Location: `Assets/Scripts/Audio/BossMusicTrigger.cs`

#### Features
- Component-based trigger system
- Automatic trigger on start option
- Collision-based triggering
- Manual trigger method
```

## Implementation Details

### Music Track System
```markdown
#### MusicTrack Class
Properties:
- trackName: Track identifier
- clip: Main AudioClip
- volume: Track-specific volume
- loop: Loop setting
- introClip: Optional introduction segment

Usage:
- Configurable through Unity Inspector
- Supports different settings per game state
- Handles both looping and one-shot audio
```

### Audio State Management
```markdown
#### States
1. Menu State
   - Plays menu music
   - Handles scene transitions
   - Resets game state

2. Gameplay State
   - Main game music
   - Supports intro sequences
   - Automatic boss transition timing

3. Boss State
   - Enhanced boss encounter music
   - Manual or automatic triggering
   - Intro support for dramatic effect
```

### Audio Transitions
```markdown
#### Cross-Fading System
- Dual AudioSource setup
- Smooth volume interpolation
- Automatic source swapping
- Memory-efficient clip management

#### Intro Handling
- Seamless intro-to-loop transitions
- Timing synchronization
- State management during transitions
```

## Integration Examples

### Basic Usage
```markdown
1. Scene Setup:
   - Add MusicManager to main scene
   - Configure music tracks in Inspector
   - Set transition parameters

2. Boss Integration:
   - Attach BossMusicTrigger to boss object
   - Configure trigger conditions
   - Set up collision detection if needed
```

### Event System
```markdown
#### Available Events
- OnGameStarted: Triggers gameplay music
- OnReturnToMenu: Returns to menu music
- Scene transitions: Automatic music adjustment

#### Manual Control
- TriggerBossMusicManually(): Force boss music
- PlayMenuMusic(): Switch to menu music
- PlayGameplayMusic(): Start gameplay track
```

# Ball System

## Core Components

### BallController
```markdown
### Core Ball Management
Location: `Assets/Scripts/BallController.cs`

#### Configuration
- Movement Settings:
  - `baseSpeed`: Base movement velocity
  - `initialVelocityDirection`: Starting direction
  - `useRandomInitialDirection`: Random/fixed direction toggle

- Boost Settings:
  - `boostMultiplier`: Speed boost factor
  - `boostDuration`: Duration of boost effect

- Targeting Settings:
  - `curveStrength`: Direction adjustment magnitude
  - `curveResponse`: Adjustment application rate

#### Material References
- `PlayerRef`: Material when player-owned
- `BossRef`: Material when boss-owned
- `trailRenderer`: Trail effect reference

#### Properties
- Read-only access to configuration values
- Owner state tracking
- Perfect hit state management
- Reference objects (Player/Boss)
```

### BallMovementHandler
```markdown
### Movement Management
Location: `Assets/Scripts/BallMovementHandler.cs`

#### Core Features
- Rigidbody-based movement
- Horizontal plane locking
- Direction management
- Speed control
- Curving behavior

#### Methods
- `SetDirection(Vector3)`: Updates movement direction
- `ApplyVelocity()`: Applies current speed/direction
- `ApplyCurving()`: Handles homing behavior

#### Properties
- `Direction`: Current movement vector
- `CurrentSpeed`: Current velocity magnitude
```

### BallBoostHandler
```markdown
### Boost Management
Location: `Assets/Scripts/BallBoostHandler.cs`

#### Features
- Bat hit boost application
- Smooth speed decay
- Duration tracking
- Multiplier management

#### Methods
- `ApplyBatBoost(Vector3, float)`: Applies directional boost
- `HandleBoostDecay()`: Manages speed reduction

#### States
- Tracks boost duration
- Maintains initial boost speed
- Handles initialization state
```

### BallCollisionHandler
```markdown
### Collision Processing
Location: `Assets/Scripts/BallCollisionHandler.cs`

#### Features
- Collision detection and response
- Visual effect triggering
- Score generation
- Hit effects management

#### Configuration
- `hitStopDuration`: Hit pause duration
- `screenShakeStrength`: Camera shake intensity
- `sparkEffectSpeedThreshold`: Effect trigger speed

#### Effects
- Hit stop effect
- Screen shake
- Spark effects
- Score popups
```

### BallOwnerHandler
```markdown
### Ownership System
Location: `Assets/Scripts/BallOwner/BallOwnerHandler.cs`

#### Features
- Ownership state management
- Timeout system
- Visual feedback
- Material switching

#### Configuration
- `ownershipTimeoutDuration`: Auto-transfer duration

#### Methods
- `SetOwner(BallOwnerType)`: Updates ownership
- `GetCurrentOwner()`: Returns current owner
- `ResetTimer()`: Refreshes timeout
```

## Integration Systems

### BallRegistrationManager
```markdown
### Ball Management System
Location: `Assets/Scripts/BallRegistrationManager.cs`

#### Features
- Singleton pattern implementation
- Scene persistence
- Player-ball registration
- Automatic cleanup

#### Methods
- `RegisterBall(BallController)`
- `UnregisterBall(BallController)`
- `RegisterPlayer(PlayerController)`
- `UnregisterPlayer(PlayerController)`
```

## Technical Implementation

### Initialization Flow
```markdown
1. BallController Awake:
   - Component setup
   - Reference finding
   - Handler initialization

2. Component Initialization:
   - Movement handler setup
   - Boost handler configuration
   - Collision handler preparation
   - Owner handler setup

3. Registration:
   - Ball registers with BallRegistrationManager
   - Players receive ball references
   - Scene persistence setup
```

### Ball State Management
```markdown
#### States
- Movement state (direction/speed)
- Boost state (active/inactive)
- Ownership state (Player/Boss)
- Perfect hit state
- Collision state

#### State Updates
- Frame-based updates
- Physics-based updates
- Event-driven updates
- Timer-based transitions
```

### Physics Integration
```markdown
#### Movement System
- Rigidbody-based physics
- Velocity management
- Collision response
- Direction control

#### Optimization
- Horizontal plane locking
- Efficient collision checks
- Performance-aware updates
```

### Effects System
```markdown
#### Visual Feedback
- Material swapping
- Trail effects
- Spark effects
- Screen effects

#### Game Feel
- Hit stop effects
- Screen shake
- Score popups
- Sound integration
```

## Interaction Points

### Player Integration
```markdown
#### Hit Detection
- Distance-based targeting
- Perfect hit zones
- Cooldown management

#### Boost Application
- Direction calculation
- Speed multiplication
- Duration management
```

### Boss Integration
```markdown
#### Targeting
- Automatic curving
- Enhanced perfect hits
- Ownership transitions

#### Behavior Modification
- Speed adjustments
- Direction control
- Response timing
```

# Boss

## Core Components

### StateMachine
```markdown
### Core State Management
Location: `Assets/Scripts/Boss/StateMachine.cs`

#### Features
- State transition management
- State execution control
- Generic state switching

#### Key Methods
- `ChangeState<T>()`: Type-safe state transitions
- `InitiateNewState()`: State transition handling
- `CallNewState()`: State lifecycle management

#### Properties
- `CurrentState`: Active state reference
- `_inTransition`: Transition lock flag
```

### BossStats
```markdown
### Boss Statistics & Health
Location: `Assets/Scripts/Boss/BossStats.cs`

#### Configuration
- Health system with UI integration
- Ball possession tracking
- Death handling

#### Properties
- `Health`: Current boss health
- `HasBall`: Ball possession state

#### Events
- `OnBossDefeated`: Global boss defeat event

#### Methods
- `DamageBoss(int)`: Health reduction with death check
```

## State System

### Base State
```markdown
### State
Location: `Assets/Scripts/Boss/States/State.cs`

#### Lifecycle Methods
- `Enter()`: State initialization
- `Tick()`: Update loop
- `Exit()`: Cleanup
```

### Combat States

#### IdleState
```markdown
Location: `Assets/Scripts/Boss/States/IdleState.cs`

#### Features
- Attack timing management
- Perfect hit detection
- State transitions to Attack/Staggered

#### Configuration
- `currentAttackWaitTime`: Time between attacks
```

#### AttackState
```markdown
Location: `Assets/Scripts/Boss/States/AttackState.cs`

#### Features
- Ball spawning system
- Animation triggering
- Ball possession checks

#### Configuration
- `ballPrefab`: Projectile reference
- `ballSpawnPoint`: Spawn location
```

#### StaggeredState
```markdown
Location: `Assets/Scripts/Boss/States/StaggeredState.cs`

#### Features
- Stagger duration management
- Health reduction
- Recovery handling

#### Configuration
- `staggerTime`: Stagger duration
```

## Spawning System

### SpawnBoss
```markdown
Location: `Assets/Scripts/Boss/SpawnBoss.cs`

#### Features
- Score-based spawning
- Position management
- Systems initialization

#### Configuration
- `spawnScore`: Required score for spawn
- `bossSpawnPoint`: Spawn location
- `bossUI`: UI activation
- `bossDialogueSystem`: Dialogue initialization

#### Integration
- Music system connection
- Dialogue system activation
```

## Dialogue System

### BossDialogueManager
```markdown
Location: `Assets/Scripts/Boss/BossDialogueManager.cs`

#### Features
- State-based message system
- Typewriter effect
- Message queueing

#### States
- Waiting: Message cooldown
- Typing: Text animation
- Displaying: Message showing
```

## Boss Behavior Flow

### State Transitions
```markdown
1. Initial State: 
   - Starts in IdleState
   - Monitors attack timer
   - Tracks ball possession

2. Attack Phase:
   - Transitions from Idle when timer expires
   - Spawns ball projectile
   - Returns to Idle when ball is lost

3. Stagger Phase:
   - Triggered by perfect player hits
   - Applies damage
   - Times recovery period
   - Returns to Idle with ball possession
```

### Combat Mechanics
```markdown
#### Attack Pattern
- Timer-based attacks
- Ball projectile system
- Animation integration
- State-based decisions

#### Vulnerability
- Perfect hit detection
- Health reduction system
- Stagger management
- Recovery timing
```

## Technical Integration

### Animation System
```markdown
#### Triggers
- "Attack": Attack state animation
- "Damage": Stagger state animation

#### Components
- Uses child Animator component
- State-driven animations
```

### Event System
```markdown
#### Global Events
- Boss defeat notification
- Health status updates
- State transitions

#### Integration Points
- GameManager connection
- Music system triggers
- UI system updates
```

### Health System
```markdown
#### Features
- UI Slider integration
- Death sequence handling
- GameManager notification
- Scene cleanup
```

# Visual Effects System

## HitStop Effect
```markdown
### Overview
Location: `Assets/Scripts/HitStop/HitStopEffect.cs`

#### Purpose
Creates a momentary pause in gameplay for impactful hits by manipulating time scale

#### Core Features
- Time scale manipulation
- Real-time duration control
- Camera-attached functionality

#### Implementation
```csharp
public IEnumerator HitStopCoroutine(float timeToPause)
// Usage: StartCoroutine(_hitStopEffect.HitStopCoroutine(duration));
```

#### Methods
- `Pause()`: Sets time scale to 0
- `Resume()`: Restores time scale to 1
- `HitStopCoroutine(float)`: Manages pause duration

#### Integration
- Attaches to main camera
- Uses unscaled time for consistent timing
- Works with other effects systems
```

## Screen Shake
```markdown
### Overview
Location: `Assets/Scripts/HitStop/ScreenShake.cs`

#### Core Features
- Animation curve-based shaking
- Dynamic intensity control
- Position restoration
- Time-scale independent

#### Configuration
```csharp
public AnimationCurve curve;  // Controls shake intensity over time
public float duration = 1.0f; // Shake duration
```

#### Methods
- `StartScreenShake(float)`: Initiates shake with custom intensity
- `Shaking()`: Coroutine managing the shake effect

#### Technical Details
- Uses unscaledDeltaTime for consistent timing
- Random displacement within unit sphere
- Automatic position restoration
- Keyframe manipulation for intensity control
```

## Spark Effect
```markdown
### Overview
Location: `Assets/Scripts/Effects/SparkEffectHandler.cs`

#### Features
- Multiple prefab support
- Position/rotation offsetting
- Frame-based lifetime
- Random variation

#### Configuration
```markdown
Settings:
- `sparkPrefabs`: Array of spark prefab variations
- `positionOffset`: Spawn position adjustment
- `rotationOffset`: Spawn rotation adjustment
- `framesUntilDestroy`: Lifetime in frames
```

#### Methods
- `SpawnSpark(Vector3 position, Vector3 normal)`
  - Random prefab selection
  - Position/rotation calculation
  - Automatic cleanup

#### Lifecycle
1. Spawn: Random prefab at collision point
2. Orientation: Aligns with surface normal
3. Cleanup: Frame-based destruction
```

## Integration System

### Effect Triggering
```markdown
#### Collision Integration
Location: `BallCollisionHandler.cs`

1. Component Setup:
   - Auto-discovers camera container
   - Retrieves effect components
   - Initializes spark handler

2. Trigger Conditions:
   - Speed threshold checks
   - Contact point validation
   - Effect component validation

3. Effect Sequence:
   ```markdown
   On High-Speed Collision:
   1. Trigger HitStop
   2. Initiate ScreenShake
   3. Spawn Spark Effect
   4. Generate Score Popup
   ```
```

### Performance Considerations
```markdown
#### Optimization
- Frame-based destruction for sparks
- Efficient component caching
- Null checks for safety
- Reusable effect objects

#### Memory Management
- Automatic cleanup systems
- Limited concurrent effects
- Resource pooling potential
```

### Best Practices
```markdown
#### Implementation
1. Camera Setup:
   - Attach HitStop and ScreenShake to camera
   - Configure animation curves
   - Set appropriate durations

2. Spark Configuration:
   - Prepare varied prefabs
   - Set appropriate lifetimes
   - Configure offset values

3. Integration:
   - Use speed thresholds
   - Implement proper timing
   - Coordinate multiple effects
```

### Customization Points
```markdown
#### Tuning Parameters
1. HitStop:
   - Pause duration
   - Timing precision

2. ScreenShake:
   - Animation curve shape
   - Shake intensity
   - Effect duration

3. Sparks:
   - Prefab variations
   - Position offsets
   - Lifetime duration
```

# Player System

## Core Components

### Player Class
```markdown
### Core Player Hub
Location: `Assets/Scripts/Player/Player.cs`

#### Purpose
Acts as the central hub for player-related components and provides standardized access to subsystems.

#### Components
- PlayerController reference
- PlayerBatHandler reference
- Boss object reference

#### Features
- Automatic player tagging
- Component access methods
- Centralized reference management
```

### PlayerController
```markdown
### Player Input and Ball Interaction
Location: `Assets/Scripts/Player/PlayerController.cs`

#### Configuration
- Ball Interaction Settings:
  - `maxHitDistance`: Maximum ball hit range (default: 4f)
  - `perfectHitThreshold`: Distance threshold for perfect hits (default: 0.3f)
  - `normalBounceMultiplier`: Standard hit power (default: 2f)
  - `closeRangeBounceMultiplier`: Close-range hit power (default: 3.5f)

#### Ball Management
- Maintains active balls list
- Auto-registers with BallRegistrationManager
- Dynamic ball tracking
- Closest ball targeting

#### Input Handling
- E key for bat swings
- Hit detection and processing
- Perfect hit calculations
```

### PlayerBatHandler
```markdown
### Bat Management
Location: `Assets/Scripts/Player/PlayerBatHandler.cs`

#### Configuration
- Bat Properties:
  - Animation triggers
  - Hit cooldown (default: 0.5s)
  - Visual references

#### Features
- Swing animation control
- Cooldown management
- Auto-component discovery
```

### PlayerHealth
```markdown
### Health System
Location: `Assets/Scripts/Player/PlayerHealth.cs`

#### Features
- Health tracking and UI
- Damage break system
- Visual feedback on damage
- Death handling

#### Configuration
- Health value
- Damage break duration
- Damage color flash
- UI slider integration

#### Events
- Death notification
- GameManager integration
- Visual effects triggering
```

## Integration Systems

### Ball Registration System
```markdown
#### BallRegistrationManager Integration
- Automatic player registration
- Dynamic ball tracking
- Scene persistence
- Multi-ball support

#### Registration Flow
1. Player registers on start
2. Receives existing balls
3. Gets notified of new balls
4. Maintains ball references
```

## Technical Implementation

### Ball Interaction
```markdown
#### Hit Detection
1. Find closest ball in range
2. Calculate distance
3. Determine hit type (perfect/normal)
4. Apply appropriate boost

#### Perfect Hit System
- Distance-based detection
- Boss targeting calculation
- Enhanced multiplier
- Visual feedback
```

### Component Communication
```markdown
#### Inter-Component Flow
1. PlayerController receives input
2. Validates hit possibility
3. Triggers BatHandler
4. Applies ball modifications
5. Updates ownership

#### State Management
- Ball ownership tracking
- Hit cooldown system
- Animation state control
- Health status monitoring
```

## Event Systems

### Player Events
```markdown
#### Input Events
- Bat swing triggers
- Hit processing
- Movement updates

#### Health Events
- Damage processing
- Death handling
- UI updates
- Visual effects
```

## Integration Points

### GameManager Integration
```markdown
#### State Management
- Player death handling
- Victory condition checking
- Game state updates
- UI coordination

#### Visual Effects
- Hit flash system
- Death sequence
- Damage indication
```

### Ball System Integration
```markdown
#### Ball Interaction
- Movement modification
- Boost application
- Ownership changes
- Collision handling

#### Registration
- Dynamic ball tracking
- Multi-ball management
- Scene persistence
```

# Score System

## Core Components

### ScoreManager
```markdown
### Overview
Location: `Assets/Scripts/Score/ScoreManager.cs`

#### Features
- Singleton pattern implementation
- Multiple display support
- High score persistence
- Visual score popups

#### Configuration
1. UI References:
   - Primary score display
   - High score display
   - Additional score displays array
   - Additional high score displays array
   
2. Visual Effects:
   - Collision hit prefab for score popups
```

### Score Management
```markdown
#### Core Functionality
1. Score Tracking:
   - Safe score property access
   - Automatic high score updates
   - PlayerPrefs persistence
   - Formatted display (00000)

2. Display System:
   - Multiple display synchronization
   - TMPro integration
   - Dynamic updates
   - Parallel display management
```

### Score Visual Effects
```markdown
#### Popup System
Location: `Assets/Scripts/Score/DestroyScoreObject.cs`

#### Features
- Collision-based positioning
- Automatic cleanup
- Configurable lifetime
- 3D space presentation

#### Implementation
1. Popup Creation:
   - Contact point positioning
   - Score value display
   - Orientation control
   - Automatic destruction
```

## Technical Implementation

### Score Management Flow
```markdown
#### Initialization
1. Manager Setup:
   - Singleton instance creation
   - High score loading
   - Display synchronization
   - UI reference validation

#### Score Updates
1. Point Addition:
   ```markdown
   - Score increment
   - High score check
   - PlayerPrefs update
   - Display refresh
   ```

2. Display Update:
   ```markdown
   - Score formatting
   - Main display update
   - Additional displays sync
   - High score propagation
   ```
```

### Visual Feedback System
```markdown
#### Score Popup Implementation
1. Creation:
   - Contact point extraction
   - Position calculation
   - Rotation setting
   - Text value assignment

2. Lifecycle:
   - Instantiation
   - Value display
   - Timed destruction
   - Memory cleanup
```

## Integration Points

### Collision System Integration
```markdown
#### Score Generation
1. Speed-based Scoring:
   - Threshold checks
   - Multiplier calculations
   - Point value determination
   - Visual feedback triggering

2. Contact Processing:
   - Position extraction
   - Visual alignment
   - Score value display
   - Cleanup scheduling
```

### UI System Integration
```markdown
#### Display Management
1. Primary Displays:
   - Score text
   - High score text
   - Format consistency
   - Real-time updates

2. Additional Displays:
   - Array-based management
   - Synchronized updates
   - Null safety
   - Format consistency
```

## Data Persistence

### High Score System
```markdown
#### Storage Implementation
1. PlayerPrefs Usage:
   - High score storage
   - Default value handling
   - Automatic updates
   - Session persistence

2. Score Validation:
   - Comparison checks
   - Update triggering
   - Display refresh
   - Save confirmation
```

## Best Practices

```markdown
### Implementation Guidelines
1. Score Updates:
   - Use AddPoints() method
   - Check return values
   - Handle display updates
   - Validate persistence

2. Visual Effects:
   - Manage cleanup
   - Position carefully
   - Handle orientation
   - Control lifetime

3. Performance:
   - Cache components
   - Batch updates
   - Manage memory
   - Control instantiation
```

# Main Menu

## Core Components

### MainMenuUI
```markdown
### Overview
Location: `Assets/Scripts/MainMenuUI.cs`

#### Configuration
- Button References:
  - Play Button
  - Tutorial Button
  - Exit Button

#### UI Settings
- Customizable button text
  - Default Play: "START GAME"
  - Default Tutorial: "TUTORIAL" 
  - Default Exit: "EXIT"

#### Features
- Automatic tag management
- Dynamic text setup
- Cursor state control
- GameManager integration
```

### MainMenuController
```markdown
### Overview
Location: `Assets/Scripts/MainMenuController.cs`

#### Purpose
Handles menu navigation and button actions

#### Features
- Game mode selection
- Tutorial mode entry
- Application exit handling
- Memory leak prevention
```

## Integration Systems

### GameManager Integration
```markdown
### Menu State Management
- Scene-based menu showing
- UI fade transitions
- Game state tracking
- Menu return handling

#### UI Management
- Automatic UI discovery
- Tag-based referencing
- Fade effect coordination
- Multi-UI state handling
```

## Technical Implementation

### Initialization Flow
```markdown
1. Component Setup
   - Tag verification
   - Button text configuration
   - Listener attachment
   - Cursor state setup

2. UI State Management
   - Fade system integration
   - UI element visibility
   - Scene transition handling
   - State persistence
```

### Button System
```markdown
#### Event Handling
1. Play Button:
   - Starts normal game mode
   - Triggers game manager
   - Initializes game elements

2. Tutorial Button:
   - Activates tutorial mode
   - Sets tutorial parameters
   - Configures game state

3. Exit Button:
   - Platform-specific handling
   - Editor mode support
   - Clean application exit
```

### Scene Integration
```markdown
#### UI Management
1. Scene Loading:
   - Menu UI discovery
   - Element initialization
   - State reset
   - Cursor management

2. Scene Transitions:
   - UI fade handling
   - Element deactivation
   - State cleanup
   - Event broadcasting
```

## User Interface Components

### Menu Layout
```markdown
#### Elements
- Main buttons panel
- Text components
- Navigation system
- Visual feedback

#### Interaction
- Button highlighting
- Click handling
- Text updating
- State feedback
```

### Cursor Management
```markdown
#### Settings
- Visibility control
- Lock state management
- Menu interaction mode
- Game state transitions
```

## Integration Points

### Audio System
```markdown
#### Music Management
- Menu music triggering
- State-based transitions
- Scene-specific audio
- Sound effect coordination
```

### Game State System
```markdown
#### State Management
- Game mode tracking
- Tutorial state handling
- Victory state control
- Scene state persistence
```

## Best Practices

```markdown
### Implementation Guidelines
1. UI Setup:
   - Configure all button references
   - Set appropriate tags
   - Add event listeners
   - Handle cleanup

2. Scene Integration:
   - Proper tagging
   - UI hierarchy setup
   - Component references
   - Event system setup

3. Performance:
   - Event listener cleanup
   - Proper component caching
   - Efficient state management
   - Memory leak prevention
```

### Error Handling
```markdown
#### Validation
- Null reference checks
- GameManager instance verification
- Button component validation
- Event system integrity
```

# GameManager

## Core Components

### GameManager
```markdown
### Overview
Location: `Assets/Scripts/GameManager.cs`

#### Core Features
- Singleton pattern implementation
- Game state management
- Scene and UI coordination
- Event system integration
```

### State Management
```markdown
#### Game States
- Active/Inactive state tracking
- Tutorial mode state
- Victory state handling
- Application focus handling

#### Properties
- `isGameActive`: Current game state
- `isTutorialMode`: Tutorial state flag
- `isVictoryState`: Victory/Game Over state
- `tutorialBallSpeedMultiplier`: Tutorial speed modifier
```

### Events System
```markdown
#### Global Events
1. Game Events:
   - `OnGameStarted`: Game start notification
   - `OnReturnToMenu`: Menu return notification

2. Integration:
   - Music system connection
   - UI state management
   - Scene transitions
```

## Technical Implementation

### Initialization Flow
```markdown
#### Startup Sequence
1. Awake:
   - Singleton setup
   - UIFadeManager initialization
   - Scene event registration

2. Start:
   - Game element deactivation
   - Victory object hiding
   - Main menu display
   - Initial state setup
```

### Scene Management
```markdown
#### Element Discovery
1. Container Finding:
   - PlayerContainer
   - BossContainer
   - BallContainer
   - UI Elements

#### Scene Loading
- State reset handling
- Element reinitialization
- UI state management
- Cursor state control
```

### Game Mode Management

#### Normal Mode
```markdown
1. Start Game:
   - UI transition (hide menu, show gameplay)
   - Cursor locking
   - Element activation
   - Event notification
   - Animation triggering

2. Game Flow:
   - State tracking
   - Input handling
   - Victory condition monitoring
   - Death state management
```

#### Tutorial Mode
```markdown
1. Tutorial Setup:
   - UI configuration
   - Cursor visibility
   - Element activation
   - Speed modification
   - Tutorial UI display

2. Tutorial States:
   - Input guidance
   - Progress tracking
   - State transitions
```

## UI Management

### Menu System
```markdown
#### Menu States
1. Main Menu:
   - UI visibility control
   - Button interaction
   - Cursor management
   - Transition effects

2. Gameplay UI:
   - HUD management
   - State feedback
   - Victory/Death screens
```

### UI Transitions
```markdown
#### Fade System
- Smooth UI transitions
- State-based visibility
- Menu/Game/Tutorial switching
- Victory/Death screen handling
```

## Victory/Death System

### Victory Handling
```markdown
#### Victory Flow
1. Boss Defeat:
   - UI transition
   - Element deactivation
   - Victory object display
   - State update
   - Input handling

2. Death Handling:
   - UI updates
   - Game over text
   - State management
   - Return to menu option
```

## Integration Points

### Container Management
```markdown
#### Game Elements
1. Core Containers:
   - Player management
   - Boss handling
   - Ball system
   - Additional elements

2. State Control:
   - Activation/Deactivation
   - Scene persistence
   - Dynamic registration
```

### Animation System
```markdown
#### Start Animation
- Animation triggering
- Mode-specific animations
- Completion handling
- State transitions
```

## Best Practices

```markdown
### Implementation Guidelines
1. State Management:
   - Clean state transitions
   - Proper cleanup
   - Event handling
   - Error checking

2. Scene Integration:
   - Proper container setup
   - Tag management
   - UI hierarchy
   - Event registration

3. Performance:
   - Element caching
   - Efficient searches
   - Memory management
   - Event cleanup
```

# PlayerViewCone (TwoPartVisionCone)

## Overview
```markdown
### Core Features
A sophisticated dual-material vision cone system that creates a visual representation of player's view range with inner and outer boundaries.

Location: `Assets/Scripts/PlayerViewCone.cs`
Core Class: `TwoPartVisionCone`
Requirements: MeshFilter and MeshRenderer components
```

## Configuration

### Cone Settings
```markdown
#### Adjustable Parameters
- `outerRadius`: Maximum view distance (default: 4f)
- `innerRadius`: Inner boundary distance (default: 2f)
- `segments`: Mesh detail level (range: 3-100, default: 30)
- `angle`: View cone angle (range: 1-180 degrees, default: 60)

#### Materials
- `goodConeMaterial`: Material for the main view area
- `badConeMaterial`: Material for the warning/transition area
```

## Technical Implementation

### Mesh Generation
```markdown
#### Mesh Structure
1. Good Cone (Outer Frustum):
   - Generated between inner and outer radius
   - Uses primary viewing material
   - Forms the main viewing area

2. Bad Cone:
   - Inner triangle formation
   - Curved gap implementation
   - Transition/warning area visualization

#### Vertex Generation
- Calculated using polar coordinates
- Dynamic mesh updates
- Automatic normal recalculation
- Optimized triangle generation
```

### Performance Features
```markdown
#### Optimization
1. Change Detection:
   - Tracks parameter modifications
   - Only regenerates mesh when needed
   - Caches previous values

2. Mesh Management:
   - Efficient vertex reuse
   - Submesh implementation
   - Optimized triangle count
```

## Component Architecture

### Initialization
```markdown
#### Awake Process
1. Component Setup:
   - MeshFilter acquisition
   - MeshRenderer setup
   - Initial mesh generation
   - Material assignment

#### Update Cycle
- Parameter change monitoring
- Dynamic mesh regeneration
- Real-time visual updates
```

### Mesh Construction
```markdown
#### Technical Details
1. Vertex Layout:
   - Outer ring vertices
   - Inner ring vertices
   - Center point
   - Transition points

2. Triangle Generation:
   - Frustum triangulation
   - Gap area triangulation
   - Inner triangle formation
```

## Visual Implementation

### Material System
```markdown
#### Dual Material Setup
1. Good Cone Area:
   - Primary viewing zone
   - Clear visibility indication
   - Outer-to-inner gradient support

2. Bad Cone Area:
   - Warning/transition zone
   - Visual feedback area
   - Gap visualization
```

### Geometry Features
```markdown
#### Mesh Details
1. Structure:
   - Seamless dual-mesh integration
   - Dynamic vertex positioning
   - Smooth transitions

2. Gap Implementation:
   - Calculated transition space
   - Smooth boundary definition
   - Visual separation
```

## Best Practices

```markdown
### Implementation Guidelines
1. Setup:
   - Attach to player object
   - Configure materials
   - Adjust view parameters
   - Set appropriate layer masks

2. Performance:
   - Use appropriate segment count
   - Monitor mesh updates
   - Optimize material properties

3. Visual Quality:
   - Balance segment count
   - Configure appropriate materials
   - Adjust gap size for clarity
```

## Integration Points

### Unity Integration
```markdown
#### Component Requirements
- MeshFilter
- MeshRenderer
- Appropriate materials
- Proper transform setup

#### Scene Setup
- Player hierarchy placement
- Material assignment
- Collision layer configuration
```

# ResolutionManager

## Overview
```markdown
### Core Features
A resolution management system that handles screen resolution settings and aspect ratio maintenance in Unity.

Location: `Assets/Scripts/ResolutionManager.cs`
Core Class: `ResolutionManager`
```

## Configuration

### Resolution Settings
```markdown
#### Adjustable Parameters
- `targetWidth`: Desired screen width (default: 1920)
- `targetHeight`: Desired screen height (default: 1080)
- `maintainAspectRatio`: Toggle aspect ratio preservation (default: true)
```

## Technical Implementation

### Resolution Management
```markdown
#### Core Functions
1. SetResolution():
   - Sets initial target resolution
   - Handles aspect ratio calculations
   - Maintains screen proportions
   - Applies optimal scaling

2. UpdateResolution():
   - Public method for runtime updates
   - Allows dynamic resolution changes
   - Maintains settings consistency
```

### Aspect Ratio Handling
```markdown
#### Calculation Process
1. Target Aspect Ratio:
   - Calculates from target dimensions
   - Compares with screen dimensions
   - Determines scaling approach

2. Scaling Logic:
   - Width-based scaling
   - Height-based scaling
   - Dynamic adjustment based on screen size
```

## Runtime Behavior

### Initialization
```markdown
#### Startup Process
1. Component Start:
   - Automatic resolution setup
   - Initial aspect ratio calculation
   - Screen configuration

2. Runtime Updates:
   - Dynamic resolution changes
   - Maintains aspect ratio settings
   - Preserves visual consistency
```

### Screen Scaling
```markdown
#### Scaling Algorithm
1. Width Priority:
   - Calculates height scale
   - Maintains width consistency
   - Adjusts height accordingly

2. Height Priority:
   - Calculates width scale
   - Maintains height consistency
   - Adjusts width accordingly
```

## Integration Points

### Unity Integration
```markdown
#### Component Setup
1. GameObject Requirements:
   - Attach to any persistent GameObject
   - Single instance per scene
   - Early execution order

2. Scene Integration:
   - Works with all camera setups
   - Compatible with UI scaling
   - Canvas resolution independence
```

## Best Practices

```markdown
### Implementation Guidelines
1. Setup:
   - Set appropriate target resolution
   - Configure aspect ratio preference
   - Consider platform differences

2. Runtime:
   - Use UpdateResolution() for changes
   - Monitor performance impact
   - Handle resolution switches gracefully

3. Platform Considerations:
   - Account for different screen sizes
   - Handle fullscreen transitions
   - Consider mobile devices
```

### Usage Examples
```markdown
#### Common Scenarios
1. Fixed Resolution:
   - Set maintainAspectRatio = false
   - Define exact target dimensions
   - Use for specific display requirements

2. Flexible Resolution:
   - Set maintainAspectRatio = true
   - Define preferred dimensions
   - Allow automatic scaling
```

## Performance Considerations
```markdown
### Optimization
1. Resolution Changes:
   - Minimize runtime changes
   - Batch resolution updates
   - Consider frame timing

2. Scaling Operations:
   - Efficient aspect calculations
   - Minimal recalculation
   - Smart update timing
```