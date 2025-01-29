# Grappling Hook Parameters

There are two ways to setup the parameters of grappling hook.

## Through Triggers

You can use Change Hook Parameter Trigger to setup the grappling hook. The description will tell value ranges of each parameter.

- FeatureEnabled: Whether allows the player to use AQUA grapple.
- RopeMaterial: The rope material will affect some behaviors in the game, like the interaction between lightning and grapple.
- RopeLength: Just the grapple rope length.
- EmitSpeed: Shoot speed of the grapple, 900 or greater is recommended.
- MaxLineSpeed: The max speed while using grapple mechanics, like swing or double grapple tech.
- FlyTowardSpeed: The startup speed of double grapple tech.

You can also use Change Gameplay Mode Trigger to change the mode of gameplay.

- Default: No shooting limits.
- ShootCounter: This mode will limit the shot counts of the grapple.

## Through Extra Meta YAML

You can place a file named ‘yourmapname.extras.meta.yaml’ in the same folder as your map file.

The format is below:

```csharp
HookMaterial: 0
FeatureEnabled: true
DisableUserCustomParameters: true
GameplayMode: 1
InitialShootCount: 0
HookSettings:
  EmitSpeed: 900
  RopeLength: 90
  MaxLineSpeed: 450
  FlyTowardSpeed: 325
```

You can prevent the player from modifying the grapple parameters in MOD Settings by add the following line in extra meta file.

```csharp
DisableUserCustomParameters: true
```

However, this method doesn’t support the hot reloading, but will be more convenient than placing a lot of triggers.

AQUAlias use this way to modify the grapple parameters.