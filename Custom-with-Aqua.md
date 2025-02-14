# Aqua Interop

## AquaExports

If you want to make your custom entities interactable with the grappling hook.
You can check the AquaExports [[here](https://github.com/wanmaple/Celeste-Aqua/blob/main/Source/Module/ModInterop/AquaExports.cs)](https://github.com/wanmaple/Celeste-Aqua/blob/main/Source/Module/ModInterop/AquaExports.cs).
I'll put the descriptions of each functions here.

```csharp
Entity GetGrapplingHook(Player player)
```

The grappling hook entity is binded to the player, it will return a handle to the grappling hook. You need to pass it as a parameter when using related abilities.

```csharp
int GetGrapplingHookState(Entity hook)
```

Get the current state of the grappling hook. States involves:

- None: Indicates the grappling hook is inactive.
- Emitting: During the shooting progress.
- Revoking: During the revoking progress.
- Fixed: Hit the hookable solids.
- Bouncing: Collided springs/bumpers while shooting.

```csharp
Vector2 GetGrapplingHookRopeDirection(Entity hook)
```

Get the rope direction, from the nearest hanging point to the player.

```csharp
Vector2 GetGrapplingHookTangent(Entity hook)
```

Get the tangent direction, perpendicular to the rope direction, its side depends on the gravity state in GravityHelper.

```csharp
ShootGrapplingHook(Entity hook, Level level, Vector2 direction, float speed, float speedCoefficient)
```

Shoot the grappling hook, you can only do this at None state.

```csharp
RevokeGrapplingHook(Entity hook)
```

Revoke the grappling hook immediately.

```csharp
IsEntityHookable(Entity entity)
SetEntityHookable(Entity entity, bool hookable)
```

The grappling hook will ignore the collision of those unhookable entities, so if you want your custom entity to be interactable with the grappling hook, you must make your custom entity hookable somehow.

```csharp
bool IsHookAttached(Entity entity)
```

Once the grappling hook hit the solid or platforms, this function will return true from that entity.

```csharp
bool IsIntersectsWithRope(Entity entity)
```

Check whether the entity intersects with the rope.

```csharp
void SetEntityAttachCallbacks(Entity entity, Action<Entity> onAttach, Action<Entity> onDetach)
```

Register callbacks when the entity is attached/detached with the grapple.

```csharp
void RegisterGrapplingHookCollision(Entity entity, Action<Entity> action)
```

Register the collide behavior between your custom entity and the grappling hook. The action parameter is the handle of grappling hook. The collision will be checked at any states (except None). This collision can't prevent the grappling hook hitting solids. If you want a high-priority interaction, use RegisterGrapplingHookInteraction please.

```csharp
void RegisterGrapplingHookInteraction(Entity entity, Func<Entity, Vector2, bool> interaction)
```

High-priority interaction registration. This interaction will only be handled at Emitting/Bouncing state. The boolean value interaction handler returns indicates whether you should prevent the grappling hook from hitting solids. The first parameter is the handle of grappling hook and the second position is the hitting position in world.

## Examples

If you want your custom entity could be hooked by the grappling hook. You could do something like below.

```
public class YourEntity : Entity
{
    public YourEntity(Vector2 position)
        : base(position)
    {
        /* configure your collider */
        AquaImports.SetEntityHookable(this, true);  // make this entity hookable so it could interact with the grappling hook.
        AquaImports.RegisterGrapplingHookInteraction(this, OnInteract); // register the interaction between your entity and grappling hook.
    }

    private bool OnInteract(Entity hook, Vector2 at)
    {
        AquaImports.RevokeGrapplingHook(hook);
        /* change your entity's state to something */
        return true;
    }

    public override void Update()
    {
        base.Update();
        if (/* your state is something */)
        {
            Player player = Scene.Tracker.GetEntity<Player>();
            Entity hook = AquaImports.GetGrapplingHook(player);
            // Make your entity following the hook.
            Position = hook.Position;
        }
    }
}

```