## Ball System

The ball system is a modular implementation that handles ball movement, collision, and boost effects. It consists of several interconnected components:

### BallController
`BallController` is the main controller class that manages other ball-related components.

#### Properties & Settings
- **Movement Settings**
  - `baseSpeed`: Base movement speed (default: 5f)
  
- **Boost Settings**
  - `boostMultiplier`: Multiplier applied during boost (default: 3f)
  - `boostDuration`: Duration of boost effect in seconds (default: 0.5f)
  
- **Bat Interaction**
  - `batObject`: Reference to the bat GameObject
  - `playerObject`: Reference to the player GameObject
  - `normalBounceMultiplier`: Multiplier for standard distance hits (default: 2f)
  - `closeRangeBounceMultiplier`: Multiplier for close-range hits (default: 3.5f)
  
- **Curving Behavior**
  - `curveStrength`: Strength of the curving effect (default: 0.02f)
  - `curveResponse`: Speed of the curve adjustment (default: 2f)

#### Methods
- `Awake()`: Adds and initializes all required components
- `Start()`: Initializes handlers
- `Update()`: Checks for bat hit input ('E' key)
- `GetLastCollidedObject()`: Returns the last GameObject the ball collided with

### BallMovementHandler
`BallMovementHandler` handles movement, velocity, and direction of the ball.

#### Properties
- `Direction`: Current direction vector (read-only)
- `CurrentSpeed`: Current speed value (get/set)

#### Methods
- `Initialize(BallController controller)`: Sets up the movement handler with controller reference
- `SetDirection(Vector3 newDirection)`: Sets a new movement direction
- `ApplyVelocity()`: Applies current speed and direction to the rigidbody
- `ApplyCurving()`: Makes the ball curve toward the target (player or bat)

### BallCollisionHandler
`BallCollisionHandler` manages collision responses and tracking.

#### Methods
- `Initialize(BallController controller, BallMovementHandler movementHandler)`: Sets up references
- `OnCollisionEnter(Collision collision)`: Handles physics collisions and reflects the ball
- `OnTriggerEnter(Collider other)`: Registers trigger interactions
- `GetLastCollidedObject()`: Returns the most recent object the ball collided with

### BallBoostHandler
`BallBoostHandler` handles temporary speed increases.

#### Methods
- `Initialize(BallController controller, BallMovementHandler movementHandler)`: Sets up references
- `ApplyBatBoost(Vector3 direction, float bounceMultiplier)`: Boosts the ball in the specified direction
- `HandleBoostDecay()`: Gradually reduces boost effect over time

### BallOwnerHandler
`BallOwnerHandler` tracks ball ownership.

#### Properties
- `ballOwner`: Current owner enum (None, Player, Boss)

#### Methods
- `GetCurrentBallOwner()`: Returns the current ball owner

### Usage Example
```csharp
// Add a BallController component to a GameObject
BallController ballController = gameObject.AddComponent<BallController>();

// Assign references in the Inspector
// - batObject 
// - playerObject

// The controller will automatically create and initialize other components
```

---

## ChatGPT Integration

`ChatGPTIntegration` provides an interface to OpenAI's ChatGPT API directly from Unity.

### Features
- Send prompts to ChatGPT and receive responses
- Maintain conversation history
- Configurable API parameters
- Event-based response handling

### Configuration
- **API Configuration**
  - `apiKeyStorage`: ScriptableObject containing the OpenAI API key
  - `model`: ChatGPT model to use (default: "gpt-4o-mini")
  - `endpoint`: API endpoint URL
  - `temperature`: Response randomness (0.0-1.0)
  - `maxTokens`: Maximum response length

- **Input Settings**
  - `triggerKey`: Key that triggers sending the prompt (default: K)
  - `promptToSend`: Default prompt text to send

- **System Message**
  - `systemMessage`: Optional system message to establish assistant behavior

### Events
- `OnResponseReceived`: Event fired when a response is received from the API

### Methods
- `SendPromptToChatGPT(string prompt)`: Coroutine that sends a prompt to the API
- `GetLastResponse()`: Returns the most recent response
- `IsProcessing()`: Returns whether a request is currently being processed
- `ClearConversation()`: Clears the conversation history

### Setting Up
1. Create an `APIKeyStorage` ScriptableObject:
   ```csharp
   // Create via Assets > Create > Config > API Key Storage
   // Then enter your OpenAI API key in the inspector
   ```

2. Add the `ChatGPTIntegration` component to a GameObject
3. Assign the API key storage asset in the inspector
4. Configure desired settings

### Important Note
- The API key storage asset is excluded from Git via the .gitignore file to protect sensitive information

### Usage Example
```csharp
// Reference to the ChatGPTIntegration component
[SerializeField] private ChatGPTIntegration chatGPT;

// Subscribe to the response event
void OnEnable()
{
    chatGPT.OnResponseReceived += HandleResponse;
}

void OnDisable() 
{
    chatGPT.OnResponseReceived -= HandleResponse;
}

// Send a prompt programmatically
void SendCustomPrompt(string customPrompt)
{
    StartCoroutine(chatGPT.SendPromptToChatGPT(customPrompt));
}

// Handle the response
void HandleResponse(string response)
{
    Debug.Log("ChatGPT says: " + response);
}
```

---

## HitStop Effect

`HitStopEffect` provides a time-freeze effect that emphasizes impactful moments in gameplay.

### Features
- Temporarily freezes game time to create impact
- Configurable duration
- Works with Unity's Time.timeScale

### Methods
- `Pause()`: Sets Time.timeScale to 0, pausing the game
- `Resume()`: Sets Time.timeScale back to 1, resuming normal time flow
- `HitStopCoroutine(float timeToPause)`: Coroutine that pauses time for the specified duration

### Setup
1. Attach the `HitStopEffect` script to the Main Camera
2. Reference the component where you want to trigger the effect

### Usage Example
```csharp
// Reference to the HitStopEffect component
[SerializeField] private HitStopEffect hitStopEffect;

// Trigger a hit stop effect (e.g., on powerful collision)
void OnPowerfulCollision()
{
    // Pause for 0.1 seconds
    StartCoroutine(hitStopEffect.HitStopCoroutine(0.1f));
}
```

### Important Notes
- Uses `WaitForSecondsRealtime` to ensure the timer works even when time is paused
- Should be used sparingly for significant moments (collisions, hits, etc.)
- Different collision types should use different pause durations for varied effects

---

## ScreenShake Effect

`ScreenShake` provides camera shake effects to enhance impact moments.

### Features
- Camera shake with configurable intensity and duration
- Uses an Animation Curve for fine-tuned control over shake intensity over time
- Can be triggered from any script

### Properties
- `start`: Boolean flag to trigger the shake effect
- `curve`: Animation curve defining shake intensity over time
- `duration`: Duration of the shake effect in seconds

### Methods
- `StartScreenShake(float shakeAmount)`: Configures and triggers the screen shake
- `Shaking()`: Coroutine that handles the actual screen shake animation

### Setup
1. Attach the `ScreenShake` script to the Main Camera
2. Create an Animation Curve in the Inspector with at least 2 keyframes
3. Reference the component where you want to trigger the effect

### Usage Example
```csharp
// Reference to the ScreenShake component
[SerializeField] private ScreenShake screenShake;

// Trigger screen shake with different intensities based on impact
void OnCollision(Collision collision)
{
    float impactForce = collision.impulse.magnitude;
    
    // Convert impact force to appropriate shake amount
    float shakeAmount = impactForce * 0.01f;
    
    // Clamp to reasonable values
    shakeAmount = Mathf.Clamp(shakeAmount, 0.1f, 1.0f);
    
    // Trigger the screen shake
    screenShake.StartScreenShake(shakeAmount);
}
```

### Implementation Notes
- The effect uses `Random.insideUnitSphere` to create the shake motion
- The original camera position is stored and restored when the effect completes
- The second keyframe in the animation curve is modified by code to set the shake intensity