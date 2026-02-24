A modding library, adds modding utilities, I could've never guessed-

# Item Utilities // reorganize later
### Kill Effect Items!
Will provide a `void` method which will have code run upon killing an entity.

### AdvancedBurningItem

### AdvancedBlockingItem

### CritEffectItem
Will provide a `void` method in which you can have code run every time a player performs a critical-hit with this item.

### ItemWithSkins
// idk if this still works lmfoa

### CustomHitParticleItem
Spawns a particle upon hit, useful for custom attack sweep colors. (insert example)

### CustomHitSoundItem
Plays a sound upon hit.

### ModelVaryingItem
Provides a `getModel` method and `modelsToLoad` list. Allows you to change what model the item loads with code. Replaces the 1.21.4+ 

### CustomGlintItem

### CustomArmPoseItem

### CustomKillSourceItem
Allows you to change the damage source applied by the item, essentially custom death messages.

### Shieldbreaker
Allows this item to disable a shield for a given amount of time.

### SprintUsableItem

### SupporterFeaturesItem

# Effects
### UnclearableEffect
By implementing `UnclearableEffect` into your `StatusEffect` class, that effect will not be cleared if the player drinks milk or has `/effect clear` run on them.

# Events
### CustomRiptideEvent

### CanEntityHealEvent

### CanConsumeItemEvent

### RenderOverlayEvent

### RenderSkinLayerEvent

# Registrants
## What is a Registrant?
AcornLib's Registrant system introduces a much easier way for mod developers to register things such as items, entities, particles, and more!

Registrants all work similarly, if not the same. Let's use the `ItemRegistrant` as an example.
```java
public interface TestItems {
    ItemRegistant ITEMS = new ItemRegistrant(TestMod.MOD_ID);
// the Item Registrant, given the mod Id.

    Item TEST = ITEMS.register("test", Item::new, new Item.Settings());
   // the registered item. Registrants don't require an initialization method, so this will register an item automatically with the settings given!
}
```

# AcornData
## What is AcornData?
AcornData is AcornLib's system to keep track of, disable, and enable all elements of the Vanilla Hud.

## How to use AcornData!
// insert