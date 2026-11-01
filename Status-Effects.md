## Overview

Currently, Citrine only provides one interface for status effects, being `UnclearableStatusEffect`.

**Package:** `org.carpentry.citrine.api.effect`

## Unclearable Status Effect
Makes a status effect unclearable via means such as milk or `/effect clear`.

```java
public class UnclearableEffect extends StatusEffect implements UnclearableStatusEffect {
    protected UnclearableEffect(StatusEffectCategory category, int color) {
        super(category, color);
    }
}
```
Creates an unclearable status effect.