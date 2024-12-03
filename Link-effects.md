**_Link effects_** affect what happens to entities who use a specific [linking book](Linking-book). They are almost always _not_ part of official _Myst_ canon, but they can make gameplay within _Minecraft_ more fun.

# Applying
Link effects are applied to a written linking book in a crafting grid. The recipes are all shapeless, so any recipe with less than 3 ingredients (besides the written linking book) can be crafted within the player inventory. These are the link effects included in the base mod:

### IntraAge Linking
Add a written linking book and an ender pearl to a crafting grid. This link effect will allow you to link within the same Age.

### Tethered
Add a written linking book and a lead to a crafting grid. This link effect causes a linking book to stay with you if you use it while it's in your inventory.

# Checking
The tooltip for a written linking book contains information about what link effects have been applied to it.

# Developers
More link effects can be easily added by mod developers or modpack curators.

### Link Effect Types
Link effect types must be hardcoded into your mod. Point a DeferredRegister to the Registry in `LinkEffectTypes`, then use DeferredHolders to register your own link effect types. See the `LinkEffectTypes` class for reference.

Link effect types are the most generic form of link effects. Various link effects can share the same type. The purpose of the type is to define some common behavior. In the case of the included Mob Effect type, you can create different link effects that apply a potion-like effect for a specific amount of ticks.

When implementing `LinkEffectType`, you will need to supply a Codec by overriding the `codec()` method. The Codec must be able to encode and decode the entire JSON. See `MobEffectLinkEffectType` for reference.

### Link Effects
Link effects are defined in datapacks in the "linkeffect" subfolder (`data/<mod_id>/linkingbooks/linkeffect`). Each JSON file should contain only one object, and the only required field in that object is `type`, which is a string referencing the ResourceLocation of a link effect type. Included types are `linkingbooks:basic` and `linkingbooks:mob_effect`. The contents of the `options` field are determined by the type. Here is a working example from the base mod:

```json
{
  "type": "linkingbooks:mob_effect",
  "options": {
    "effect": "minecraft:poison",
    "ticks": 200
  }
}
```

Name your link effects in your lang file with the pattern: `linkEffect.<mod_id>.<link_effect_id>`. This is the name that will be displayed in written book tooltips. The ID of the link effect is the name of the source JSON file without the `.json` extension.

### Recipes
Link effects can be applied to written linking books using unshaped crafting recipes. Here is the included recipe for adding the `Tethered` link effect to your book:

```json
{
  "type": "linkingbooks:link_effect",
  "additional_ingredients": [
    {
      "item": "minecraft:lead"
    }
  ],
  "link_effects": [
    "linkingbooks:tethered"
  ]
}
```