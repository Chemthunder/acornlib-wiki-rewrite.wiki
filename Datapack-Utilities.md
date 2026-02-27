A fun little feature of AcornLib is that many of its features can be used in datapacks in the form of commands!

Commands taken from the official current AcornLib wiki, written by AcoYT!

# Item Components
## AcornItemSettings
AcornItemSettings is AcornLib's way of more easily adding these item components to modded items.

To use `AcornItemSettings`, simply replace `Item.Settings()` in your item registry with `AcornItemSettings()`. This will reveal the parameters below!

Only available for mods, I should clarify.

### Undroppable
Upon attempting to drop your item, the item will be killed and returned to the user's inventory.

#### Command:
```java
give @s stick[acornlib:undroppable={}]
```

### TwoHanded
Will be held in the Two-Handed pose, better known as `ArmPose.CROSSBOW_CHARGE`.

#### Command:
```java
give @s stick[acornlib:two_handed={}]
```

### Follows Camera
Similar to TwoHanded, will be held in the same pose a charged crossbow is held.

#### Command:
```java
give @s stick[acornlib:follows_cam={}]
```

### Show Hand
Shows the player's hand while holding the item. (See RAT's Mischief's Rat item model for a good example.)

#### Command:
```java
give @s stick[acornlib:show_hand={}]
```

### Hit Particle
Can have two parameters input for a base and shadow color (both are hex codes, ffffff), and will spawn that colored sweep particle upon hit. (Can also use the built-in colors under the `AcornParticles` registry!)

#### Command:
```java
give @s stick[acornlib:hit_particle={particle:"acornlib:red_sweep",count:1}] // Particle identifier, (Optional) amount
```

### Hit Sound
Self-explanatory, can have a sound event input ("minecraft:allay_death") and played upon hit.

#### Command:
```java
give @s stick[acornlib:hit_sound={soundEvent:"minecraft:entity.warden.sonic_boom",randomPitch:true}] // SoundEvent identifier, (Optional) should randomize pitch?
```

### ItemSkin

#### Command:
```java
give @s stick[acornlib:skin="default"]
```

### Sweep Particle
Similar to `HitParticle`, but spawns a custom colored sweep-particle using AcornLib's custom sweep particle system.

#### Command:
```java
give @s stick[acornlib:sweep_particle={base:0xffffff,shadow:0xdedede}] // Base color, Shadow color
```