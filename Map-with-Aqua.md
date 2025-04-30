# Grappling Hook Parameters

There are two ways to setup the parameters of grappling hook.

## Through Triggers

You can use **Change Hook Parameter Trigger** to setup the grappling hook. The description will tell value ranges of each parameter.

- FeatureEnabled: Whether allows player to use AQUA grapple.
- RopeMaterial: The rope material will affect some behaviors in the game, like the interaction between lightning and grapple.
- RopeLength: Rope length of grapple.
- EmitSpeed: Shoot speed of the grapple, 900 or greater is recommended.
- MaxLineSpeed: The max speed while using grapple mechanics, like swing or grapple boost.
- FlyTowardSpeed: Added speed of grapple boost.
- ActorPullForce: The force to pull a holdable.
- SwingJumpStaminaCost: The stamina cost of one grapple jump.
- DisableGrappleBoost: Ban the grapple boost tech.
- ShortDistanceGrappleBoost: Enable player to grapple boost in 8 px distance, defaultly false.
- Ungrapple16Direction: The speed will be turn to 16-direction after ungrapple.
- HookStyle: The style set of grapple sprite.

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
DisableGrappleBoost: true
ShortDistanceGrappleBoost: false
Ungrapple16Direction: true
GameplayMode: 0
InitialShootCount: 0
MaxShootCount: -1
ResetCountInTransition: true
HookSettings:
  EmitSpeed: 900
  RopeLength: 90
  MaxLineSpeed: 450
  FlyTowardSpeed: 325
  SwingJumpStaminaCost: 30
```

You can prevent the player from modifying the grapple parameters in MOD Settings by add the following line in extra meta file.

```csharp
DisableUserCustomParameters: true
```

However, this method doesn’t support hot reloading, but will be more convenient than placing a lot of triggers.

# Entities

## Unhookable Constraint Entities

AQUA provides some kinds of entities to prevent the grappling hook hitting them. There are three ways to handle this.

- **Unhookable Crystal Spinner**: A special crystal spinner which blocks the grappling hook.

- **Unhookable Area**: It is a general area which blocks the grappling hook. Just cover it onto your tiles or entities, and it is invisible.

- **Unhookable Ice Wall**: Special ice wall which blocks the grappling hook.

- **Unhookable Spikes**: Special spikes which blocks the grappling hook.

- **Unhookable Tile Controller**: You can setup unhookable tiletypes through this.

- **Lightning**: If you set your rope material to metal, then any intersections between lightning and your hook/rope will kill Madeline with an electric shocking.

## Acceleration Area

Since AQUA grapple works with inertia, you might want some solids gaining the acceleration some time, then you can use **Acceleration Area**.

**Acceleration Area** only works with Move Block and Kevin so far, but it might support more entities in the future.

The solids passing through the area will get accelerated if the directions are identical, but deaccelerated if the the directions are opposite. And won’t take effect in other cases. And it might change the solid movement direction after the deacceleration.

Kevin only interacts with the area when it’s at angry state.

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
There are also Grapple Magnet Zippers/Swap Grapple Magnet/Fall Grapple Magnet/Move Grapple Magnet entities, which are similar with related vanilla entities.

You can toggle the magnet on/off through the magnet toggles.

## Booster Transporter
If a booster collides the transporter(Not boosting player), the transporter will absorb the booster and release it at the exit.
You can change the respawn position to the exit position as well.

## Grapple Attack Kevin/Grapple Attack Assigner
Grapple Attack Kevin could be triggered by grappling it.
Most modded Kevins (Inherits CrushBlock) could also gain this ability by overlapping Grapple Attack Assigner.

## Throwables

Throwables except TheoCrystal and Jelly cannot be grabbed by the grapple in default. However you can use ‘Holdable Grapple Interaction Assigner’ to make them be able to grab by the grapple (including the holdables with Eevee Helper).

The interaction depends on the mass of throwable, the heavier the throwable, the more momentum you get while grappling it.

If the throwable is against the wall when you grapple it, you will get a ‘against-wall boost’.

You can override these parameters through ‘Holdable Grapple Interaction Assigner’ as well.