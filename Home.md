# Welcome to the AcornLib wiki!
[AcornLib](https://github.com/AcoYTMC/AcornLib) is a Minecraft modding library developed by [AcoYT](https://github.com/AcoYTMC) to make modding easier, empower datapacks, and do some other fun shenanigans as well.

I, Chemthunder, have no affiliation with AcornLib or AcoYT, and am simply rewriting the wiki due to it being incredibly outdated.

This wiki details the `1.21.1` version of AcornLib exclusively. If any features mentioned in this wiki do not function in other versions, that is why.

# Features
## [Modding Utilities](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities)
### [Item Utilities](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#item-utilities)
- [KillEffectItem & KillEffectNoDieItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#kill-effect-items)
- [AdvBurningItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#advancedburningitem)
- [AdvancedBlockingItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#advancedblockingitem)
- [CritEffectItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#criteffectitem)
- [ItemWithSkins](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#itemwithskins)
- [CustomHitParticleItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#customhitparticleitem)
- [CustomHitSoundItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#customhitsounditem)
- [ModelVaryingItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#modelvaryingitem)
- [CustomGlintItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#customglintitem)
- [CustomArmPoseItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#customarmposeitem)
- [CustomKillSourceItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#customkillsourceitem)
- [Shieldbreaker](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#shieldbreaker)
- [SprintUsableItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#sprintusableitem)
- [SupporterFeaturesItem](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#supporterfeaturesitem)

### [Effect Utilities](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#effects)
- [UnclearableEffect](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#unclearableeffect)

### [Events](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#events)
- [CustomRiptideEvent](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#customriptideevent)
- [CanEntityHealEvent](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#canentityhealevent)
- [CanConsumeItemEvent](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#canconsumeitemevent)
- [RenderOverlayEvent](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#renderoverlayevent)
- [RenderSkinLayerEvent](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#renderskinlayerevent)

### [Registrants](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#registrants)
[What is a Registrant?](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#what-is-a-registrant)
- [ItemRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#item)
- [EntityTypeRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#entitytype)
- [FluidRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#fluid)
- [BlockRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#block)
- [BlockEntityTypeRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#blockentitytype)
- [ParticleTypeRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#particletype)
- [PotionRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#potion)
- [ScreenHandlerTypeRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#screenhandlertype)
- [SoundEventRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#soundevent)
- [StatusEffectRegistrant](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#statuseffect)

### [AcornData](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#acorndata)
[What is AcornData?](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#what-is-acorndata)
- [How to use AcornData!](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Modding-Utilities#how-to-use-acorndata)

### Utility Classes
- ItemUtils
- MiscUtils
- GatheringUtils
- ParticleUtils
- PortingUtils
- NetworkingUtils

## [Datapack Utilities](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities)
### [Item Components](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#item-components)
- [Undroppable](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#undroppable)
- [TwoHanded](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#twohanded)
- [Hit Particle](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#hit-particle)
- [Hit Sound](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#hit-sound)
- [Item Skin](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#item-skin)
- [Secondary & Tertiary Models](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#secondary--tertiary-models)
- [Follows Camera](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#follows-camera)
- [Show Hand](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#show-hand)

And [AcornItemSettings!](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Datapack-Utilities#acornitemsettings)

## Other
### [Commands](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Commands)
- [Velocity Command](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Commands#velocity)
- [Perspective Command](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Commands#perspective)
- [Hud Data Command](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Commands#hud-data)
- [AcornLib Development Command](https://github.com/Chemthunder/acornlib-wiki-rewrite/wiki/Commands#dev-only-acornlib)

### ModMenu Features
- Ability to give your ModMenu entry a custom name color.
- Ability to add up to two extra icons to the ModMenu entry.

### Custom Plushes
- How to add a custom plush.
