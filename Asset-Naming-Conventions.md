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
- Prefix: `PF_` 
- Group related prefabs with common naming

```
PF_Player_Knight
PF_Enemy_Goblin
PF_Prop_Chair_Wooden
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
- Prefix: `M_`
- Include reference to texture/shader when relevant

```
M_BrickWall
M_PlayerSkin
M_Glass_Transparent
```

### Textures

- Use **PascalCase**
- Prefix: `T_`
- Include resolution information if needed for multiple versions

```
T_WoodPlanks_Diffuse
T_WoodPlanks_Normal
T_Character_1024_Albedo
```

Common texture type prefixes:
- `T_` - Generic texture
- `UI_` - User interface element

Common texture suffix types:
- `_Albedo` or `_Diffuse` - Base color
- `_Normal` - Normal map
- `_Metallic` - Metallic map
- `_Roughness` - Roughness map
- `_AO` - Ambient occlusion
- `_Emission` - Emission map
- `_Height` - Height/displacement map

### 3D Models/Static Meshes

- Use **PascalCase**
- Prefix: `SM_`
- For characters/complex objects, include rig type if applicable

```
SM_Chair
SM_Tree_Pine
SM_Character_Rigged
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
- Prefix: `AN_`
- For characters, include character name or type

```
AN_Player_Run
AN_Door_Open
AN_Enemy_Death
```

### Animation Controllers

- Use **PascalCase**
- Prefix: `ANCL_`

```
ANCL_Player
ANCL_Enemy
```

### Shaders

- Use **PascalCase**
- Prefix: `Sh_`

```
Sh_Toon
Sh_Water
Sh_CustomLighting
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