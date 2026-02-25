A modding library, adds modding utilities, I could've never guessed-

# Item Utilities // reorganize later
### Kill Effect Items!
Will provide a `void` method which will have code run upon killing an entity.
```java
    public void killEntity(World world, ItemStack stack, LivingEntity user, LivingEntity victim) {
      user.addVelocity(0, 0.5f, 0);
      user.velocityModified = true;
    }
```

### AdvancedBurningItem
Provides an `int` method, which will set the amount of time it takes for an item to burn.
```java
    public int getBurnTime(ItemStack stack, LivingEntity attacker, LivingEntity victim) {
        return 5; // 5 ticks to burn.
    }
```

### AdvancedBlockingItem
Allows the item to, while being used, block attacks as if it were a shield, and allows you to customize what sound is played upon blocking, along with running any code you may want upon blocking a hit.

### CritEffectItem
Will provide a `void` method in which you can have code run every time a player performs a critical-hit with this item.

### ItemWithSkins
// idk if this still works lmfoa

### CustomHitParticleItem
Spawns a particle upon hit, useful for custom attack sweep colors.
```java
   public static final SweepParticleEffect[] EFFECTS = new SweepParticleEffect[]{
            new SweepParticleEffect(0x2b1f2e, 0x161018),
            new SweepParticleEffect(0x16111a, 0x0f0c12)
   };

   public void spawnHitParticles(PlayerEntity player, Entity entity) {
        ParticleUtils.spawnSweepParticles(EFFECTS[player.getRandom().nextInt(EFFECTS.length)], player);
   }
// spawns particles from a list, called EFFECTS in this example.
```

### CustomHitSoundItem
Plays a sound upon hit.
```java
public void playHitSound(PlayerEntity player, Entity target) {
        player.playSound(SoundEvents.ENTITY_ALLAY_HURT, 1.0F, (float) (1.0F + player.getRandom().nextGaussian() / 10f) * player.getAttackCooldownProgress(0.5F));
    }
```

### ModelVaryingItem
Provides a `getModel` method and `modelsToLoad` list. Allows you to change what model the item loads with code.

### CustomGlintItem

### CustomArmPoseItem
Provides two methods, which forces the item to be held in a given custom `IArmPose` provided, one in the main hand and the other in the offhand.
```java
    @Environment(EnvType.CLIENT)
    public IArmPose getMainHandPose(LivingEntity holder, ItemStack stack) {
        return AcornArmPoses.TEST;
    }

    @Environment(EnvType.CLIENT)
    public IArmPose getOffHandPose(LivingEntity holder, ItemStack stack) {
        return AcornArmPoses.TEST;
    }
```

### CustomKillSourceItem
Allows you to change the damage source applied by the item, essentially custom death messages.
```java
    public DamageSource getKillSource(LivingEntity livingEntity) {
        return TestDamageSources.test(livingEntity);
    }
```

### Shieldbreaker
Allows this item to disable a shield for a given amount of time.
```java
    public int shieldCooldown(ItemStack stack) {
        return 53;
    }
```
### SprintUsableItem
Allows the player to sprint whilst using the item, instead of being slowed down.

### SupporterFeaturesItem
Allows for the item to have special properties for those who are recognized by AcornLib as supporters.

```java
    public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
        if (this.isSupporter(user)) {
            user.setCurrentHand(hand);
            user.setVelocity(user.getRotationVector().x * 1.4, user.getRotationVector().y * 1.6, user.getRotationVector().z * 1.4);
        }
        return super.use(world, user, hand);
    }
```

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

Along with this, most Registrants come with a `.registerLang` method, which will automatically format and add all items to your Language Provider in data generation.

```java
   public void generateTranslations(RegistryWrapper.WrapperLookup wrapperLookup, TranslationBuilder translationBuilder) {
      TestItems.ITEMS.registerLang(wrapperLookup, translationBuilder);
   }
```
And finally, all objects in your registry are automatically added to the `toRegister` list, allowing for easy use of all objects in your registry.
```java
   TestItems.ITEMS.toRegister
```

# AcornData
## What is AcornData?
AcornData is AcornLib's system to keep track of, disable, and enable all elements of the Vanilla Hud.

## How to use AcornData!
// insert

# Utility Classes
### ItemUtils
#### modifyItemNameColor(s)
Must be located in an initializer (or initialized method). Will change an item's name color to the specified value.

#### hasEnchantment
Checks if the item given has an enchantment specified, and returns a boolean.

#### enchantStack
Enchants a stack with the given enchantment.

### MiscUtils
#### getOrCreateKey (Cardinal Components API Util)
Creates a component key with the specified values.

#### random
Gets a random between a min and max.

#### isLookingDown
Returns whether or not the targeted entity is looking at the ground.

#### isDev
Allows code to be run if the current instance of Fabric is a development environment.

### GatheringUtils 

### ParticleUtils

### PortingUtils

### NetworkingUtils