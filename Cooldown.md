# Overview

Citrine provides a stack-based cooldown system that stores cooldown data directly in an ItemStack's NBT. Unlike vanilla's player-based item cooldowns, this allows individual item stacks to maintain independent cooldowns.

**Package:** `org.carpentry.citrine.api.cooldown`

## StackCooldownManager

StackCooldownManager provides static methods for setting, checking, tracking, and clearing stack cooldowns.

### Setting a cooldown

```java
StackCooldownManager.setCooldown(world, stack, 100);
```

Sets a cooldown of 100 ticks on the specified item stack.

