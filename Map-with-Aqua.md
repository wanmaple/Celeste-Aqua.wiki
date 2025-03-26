# Grappling Hook Parameters

There are two ways to setup the parameters of grappling hook.

## Through Triggers

You can use **Change Hook Parameter Trigger** to setup the grappling hook. The description will tell value ranges of each parameter.

![image](https://github.com/user-attachments/assets/f093b6e1-495f-4b0e-9792-3f0b86c9a974)

- FeatureEnabled: Whether allows the player to use AQUA grapple.
- RopeMaterial: The rope material will affect some behaviors in the game, like the interaction between lightning and grapple.
- RopeLength: Just the grapple rope length.
- EmitSpeed: Shoot speed of the grapple, 900 or greater is recommended.
- MaxLineSpeed: The max speed while using grapple mechanics, like swing or double grapple tech.
- FlyTowardSpeed: The startup speed of double grapple tech.
- DisableGrappleBoost: Ban the grapple boost tech.
- ShortDistanceGrappleBoost: Enable player to grapple boost in 8 px distance, defaultly false.

You can also use **Change Gameplay Mode Trigger** to change the mode of gameplay.

- Default: No shooting limits.
- ShootCounter: This mode will limit the shot counts of the grapple.

## Through Extra Meta YAML

You can place a file named ‘yourmapname.extras.meta.yaml’ in the same folder as your map file.

The format is below:

```csharp
HookMaterial: 0
FeatureEnabled: true
DisableUserCustomParameters: true
DisableGrappleBoost: false
ShortDistanceGrappleBoost: false
GameplayMode: 1
InitialShootCount: 0
MaxShootCount: -1
ResetCountInTransition: true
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
# Entities

## Unhookable Constraint Entities

AQUA provides some kinds of entities to prevent the grappling hook hitting them. There are three ways to handle this.

- **Unhookable Crystal Spinner**: It is just a special crystal spinner which blocks the grappling hook.

![image](https://github.com/user-attachments/assets/7e2dca0b-30eb-49e9-8556-270ac0f411d7)

- **Unhookable Area**: It is a general area which blocks the grappling hook. Just cover it onto your tiles or entities, and it is invisible.

![image](https://github.com/user-attachments/assets/c3ab3775-5b33-4cee-9882-8ed0c08aa00d)

- **Lightning**: If you set your rope material to metal, then any intersections between lightning and your hook/rope will kill Madeline with an electric shocking.

## Acceleration Area

Since AQUA grapple works with inertia, you might want some solids gaining the acceleration some time, then you can use **Acceleration Area**.

**Acceleration Area** only works with Move Block and Kevin so far, but it might support more entities in the future.

The solids passing through the area will get accelerated if the directions are identical, but deaccelerated if the the directions are opposite. And won’t take effect in other cases. And it might change the solid movement direction after the deacceleration.

Kevin only interacts with the area when it’s at angry state.

A simple way to let Madeline gain a huge speed by making use of inertia is putting two adjacent opposite direction Acceleration Areas.

![image](https://github.com/user-attachments/assets/9ec29fff-0116-4cdc-95c1-b822957b74d1)

## Grab Entities toward Madeline

Some entities could be grabbed by the grappling hook.

- Booster (Orange/Purple)
- Gravity Booster (A version working with GravityHelper)
- Refill (AQUA one)
- Grappling Refill (Used in another Gameplay Mode)

You can also use **Simple Grapple Interaction Assigner** to make most entities able to be grabbed to Madeline. However, some modded entities are implemented in different ways so it may not work as you expected.

## Filters

Filters are the series of entities to ignore some collisions with specific kinds of entities.

- **Grapple Filter**: The grappling hook can pass through, but player.
- **Booster Filter**: The grappling hook and the player in the bubble can pass through. (Some modded bubbles are not exactly boosters, so they might work unexpectly).
- **Gravity Filter**: Only can pass through when the gravity circumstance is matched.

## Trap Button/Trap Gate

**Trap Button**s and **Trap Gate**s with the same Flag work together. Once every trap button collides grapple/player/solids, the gate will open, but close when any of trap button doesn’t collide those any more.

## Grapple Magnet/Magnet Toggles

The grapple magnet will attract your grapple at the shooting state, it will also drag Madeline. Then the grapple will attach to the center of the magnet, just like a normal attachment with solids.

You can toggle the magnet on/off through the magnet toggles.

## Throwables

Throwables except TheoCrystal and Jelly cannot be grabbed by the grapple in default. However you can use ‘Holdable Grapple Interaction Assigner’ to make them be able to grab by the grapple (including the holdables with Eevee Helper).

The interaction depends on the mass of throwable, the heavier the throwable, the more momentum you get while grappling it.

If the throwable is against the wall when you grapple it, you will get a ‘against-wall boost’.

You can override these parameters through ‘Holdable Grapple Interaction Assigner’ as well.