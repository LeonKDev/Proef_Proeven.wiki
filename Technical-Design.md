# Ball Movement System Documentation

## Overview

The Ball Movement System is a modular, component-based system that handles the movement, collision, and boost mechanics of a ball in the game. The system follows a modular design pattern where specialized handlers manage different aspects of the ball's behavior.

## Core Components

### BallController

`BallController` is the central coordination script that manages all aspects of ball behavior.

#### Key Properties
- **Movement Settings**: Base speed
- **Boost Settings**: Multiplier and duration
- **Bat Interaction**: References to bat and player objects, bounce multipliers
- **Curving Behavior**: Strength and response parameters

#### Functions
- Initializes and coordinates all ball handler components
- Handles player input for bat hits
- Provides access to configuration settings via properties
- Returns information about collisions

```csharp
// Usage example
BallController ballController = gameObject.AddComponent<BallController>();
GameObject lastHitObject = ballController.GetLastCollidedObject();
```

### BallMovementHandler

`BallMovementHandler` manages the ball's directional movement and velocity.

#### Key Features
- Maintains and applies movement direction and speed
- Keeps movement restricted to the horizontal plane
- Handles physics-based velocity changes
- Implements curving effects toward player/bat

#### Functions
- `Initialize`: Sets up handler with controller reference
- `SetDirection`: Changes the ball's direction vector
- `ApplyVelocity`: Updates rigidbody velocity
- `ApplyCurving`: Gradually curves the ball's path toward a target

```csharp
// Usage example
BallMovementHandler movementHandler = GetComponent<BallMovementHandler>();
movementHandler.SetDirection(Vector3.forward);
Debug.Log($"Current Speed: {movementHandler.CurrentSpeed}");
```

### BallBoostHandler

`BallBoostHandler` manages temporary speed boosts when the ball is hit.

#### Key Features
- Applies speed multiplier on bat hit
- Handles gradual speed decay back to base speed
- Works with the movement handler to apply boosted velocity

#### Functions
- `Initialize`: Sets up handler with controller reference
- `ApplyBatBoost`: Increases speed and sets direction
- `HandleBoostDecay`: Gradually reduces speed over time

```csharp
// Usage example
BallBoostHandler boostHandler = GetComponent<BallBoostHandler>();
boostHandler.ApplyBatBoost(Vector3.forward, 2.0f);
```

### BallCollisionHandler

`BallCollisionHandler` processes collisions and triggers with other objects.

#### Key Features
- Detects and responds to physics collisions
- Reflects the ball's direction based on collision normals
- Tracks the most recent object the ball collided with

#### Functions
- `Initialize`: Sets up handler with controller reference
- `GetLastCollidedObject`: Returns the most recent collision object
- Handles both OnCollisionEnter and OnTriggerEnter events

```csharp
// Usage example
BallCollisionHandler collisionHandler = GetComponent<BallCollisionHandler>();
GameObject lastCollidedObject = collisionHandler.GetLastCollidedObject();
```

## Ownership System

The `BallOwnerHandler` tracks which game entity (Player or Boss) currently "owns" the ball. This information can be used by other systems to determine scoring, AI behavior, or other gameplay mechanics.

### BallOwner Enum
- `None`: Ball is not owned by any entity
- `Player`: Ball is owned by the player
- `Boss`: Ball is owned by the boss entity

## Integration with Other Systems

- **Bat Interaction**: Works with `BatRotation` to handle player input and hit direction
- **Player Controls**: Responds to player input for hitting the ball
- **Visual Effects**: Can be extended to trigger effects on collisions and boosts
- **Sound Effects**: Can be connected to an audio system for collision sounds

## Usage Notes

1. Attach `BallController` to a GameObject with a Rigidbody component
2. The controller will automatically add the required handler components
3. Configure settings in the Inspector to adjust movement behavior
4. Listen for events or query the controller for state information as needed
5. For directional hits, use player/bat forward direction with `ApplyBatBoost`