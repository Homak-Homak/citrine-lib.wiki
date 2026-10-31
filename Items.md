# Item Utilities

## Overview

This page covers the various item utilities provided by **Citrine**.

Citrine provides several interfaces that allow developers to extend item functionality without having to implement the underlying systems themselves.

The available interfaces include:

- Multi-model items
- Item skins
- Custom kill sources
- On-crit effects
- On-hit sounds
- On-kill effects
- User death events
- Shield breaking
- Sprinting-use support
- Custom held poses
- Custom name colors

## Getting Started

To use an item utility, simply implement the corresponding interface in your item class.

For example:

```java
public class MyItem extends Item implements ShieldBreakerItem {
    public MyItem(Settings settings) {
        super(settings);
    }

    @Override
    public int getShieldCooldown() {
        return 40;
    }
}
```

All interfaces documented on this page are located in:

`org.carpentry.citrine.api.item`

---

## ColoredStackItem

Allows an item to have a dynamically colored display name.

### Methods

#### `getColor(ItemStack stack)`

Returns the `Color` used to color the item's name.

| Parameter | Description |
|---|---|
| `stack` | The ItemStack being queried. |

**Returns:** A `java.awt.Color` representing the item's name color.

#### `getColoredName(ItemStack stack)`

A default method that generates the item's translated display name and applies the color returned by `getColor()`.

This method uses the item's translation key, preserving localization support.

### Example

```java
public class ColoredItem extends Item implements ColoredStackItem {
    public ColoredItem(Settings settings) {
        super(settings);
    }

    @Override
    public Color getColor(ItemStack stack) {
        return new Color(255, 79, 0);
    }
}
```

---

## CustomHeldPoseItem

Allows an item to define its own held animation pose when used by a player.

### Methods

#### `getArmPose(ItemStack stack, PlayerEntity player)`

Returns the `BipedEntityModel.ArmPose` that should be used when holding the item.

| Parameter | Description |
|---|---|
| `stack` | The ItemStack being held. |
| `player` | The player holding the item. |

**Returns:** A `BipedEntityModel.ArmPose` defining the desired arm pose.

### Example

```java
public class CustomPoseItem extends Item implements CustomHeldPoseItem {
    public CustomPoseItem(Settings settings) {
        super(settings);
    }

    @Override
    public BipedEntityModel.ArmPose getArmPose(ItemStack stack, PlayerEntity player) {
        return BipedEntityModel.ArmPose.BOW_AND_ARROW;
    }
}
```

---

## CustomKillSourceItem

Allows an item to provide a custom `DamageSource` when killing an entity.

This can be used to customize death messages, damage attribution, and other behavior associated with the resulting damage source.

### Methods

#### `getKillSource(PlayerEntity player, ItemStack stack)`

Returns the `DamageSource` that should be associated with the kill.

| Parameter | Description |
|---|---|
| `player` | The player responsible for the kill. |
| `stack` | The ItemStack used to perform the kill. |

**Returns:** A `DamageSource` representing the custom kill source.

### Example

```java
public class CustomKillItem extends Item implements CustomKillSourceItem {
    public CustomKillItem(Settings settings) {
        super(settings);
    }

    @Override
    public DamageSource getKillSource(PlayerEntity player, ItemStack stack) {
        return player.getDamageSources().playerAttack(player);
    }
}
```

---

## ItemWithSkins

Allows an item to support multiple skins through its ItemStack NBT data.

Each skin is represented by an `Identifier`, allowing developers to associate skins with different textures or models.

### Methods

#### `getSkins()`

Returns a list of all available skin identifiers.

| Parameter | Description |
|---|---|
| None | No parameters required. |

**Returns:** A `List<Identifier>` containing the available skins.

#### `getCurrentSkin(NbtCompound nbt)`

A default method that retrieves the currently selected skin index from the provided NBT compound.

If the `skin` key does not exist, the method returns `-1`.

| Parameter | Description |
|---|---|
| `nbt` | The NBT compound containing the skin data. |

**Returns:** The currently selected skin index, or `-1` if no skin is selected.

#### `setSkin(NbtCompound nbt, int skin)`

A default method that stores the selected skin index in the provided NBT compound.

| Parameter | Description |
|---|---|
| `nbt` | The NBT compound to modify. |
| `skin` | The index of the selected skin. |

### Example

```java
public class SkinnedItem extends Item implements ItemWithSkins {
    public SkinnedItem(Settings settings) {
        super(settings);
    }

    @Override
    public List<Identifier> getSkins() {
        return List.of(
            Identifier.of("example", "textures/item/skin_1.png"),
            Identifier.of("example", "textures/item/skin_2.png")
        );
    }
}
```

**Note:** `ItemWithSkins` provides the interface for skin data management. The actual application of skins to item rendering is handled separately.

---

## OnCritItem

Allows an item to execute custom code when its holder performs a critical hit.

### Methods

#### `onCrit(ItemStack stack, LivingEntity attacker, LivingEntity target)`

Called when the implementing item is used to perform a critical hit.

| Parameter | Description |
|---|---|
| `stack` | The ItemStack used for the attack. |
| `attacker` | The entity performing the critical hit. |
| `target` | The entity receiving the critical hit. |

**Returns:** Nothing (`void`).

### Example

```java
public class CustomCritItem extends Item implements OnCritItem {
    public CustomCritItem(Settings settings) {
        super(settings);
    }

    @Override
    public void onCrit(ItemStack stack, LivingEntity attacker, LivingEntity target) {
        if (attacker instanceof PlayerEntity player) {
            player.sendMessage(Text.literal("Critical hit!"));
        }
    }
}
```

---

## OnHitSoundItem

Allows an item to define a custom sound that plays when hitting an entity.

The interface also provides methods for controlling the sound's volume and pitch.

### Methods

#### `getHitSound(World world, ItemStack stack, LivingEntity attacker, LivingEntity target)`

Returns the sound that should be played when the item hits an entity.

| Parameter | Description |
|---|---|
| `world` | The world in which the hit occurred. |
| `stack` | The ItemStack used for the attack. |
| `attacker` | The entity performing the attack. |
| `target` | The entity receiving the attack. |

**Returns:** A `SoundEvent` to be played.

#### `getPitch(ItemStack stack)`

A default method that determines the pitch of the hit sound.

**Returns:** `1.0f` by default.

#### `getVolume(ItemStack stack)`

A default method that determines the volume of the hit sound.

**Returns:** `1.0f` by default.

Both volume and pitch can be overridden to customize the resulting sound.

### Example

```java
public class CustomSoundItem extends Item implements OnHitSoundItem {
    public CustomSoundItem(Settings settings) {
        super(settings);
    }

    @Override
    public SoundEvent getHitSound(World world, ItemStack stack,
                                  LivingEntity attacker, LivingEntity target) {
        return SoundEvents.ENTITY_PLAYER_ATTACK_CRIT;
    }

    @Override
    public float getPitch(ItemStack stack) {
        return 1.5f;
    }

    @Override
    public float getVolume(ItemStack stack) {
        return 0.8f;
    }
}
```

---

## OnKillItem

Allows an item to execute custom code when its holder kills an entity.

The callback also returns a boolean that determines whether the target should die or remain alive.

### Methods

#### `onKill(ItemStack stack, LivingEntity attacker, LivingEntity target)`

Called when an entity is killed using the implementing item.

| Parameter | Description |
|---|---|
| `stack` | The ItemStack responsible for the kill. |
| `attacker` | The entity responsible for the kill. |
| `target` | The entity being killed. |

**Returns:** A boolean used by Citrine's kill handling to determine the target's death behavior.

### Example

```java
public class CustomKillItem extends Item implements OnKillItem {
    public CustomKillItem(Settings settings) {
        super(settings);
    }

    @Override
    public boolean onKill(ItemStack stack, LivingEntity attacker, LivingEntity target) {
        if (attacker instanceof PlayerEntity player) {
            player.sendMessage(Text.literal("Entity killed!"));
        }

        return false;
    }
}
```

---

## OnUserDeathItem

Allows an item to execute custom code when its holder dies.

This can be used to implement death-related effects or mechanics associated with a specific item.

### Methods

#### `onDeath(ItemStack stack, LivingEntity dead)`

Called when the player holding the implementing item dies.

| Parameter | Description |
|---|---|
| `stack` | The ItemStack associated with the death event. |
| `dead` | The entity that died. |

**Returns:** A boolean used by Citrine's death handling to determine whether the holder should die or remain alive.

### Example

```java
public class DeathEffectItem extends Item implements OnUserDeathItem {
    public DeathEffectItem(Settings settings) {
        super(settings);
    }

    @Override
    public boolean onDeath(ItemStack stack, LivingEntity dead) {
        if (dead instanceof PlayerEntity player) {
            player.sendMessage(Text.literal("Death event triggered!"));
        }

        return false;
    }
}
```

---

## ShieldBreakerItem

Allows an item to define how long an opponent's shield should be disabled after being successfully broken.

### Methods

#### `getShieldCooldown()`

Returns the duration of the shield-disable effect.

| Parameter | Description |
|---|---|
| None | No parameters required. |

**Returns:** An integer representing the shield cooldown in ticks.

Minecraft runs at 20 ticks per second.

### Example

```java
public class ShieldBreakItem extends Item implements ShieldBreakerItem {
    public ShieldBreakItem(Settings settings) {
        super(settings);
    }

    @Override
    public int getShieldCooldown() {
        return 40;
    }
}
```

In this example, shields are disabled for 40 ticks (2 seconds).

---

## UseWhileSprintingItem

Allows an item to define whether it can be used while its holder is sprinting.

### Methods

#### `canSprint(PlayerEntity user)`

Determines whether the player is allowed to use the implementing item while sprinting.

| Parameter | Description |
|---|---|
| `user` | The player attempting to use the item. |

**Returns:** A boolean indicating whether sprinting use should be permitted.

### Example

```java
public class SprintItem extends Item implements UseWhileSprintingItem {
    public SprintItem(Settings settings) {
        super(settings);
    }

    @Override
    public boolean canSprint(PlayerEntity user) {
        return true;
    }
}
```

Returning `true` allows the item to be used while sprinting.

---

## VaryingModelItem

Allows an item to use different models depending on the ItemStack, its holder, or the current transformation mode.

This is useful for items that need different appearances when held, displayed in the inventory, or used in other contexts.

### Methods

#### `getModels()`

Returns a list of all model identifiers that the item can use.

| Parameter | Description |
|---|---|
| None | No parameters required. |

**Returns:** A `List<Identifier>` containing the available model identifiers.

#### `getModel(ItemStack stack, @Nullable LivingEntity holder, ModelTransformationMode mode)`

Determines which model should be used for the item in the current rendering context.

| Parameter | Description |
|---|---|
| `stack` | The ItemStack being rendered. |
| `holder` | The entity holding the item. Can be `null` when rendering in the GUI. |
| `mode` | The current model transformation mode. |

**Returns:** An `Identifier` corresponding to one of the models returned by `getModels()`, or `null` to use the item's default model.

### Example

```java
public class MultiModelItem extends Item implements VaryingModelItem {
    private static final Identifier GUI_MODEL =
        Identifier.of("example", "item/custom_gui");

    private static final Identifier HAND_MODEL =
        Identifier.of("example", "item/custom_hand");

    public MultiModelItem(Settings settings) {
        super(settings);
    }

    @Override
    public List<Identifier> getModels() {
        return List.of(GUI_MODEL, HAND_MODEL);
    }

    @Override
    public Identifier getModel(ItemStack stack, @Nullable LivingEntity holder,
                               ModelTransformationMode mode) {
        if (mode == ModelTransformationMode.GUI) {
            return GUI_MODEL;
        }

        return HAND_MODEL;
    }
}
```

**Important notes:**

- All custom model identifiers should be included in `getModels()`.
- Returning `null` allows the item to fall back to its normal model.
- The `holder` parameter can be `null` during GUI rendering. Always account for this when accessing the holder.
- The selected model depends on the transformation mode and any additional conditions implemented by the developer.

---

## Additional Notes

- Interfaces can be combined. An item can implement multiple Citrine interfaces simultaneously.
- Default methods provide basic functionality without requiring additional overrides.
- ItemStack-specific data, such as skins, should be handled through the ItemStack's NBT rather than storing mutable state directly in the Item class.
- Some interfaces rely on client-side rendering hooks, while others are handled through gameplay events. Refer to their respective implementations when determining their execution environment.