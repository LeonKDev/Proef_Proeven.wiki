## Overview

This document outlines standard naming conventions for Unity assets to maintain consistency across the project. Following these conventions improves workflow efficiency, makes assets easier to find, and reduces errors.

## General Principles

- Use **PascalCase** for most assets (capitalize first letter of each word with no spaces)
- Be descriptive but concise
- Use prefixes to identify asset types
- Be consistent with pluralization
- Avoid special characters (`@#$%^&*()`, etc.)
- Avoid overly generic names like "Test" or "New"

## Asset Type Conventions

### Scripts

- Use **PascalCase**
- No special prefixes needed
- Name should describe functionality
- MonoBehaviour scripts should match their filename

```
PlayerController.cs
InventorySystem.cs
EnemySpawner.cs
```

### Prefabs

- Use **PascalCase**
- Prefix: `Prefab_` or no prefix
- Group related prefabs with common naming

```
Player_Knight
Enemy_Goblin
Prop_Chair_Wooden
UI_HealthBar
```

### Scenes

- Use **PascalCase**
- Prefix with scene type or number for ordered scenes

```
MainMenu
Level_01_Tutorial
Level_02_Forest
Cutscene_Intro
```

### Materials

- Use **PascalCase**
- Prefix: `Mat_`
- Include reference to texture/shader when relevant

```
Mat_BrickWall
Mat_PlayerSkin
Mat_Glass_Transparent
```

### Textures

- Use **PascalCase**
- Prefix with texture type
- Include resolution information if needed for multiple versions

```
Tex_WoodPlanks_Diffuse
Tex_WoodPlanks_Normal
Tex_Character_1024_Albedo
Sprite_Player_Run
```

Common texture type prefixes:
- `Tex_` - Generic texture
- `Sprite_` - 2D sprite
- `UI_` - User interface element

Common texture suffix types:
- `_Albedo` or `_Diffuse` - Base color
- `_Normal` - Normal map
- `_Metallic` - Metallic map
- `_Roughness` - Roughness map
- `_AO` - Ambient occlusion
- `_Emission` - Emission map
- `_Height` - Height/displacement map

### 3D Models/Meshes

- Use **PascalCase**
- Prefix: `Mesh_` or `Model_`
- For characters/complex objects, include rig type if applicable

```
Model_Chair
Mesh_Tree_Pine
Model_Character_Rigged
```

### Audio Files

- Use **PascalCase**
- Prefix with audio type

```
SFX_Explosion
SFX_Footstep_Concrete
Music_BossBattle
VO_Player_Jump
Ambient_ForestDay
```

Common audio prefixes:
- `SFX_` - Sound effects
- `Music_` - Music tracks
- `VO_` or `Dialogue_` - Voice over/dialogue
- `Ambient_` - Ambient/background sounds

### Animations

- Use **PascalCase**
- Prefix: `Anim_`
- For characters, include character name or type

```
Anim_Player_Run
Anim_Door_Open
Anim_Enemy_Death
```

### Shaders

- Use **PascalCase**
- Prefix: `Shader_`

```
Shader_Toon
Shader_Water
Shader_CustomLighting
```

### Scriptable Objects

- Use **PascalCase**
- Prefix: `SO_` or indicate type

```
SO_WeaponData
ItemData_Potion
EnemyStats_Boss
```

### UI Elements

- Use **PascalCase**
- Prefix: `UI_`

```
UI_MainMenu
UI_HealthBar
UI_Button_Start
UI_Icon_Coin
```

## Folder Structure

Maintain a clear folder structure with these standard top-level directories:

```
Assets/
├── Animations/
├── Audio/
├── Editor/          (Editor-only scripts)
├── Materials/
├── Models/
├── Prefabs/
├── Resources/       (Resources loaded at runtime)
├── Scenes/
├── Scripts/
├── Settings/        (Project settings, scriptable objects)
├── Shaders/
└── Textures/
```

## Examples of Complete Asset Paths

```
Assets/Characters/Player/Animations/Anim_Player_Run.anim
Assets/Environment/Props/Materials/Mat_Wood_Planks.mat
Assets/UI/HUD/Textures/UI_Icon_Health.png
```