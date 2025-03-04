# Ball Movement System Documentation

## Overview

The Ball Movement System is a collection of scripts that handle the physics, movement, and interaction of the ball in the game. The system includes both a legacy monolithic approach (`BallMovement`) and a more modular component-based design with specialized handlers for different aspects of ball behavior.

## Scripts

### 1. BallMovement (Legacy Implementation)

The original implementation that handles all ball behavior in a single class.

#### Features
- Controls basic movement with configurable base speed
- Handles boost mechanics with duration and multipliers
- Manages collisions and reflection
- Implements bat interaction with varying bounce multipliers based on distance
- Applies curving effects toward the player/bat
- Keeps the ball movement restricted to the horizontal plane

#### Inspector Properties
- **Base Speed**: Normal movement speed of the ball
- **Boost Multiplier**: Multiplier applied to speed when hit
- **Boost Duration**: How long the speed boost lasts
- **Bat Object**: Reference to the player's bat
- **Normal/Close Range Bounce Multipliers**: Control the strength of hits at different distances
- **Curve Strength/Response**: Control how much the ball curves toward the player

#### Usage
```csharp
// Add to a GameObject with a Rigidbody
gameObject.AddComponent<BallMovement>();
```

### 2. BallController

The main controller script in the modular approach that coordinates all ball behavior.

#### Features
- Manages all ball handler components
- Centralizes configuration settings
- Handles player input for bat hits
- Provides properties for accessing settings from handlers

#### Inspector Properties
Similar to BallMovement, with additional reference to the player object

#### Usage
```csharp
// Add to a GameObject, other required components will be added automatically
BallController controller = gameObject.AddComponent<BallController>();
```

### 3. BallMovementHandler

Handles the directional movement and velocity of the ball.

#### Features
- Maintains and applies movement direction and speed
- Keeps movement restricted to the horizontal plane
- Handles physics-based velocity changes
- Implements curving effects toward player/bat

#### Methods
- `Initialize(BallController)`: Sets up the handler
- `SetDirection(Vector3)`: Changes the ball's direction vector
- `ApplyVelocity()`: Updates rigidbody velocity

### 4. BallBoostHandler

Manages temporary speed boosts when the ball is hit.

#### Features
- Applies speed multiplier on bat hit
- Handles gradual speed decay back to base speed
- Works with the movement handler to apply boosted velocity

#### Methods
- `Initialize(BallController, BallMovementHandler)`: Sets up the handler
- `ApplyBatBoost(Vector3, float)`: Increases speed and sets direction
- `HandleBoostDecay()`: Gradually reduces speed over time

### 5. BallCollisionHandler

Processes collisions and triggers with other objects.

#### Features
- Detects and responds to physics collisions
- Reflects the ball's direction based on collision normals
- Tracks the most recent object the ball collided with

#### Methods
- `Initialize(BallController, BallMovementHandler)`: Sets up the handler
- `GetLastCollidedObject()`: Returns the most recent collision object

### 6. BallOwnerHandler

Tracks which entity currently "owns" the ball.

#### Features
- Uses the BallOwner enum to track ownership state
- Provides methods to get the current owner

#### Enum Values
- `None`: Ball is not owned by any entity
- `Player`: Ball is owned by the player
- `Boss`: Ball is owned by the boss entity

## Integration with Other Systems

- Works with `BatRotation` for calculating hit direction
- Can be integrated with `HitStopEffect` for juicy hit feedback
- Can be integrated with `ScreenShake` for impact effects

## Best Practices

1. Use `BallController` for new implementations (preferred over legacy `BallMovement`)
2. Access settings through the controller rather than modifying handler values directly
3. Use the event system to listen for changes in ball state
4. Leverage the `GetLastCollidedObject()` method for detecting important collisions

# ChatGPT Integration Documentation

## Overview

The `ChatGPTIntegration` component provides a bridge between your Unity application and OpenAI's ChatGPT API. It allows you to send prompts to the ChatGPT model and receive generated responses, enabling AI-driven interactions, dialogue, narrative elements, or game logic.

## Key Features

- Send prompts to ChatGPT and receive responses asynchronously
- Configure API parameters like model type, temperature, and token limits
- Maintain conversation history for context-aware responses
- Trigger requests via keyboard shortcuts or programmatically
- Handle API errors gracefully
- Event-based notification system

## Setup Instructions

### Prerequisites
1. An OpenAI account with API access
2. An API key from the OpenAI platform

### Configuration Steps
1. Create an `APIKeyStorage` scriptable object asset (Right-click → Create → Config → API Key Storage)
2. Enter your OpenAI API key in the created asset
3. Add the `ChatGPTIntegration` component to a GameObject in your scene
4. Assign the `APIKeyStorage` object to the component in the Inspector
5. Configure desired model parameters and system prompt
6. Implement response handling using the event system

## Inspector Settings

### API Configuration
- **API Key Storage**: Reference to a scriptable object containing your OpenAI API key
- **Model**: The ChatGPT model to use (default: "gpt-4o-mini")
- **Endpoint**: API endpoint URL (default: "https://api.openai.com/v1/chat/completions")
- **Temperature**: Controls randomness of responses (0.0-1.0)
- **Max Tokens**: Maximum number of tokens in the response

### Input Settings
- **Trigger Key**: Keyboard key that triggers sending the prompt
- **Prompt to Send**: The text prompt to send to ChatGPT

### System Message
- Optional message that sets the context for the conversation with the AI

## Usage Examples

### Subscribing to Responses

```csharp
using UnityEngine;

public class AIDialogueManager : MonoBehaviour
{
    [SerializeField] private ChatGPTIntegration chatGPT;
    
    private void Start()
    {
        // Subscribe to ChatGPT responses
        if (chatGPT != null)
        {
            chatGPT.OnResponseReceived += HandleAIResponse;
        }
    }
    
    private void HandleAIResponse(string response)
    {
        // Process the AI response (e.g., display in UI, trigger game events)
        Debug.Log("AI says: " + response);
    }
    
    private void OnDestroy()
    {
        // Always unsubscribe to prevent memory leaks
        if (chatGPT != null)
        {
            chatGPT.OnResponseReceived -= HandleAIResponse;
        }
    }
}
```

### Sending a Custom Prompt

```csharp
public void AskAIAboutPlayer(string playerName, int playerLevel)
{
    string customPrompt = $"The player {playerName} is at level {playerLevel}. " +
                         "Generate a personalized game tip that would be helpful at this stage.";
    
    StartCoroutine(chatGPT.SendPromptToChatGPT(customPrompt));
}
```

### Checking Processing Status

```csharp
public void TryToSendPrompt(string prompt)
{
    if (!chatGPT.IsProcessing())
    {
        StartCoroutine(chatGPT.SendPromptToChatGPT(prompt));
    }
    else
    {
        Debug.Log("AI is still thinking, please wait...");
    }
}
```

## Best Practices

1. **API Key Security**: Never commit API keys to version control. Use the APIKeyStorage asset with appropriate .gitignore rules
2. **Rate Limiting**: Be mindful of API usage limits and costs
3. **Error Handling**: Always check for null references and handle API errors gracefully
4. **Context Management**: Clear conversation history when starting new topics to maintain relevance
5. **Performance**: Consider using responses asynchronously to avoid blocking the main thread
6. **UI Feedback**: Show loading indicators when `IsProcessing()` returns true

## Advanced Usage

### Conversation Memory

The component maintains conversation history for context-aware responses. To reset this:

```csharp
chatGPT.ClearConversation();
```

### System Message Configuration

The system message helps set the AI's behavior. Example configurations:

- For a game narrator: "You are an epic fantasy narrator. Describe game events in a dramatic, vivid style."
- For a quest giver: "You are a medieval tavern keeper who gives cryptic quests. Be mysterious but helpful."
- For an enemy AI: "You are a villainous AI. Taunt the player with threats about their impending defeat."

## Troubleshooting

- **Empty Responses**: Check your API key is valid and your prompt is clear
- **API Errors**: Monitor the console for specific error messages from the OpenAI API
- **Performance Issues**: Reduce max_tokens or temperature for faster responses

## Security Considerations

- Store API keys securely and exclude them from version control