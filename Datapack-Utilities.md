A fun little feature of AcornLib is that many of its features can be used in datapacks in the form of commands!

# Item Components
## AcornItemSettings
AcornItemSettings is AcornLib's way of more easily adding these item components to modded items.

To use `AcornItemSettings`, simply replace `Item.Settings()` in your item registry with `AcornItemSettings()`. This will reveal the parameters below!

### Undroppable
Upon attempting to drop your item, the item will be killed and returned to the user's inventory.

### TwoHanded
Will be held in the Two-Handed pose, better known as `ArmPose.CROSSBOW_CHARGE`.

### Hit Particle
Can have two parameters input for a base and shadow color (both are hex codes, ffffff), and will spawn that colored sweep particle upon hit. (Can also use the built-in colors under the `AcornParticles` registry!)

### Hit Sound
Self-explanatory, can have a sound event input ("minecraft:allay_death") and played upon hit.

### ItemSkin

### Secondary & Tertiary Models

### Follows Camera
Similar to TwoHanded, will be held in the same pose a charged crossbow is held.

### Show Hand
Shows the player's hand while holding the item. (See RAT's Mischief's Rat item model for a good example.)