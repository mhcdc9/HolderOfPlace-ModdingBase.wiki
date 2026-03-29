# HopMod (Holder Of Place Mod)

### Description
The `HopMod` class is the backbone of a Holder of Place mod (i.e: HoP-mod). It contains basic protocols and entry points for your code to interact with the game.

### Notes
- Every mod needs one dll that contains one class that extends `HopMod`. Having more than one will result in only the first one being read.
- All extensions of the `HopMod` class must supply an implementation for the `Guid`, `Title`, `Description`, and `Depends` property.
- The HopMod class have a field named `modPath` that is a path to the folder containing the mod.
- Any field marked with the `[Config]` attribute will be saved between playthroughs. Only ints, floats, strings, and bools can be marked with `[Config]`.

# Methods
- [CreateAssets](#createassets)
- [OnEnable & OnDisable](#onenable--ondisable)

## CreateAssets
`protected virtual void CreateAssets()`

### Description
After all the vanilla cards have been loaded in the scene, `CreateAssets` will be called for every mod that is turned on.

### Usage
As the name implies, `CreateAssets` is where you would want to create cards and events.

### Notes
- Mods call `CreateAssets` in the order they were turned on.
- `CreateAssets` is called each time the player starts a new run or opens the codex. It is a good idea to have a field named `cardsLoaded` to ensure the mod does not create multiple copies of each of their cards.

### Examples
---
Make an empty card the first time a run is generated
```C#
public static bool cardsCreated = false;

protected override CreateAssets()
{
    if (cardsCreated)
    {
        return;
    }
    
    ModdedCard.CreateCard(this, CardType.Follower)
        .SetName("Void","TestFollower")
        .SetDesc("I am the lack of a choice")
        .SetStats(0, 1, 2)
        .SetPools("Active");
}
```
---

## OnEnable & OnDisable
`protected virtual void OnEnable()`
`portected virtual void OnDisable()`

### Description
When a mod is turned on, the `OnEnable()` method will run. Similarly, the `OnDisable` method will run when the mod is turned off. 

### Usage
Since the base cards and events are not made until a run is generated, `OnEnable()` should not be used for creating cards or events (save that for `CreateAssets`). `OnEnable()` and `OnDisable()` are typically used for hooking/unhooking onto events in the `ModEvents` class.

### Notes
- **base.OnEnable()** and **base.OnDisable()** must be called in the respective methods.
- There are two places where `OnEnable()` is run: when the mod settings is open or the moment `TitleScreenControl` class is instantiated (if the mod was enabled in the last play session). Please keep this in mind if you are trying to reference game objects in the current scene.
- `OnEnable()` and `OnDisable()` can run several times in the same play session (if the player continually turns the mod on and off).

### Examples
---

**Printing a message on enable/disabled**
```C#
protected override void OnEnable()
{
    DebugLog("MyMod", Guid + " has been enabled.");
    base.OnEnable();
}

protected override void OnDisable()
{
    DebugLog("MyMod", Guid + " has been disabled.");
    base.OnDisable();
}
```

---

**Running a method named `Foo` on every card generated**
```C#
protected override void OnEnable()
{
    ModEvents.OnCardGenerated += Foo;
    base.OnEnable();
}

protected override void OnDisable()
{
    ModEvents.OnCardGenerated -= Foo;
    base.OnDisable();
}

public void Foo(Card card)
{
    //Do something.
}
```

---
