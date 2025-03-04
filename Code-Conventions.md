## Overview

This document outlines the standard C# coding conventions used in Unity projects. Following these conventions ensures code consistency, readability, and maintainability across the team.

## Naming Conventions

### General Rules

- Use **PascalCase** for class names, method names, properties, and namespaces
- Use **camelCase** for local variables, method parameters, and private fields
- Use **ALL_CAPS** with underscores for constants
- Be descriptive with names, avoiding abbreviations unless widely understood

### Variables and Fields

```csharp
// Private fields - use camelCase with underscore prefix
private int _health;
private float _movementSpeed;

// Public fields - use PascalCase (avoid public fields when possible, use properties)
public int Health;
public float MovementSpeed;

// Constants - use ALL_CAPS with underscores
private const int MAX_HEALTH = 100;
public const float GRAVITY_FORCE = 9.81f;

// Static fields - follow same convention based on access level
private static int _instanceCount;
public static int InstanceCount;

// Properties - use PascalCase
public int Health { get; private set; }
public float MovementSpeed { get; set; }
```

### Classes and Interfaces

```csharp
// Classes - PascalCase, nouns or noun phrases
public class PlayerController : MonoBehaviour
{
    // Class code
}

// Interfaces - PascalCase with "I" prefix
public interface IDamageable
{
    void TakeDamage(float amount);
}

// Enums - PascalCase, singular noun for enum name, plural if representing flags
public enum GameState
{
    MainMenu,
    Playing,
    Paused,
    GameOver
}

// Flags enum
[System.Flags]
public enum CollisionLayers
{
    None = 0,
    Player = 1 << 0,
    Enemy = 1 << 1,
    Environment = 1 << 2,
    Projectile = 1 << 3
}
```

### Methods and Functions

```csharp
// Methods - PascalCase, verb or verb phrases
public void ApplyDamage(float damageAmount)
{
    // Implementation
}

// Event handlers - use EventHandler naming pattern
private void OnCollisionEnter(Collision collision)
{
    // Implementation
}

// Coroutines - PascalCase with Coroutine or Routine suffix
private IEnumerator SpawnEnemiesRoutine()
{
    // Implementation
    yield return null;
}
```

### Unity Specific Naming

```csharp
// Unity Messages - use Unity's exact naming
private void Awake()
{
    // Called when script instance is loaded
}

private void Start()
{
    // Called before first frame update
}

private void Update()
{
    // Called every frame
}

private void FixedUpdate()
{
    // Called every fixed framerate frame
}

private void OnEnable()
{
    // Called when object becomes enabled and active
}

// UI event handlers - naming pattern for clarity
public void OnStartButtonClicked()
{
    // Implementation
}
```

## Code Organization and Structure

### Script Structure

Unity scripts should generally follow this order:

1. Field declarations (serialized fields first)
2. Properties
3. Unity event functions (Awake, Start, Update, etc.)
4. Public methods
5. Private methods
6. Coroutines
7. Nested classes

Example:

```csharp
public class PlayerController : MonoBehaviour
{
    // 1. Field declarations
    [SerializeField] private float _moveSpeed = 5f;
    private Rigidbody _rigidbody;
    
    // 2. Properties
    public bool IsMoving { get; private set; }
    
    // 3. Unity event functions
    private void Awake()
    {
        _rigidbody = GetComponent<Rigidbody>();
    }
    
    private void Start()
    {
        Initialize();
    }
    
    private void Update()
    {
        HandleInput();
    }
    
    private void FixedUpdate()
    {
        ApplyMovement();
    }
    
    // 4. Public methods
    public void TakeDamage(int amount)
    {
        // Implementation
    }
    
    // 5. Private methods
    private void Initialize()
    {
        // Implementation
    }
    
    private void HandleInput()
    {
        // Implementation
    }
    
    private void ApplyMovement()
    {
        // Implementation
    }
    
    // 6. Coroutines
    private IEnumerator RespawnRoutine()
    {
        // Implementation
        yield return null;
    }
    
    // 7. Nested classes
    [System.Serializable]
    private class PlayerStats
    {
        public int Health;
        public int Mana;
    }
}
```

### Namespace Usage

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

namespace YourGameName.PlayerSystem
{
    public class PlayerController : MonoBehaviour
    {
        // Implementation
    }
}
```

## Unity-Specific Conventions

### SerializeField Usage

```csharp
// Use SerializeField for inspector exposed private fields
[SerializeField] private float _moveSpeed = 5f;
[SerializeField] private GameObject _projectilePrefab;

// For arrays/lists that should appear in the inspector
[SerializeField] private Enemy[] _enemyPrefabs;

// To organize the inspector
[Header("Movement Settings")]
[SerializeField] private float _moveSpeed = 5f;
[SerializeField] private float _jumpForce = 10f;

[Header("Combat Settings")]
[SerializeField] private float _attackDamage = 10f;

// Add tooltips for clarity
[Tooltip("Base movement speed in units per second")]
[SerializeField] private float _moveSpeed = 5f;

// Range limiters for numeric values
[Range(0f, 100f)]
[SerializeField] private float _health = 100f;
```

### Component Caching

```csharp
// Cache components in Awake for best performance
private Rigidbody _rigidbody;
private Animator _animator;

private void Awake()
{
    // Cache component references
    _rigidbody = GetComponent<Rigidbody>();
    _animator = GetComponent<Animator>();
}
```

### Coroutines

```csharp
// Starting coroutines
private Coroutine _currentSpawnRoutine;

private void StartSpawning()
{
    // Stop existing coroutine if running
    if (_currentSpawnRoutine != null)
    {
        StopCoroutine(_currentSpawnRoutine);
    }
    
    // Start and store reference
    _currentSpawnRoutine = StartCoroutine(SpawnRoutine());
}

private IEnumerator SpawnRoutine()
{
    while (true)
    {
        SpawnEnemy();
        yield return new WaitForSeconds(_spawnInterval);
    }
}
```

## Formatting Guidelines

### Braces and Indentation

```csharp
// Always use braces, even for single-line blocks
if (isGameOver)
{
    RestartGame();
}

// For properties, single-line if concise
public int Health { get; private set; }

// For longer properties, use multiple lines
public string PlayerName
{
    get
    {
        return _playerName;
    }
    set
    {
        _playerName = value;
        UpdatePlayerNameDisplay();
    }
}
```

### Line Spacing

- Group related code together
- Add one blank line between methods
- Add one blank line between logical sections of code within methods
- Add one blank line between property declarations

## Comments and Documentation

### General Comments

```csharp
// Use single-line comments for brief explanations
// Calculate the damage with modifiers
float finalDamage = baseDamage * criticalMultiplier;

/* Use multi-line comments for longer explanations
 * that need additional detail and may span
 * multiple lines
 */
```

### Method Comments

```csharp
/// <summary>
/// Applies damage to the character and updates UI
/// </summary>
/// <param name="amount">The raw damage amount before defense calculation</param>
/// <param name="isCritical">Whether this hit is a critical hit</param>
/// <returns>The actual damage dealt after defenses</returns>
public float TakeDamage(float amount, bool isCritical = false)
{
    // Implementation
    return actualDamageDealt;
}
```

### Class Comments

```csharp
/// <summary>
/// Handles all player character behavior including movement,
/// combat abilities, and stat management.
/// </summary>
public class PlayerController : MonoBehaviour, IDamageable
{
    // Implementation
}
```

## Performance Best Practices

```csharp
// Avoid using Find methods in performance-critical paths
// BAD:
private void Update()
{
    GameObject player = GameObject.Find("Player");
}

// GOOD:
private GameObject _player;

private void Start()
{
    _player = GameObject.FindWithTag("Player");
}

// Avoid string comparisons when possible
// BAD:
if (gameObject.tag == "Enemy")

// GOOD:
if (gameObject.CompareTag("Enemy"))

// Cache components
// BAD:
private void Update()
{
    GetComponent<Renderer>().material.color = Color.red;
}

// GOOD:
private Renderer _renderer;

private void Awake()
{
    _renderer = GetComponent<Renderer>();
}

private void Update()
{
    _renderer.material.color = Color.red;
}

// Use non-allocating physics queries
// BAD:
Collider[] colliders = Physics.OverlapSphere(transform.position, 10f);

// GOOD:
private Collider[] _hitColliders = new Collider[10];
private int _numColliders;

private void CheckForEnemies()
{
    _numColliders = Physics.OverlapSphereNonAlloc(
        transform.position, 10f, _hitColliders);
    
    for (int i = 0; i < _numColliders; i++)
    {
        // Process _hitColliders[i]
    }
}
```

## Unity Editor Script Conventions

```csharp
// Editor scripts should be placed in an Editor folder
#if UNITY_EDITOR
using UnityEditor;

[CustomEditor(typeof(PlayerController))]
public class PlayerControllerEditor : Editor
{
    public override void OnInspectorGUI()
    {
        DrawDefaultInspector();
        
        PlayerController player = (PlayerController)target;
        
        EditorGUILayout.Space();
        
        if (GUILayout.Button("Reset Health"))
        {
            player.ResetHealth();
        }
    }
}
#endif
```

## Common Patterns

### Singleton Pattern

```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }
    
    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }
        
        Instance = this;
        DontDestroyOnLoad(gameObject);
    }
}
```

### Observer Pattern (Events)

```csharp
// Define a custom event with arguments
public class PlayerDeathEventArgs : EventArgs
{
    public Vector3 DeathPosition { get; }
    public DeathCause Cause { get; }
    
    public PlayerDeathEventArgs(Vector3 deathPosition, DeathCause cause)
    {
        DeathPosition = deathPosition;
        Cause = cause;
    }
}

// In your PlayerHealth class:
public class PlayerHealth : MonoBehaviour
{
    public event EventHandler<PlayerDeathEventArgs> OnPlayerDeath;
    
    public void TakeDamage(int damage, DeathCause cause)
    {
        _health -= damage;
        
        if (_health <= 0)
        {
            // Invoke the event with proper arguments
            OnPlayerDeath?.Invoke(this, new PlayerDeathEventArgs(
                transform.position, cause));
        }
    }
}

// In a listener class:
private void Start()
{
    PlayerHealth playerHealth = FindObjectOfType<PlayerHealth>();
    playerHealth.OnPlayerDeath += HandlePlayerDeath;
}

private void OnDestroy()
{
    // Always unsubscribe when done
    PlayerHealth playerHealth = FindObjectOfType<PlayerHealth>();
    if (playerHealth != null)
    {
        playerHealth.OnPlayerDeath -= HandlePlayerDeath;
    }
}

private void HandlePlayerDeath(object sender, PlayerDeathEventArgs e)
{
    Debug.Log($"Player died at {e.DeathPosition} due to {e.Cause}");
    SpawnExplosion(e.DeathPosition);
}
```

### Unity Actions

```csharp
using System;
using UnityEngine;
using UnityEngine.Events;

public class InteractableObject : MonoBehaviour
{
    // Unity serializable events for inspector
    [SerializeField] private UnityEvent _onInteract;
    
    // C# event for code subscribers
    public event Action OnInteracted;
    
    public void Interact()
    {
        // Invoke both events
        _onInteract?.Invoke();
        OnInteracted?.Invoke();
    }
}
```