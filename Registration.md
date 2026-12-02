# Overview

As of version `1.0.3-r2`, Citrine provides *Simple Registries*, which essentially serve as a way to quickly and cleanly register objects.

All registries are provided under:

`package org.carpentry.citrine.api.registration`

**Currently provided registries:**

| Registry | Purpose |
| -------- | ------- |
| `SimpleItemRegistry` | Items |
| `SimpleBlockRegistry` | Blocks |
| `SimpleGroupRegistry` | ItemGroups |
| `SimpleBlockEntityRegistry` | Block Entity Types |
| `SimpleEnchantmentRegistry` | Enchantments |
| `SimpleEntityTypeRegistry` | Entity Types |
| `SimpleFluidRegistry` | Fluids |
| `SimpleSoundRegistry` | Sound Events |
| `SimpleStatusEffectRegistry` | Status Effects |

## Simple Registration

To use Citrine's simple registration, simply instantiate the registry required in your registration class.

**Example:**

```java
public class TestItems {
    static SimpleItemRegistry ITEMS = new SimpleItemRegistry(TestMod.MOD_ID);

    public static final Item TEST = ITEMS.register("test_item", new TestItem(new Item.Settings()));
}
```
This creates and registers an item with the settings given.

Additionally, Citrine provides a single *clumped* registry class, containing all simple registries available. `ClumpedSimpleRegistries`

To use it, instantiate it in your mod's main initializer.

```java
public class TestMod implements ModInitializer {

    public static final String MOD_ID = "testmod";

    public static final ClumpedSimpleRegistries REGISTRIES =
            new ClumpedSimpleRegistries(MOD_ID);

    @Override
    public void onInitialize() {
        TestItems.initialize();
    }
}
```

Then, in `TestItems`:

```java
public class TestItems {

    static SimpleItemRegistry ITEMS =
            TestMod.REGISTRIES.ITEM;

    public static final Item TEST = ITEMS.register(
            "test",
            new Item(new Item.Settings())
    );

    public static void initialize() {}
}
```

## Creating a custom registry

Simple Registries can also be created easily, simply create your simple registry, extending `SimpleRegistry<T>`.

**Example:**

```java
public class SimpleBlockEntityRegistry extends SimpleRegistry<BlockEntityType<?>> {
    public SimpleBlockEntityRegistry(String modId) {
        super(Registries.BLOCK_ENTITY_TYPE, modId);
    }
}
```
This creates a simple registry for `BlockEntityType<?>` objects.