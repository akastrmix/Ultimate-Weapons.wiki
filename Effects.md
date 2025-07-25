- [简体中文](https://github.com/akastrmix/Ultimate-Weapons/wiki/%E6%95%88%E6%9E%9C)
# Effect list
Below are all the UWS effects, along with their [associated items](https://github.com/akastrmix/Ultimate-Weapons/wiki/Items), triggering mechanics, and the minimum required data for triggering.
| Effect | Item | Triggering | Required data |
| --- | --- | --- | --- |
| Anchor | Voidbox | advancement | `custom_data` |
| Edging | Bloodlust | advancement | `custom_data` |
| Eternity | Exodus | advancement | `custom_data` |
| Explosion | Excalibur | enchantment | enchantment |
| Goldregen | Golden Head | advancement | `consumable` and `custom_data` |
| Homing | Artemis' Bow | enchantment | enchantment |
| Lifesteal | Death's Scythe | enchantment | enchantment |
| Lightning Strike | Axe of Perun | enchantment | enchantment |
| Raze | War Pick | enchantment | enchantment |
| Replenish | Cultivator's Hoe | enchantment | enchantment |
| Resilience | Barbarian Chestplate | enchantment | enchantment |
| Shadow Step | Shadow Blade | advancement | `consumable` and `custom_data` |
| Shatter | World Breaker | enchantment | enchantment |
| Smelting | Smelter's Pickaxe | enchantment | enchantment |
<br>

# Customization
Below are the customizable options for each UWS effect with explanations and default values. For instructions on how to customize an effect, [visit here](https://github.com/akastrmix/Ultimate-Weapons?tab=readme-ov-file#customize-item--effect).
<br><br>
## Anchor
| Field | Description | Default value |
| --- | --- | :---: |
| `can_be_broken_by` | Items required to break and collect the Anchor block | `#uws:can_break_anchor` |
| `force_origin_view` | If enabled, player's rotation will be restored to the original placement when teleporting | false |
| `particle_id` | Particle played before teleporting | `minecraft:large_smoke` |
| `particle_spread` | Particle delta | 1 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 5 |
| `sound_event_mark_location` | Sound played when placing the first block to mark location | `minecraft:entity.ender_dragon.hurt` |
| `sound_pitch_mark_location` | Pitch of the marking sound | 0.5 |
| `sound_event_teleport` | Sound played when teleporting | `minecraft:entity.enderman.teleport` |
| `sound_pitch_teleport` | Pitch of the teleporting sound | 1 |
| `use_cooldown` | Cooldown ticks between teleport attempts | 0 |
## Edging
| Field | Description | Default value |
| --- | --- | :---: |
| `kill_count` | Total mobs killed | 0 |
| `tier0_level` | Initial sharpness level | 5 |
| `tier1_level` | Tier 1 sharpness level | 6 |
| `tier1_requirement` | Kills required to upgrade to tier 1 | 100 |
| `tier2_level` | Tier 2 sharpness level | 7 |
| `tier2_requirement` | Kills required to upgrade to tier 2 | 250 |
| `tier3_level` | Tier 3 sharpness level | 8 |
| `tier3_requirement` | Kills required to upgrade to tier 3 | 500 |
| `tier4_level` | Tier 4 sharpness level | 9 |
| `tier4_requirement` | Kills required to upgrade to tier 4 | 1000 |
| `tier5_level` | Tier 5 sharpness level | 10 |
| `tier5_requirement` | Kills required to upgrade to tier 5 | 2500 |
| `use_cooldown` | Cooldown ticks between kill count updates | 1 |
## Eternity
| Field | Description | Default value |
| --- | --- | :---: |
| `effects` | List of status effects to be applied | *N/A* |
| `use_cooldown` | Cooldown ticks between activations | 40 |

The `effects` field in the table is an array `[]`, where each object `{}` represents a status effect applied to the target upon activation. You can add an infinite number of effects by including additional objects in the array.

**Inside a status effect:**
| Field | Description | Default value |
| --- | --- | :---: |
| `id` | Effect id | *N/A* |
| `duration` | Effect duration | *N/A* |
| `amplifier` | Effect amplifier | *N/A* |
| `hide_particles` | Whether to hide effect particles | false |
<br>

> [!NOTE]
> At least one object `{}` in the `effects` array is required for the customization of status effects. Objects with missing or incorrectly formatted arguments in the array will be skipped during execution.
## Explosion
| Field | Description | Default value |
| --- | --- | :---: |
| `damage` | Damage dealt on hit | 5 |
| `damage_type` | Damage type | `uws:true_damage` |
| `particle_id` | Particle played at the target on hit | `minecraft:cloud` |
| `particle_spread` | Particle delta | 0 |
| `particle_speed` | Particle speed | 1 |
| `particle_count` | Particle count | 30 |
| `sound_event` | Sound played at the target on hit | `minecraft:entity.generic.explode` |
| `sound_pitch` | Pitch of the sound played on hit | 1 |
| `use_cooldown` | Cooldown ticks between activations | 100 |
## Goldregen
| Field | Description | Default value |
| --- | --- | :---: |
| `effects` | List of status effects to be applied | *N/A* |
| `sound_event` | Sound played after consuming an item | `minecraft:entity.generic.eat` |
| `sound_pitch` | Pitch of the sound played after consuming the item | 1 |
| `use_cooldown` | Cooldown ticks between consumptions | 20 |

The `effects` field in the table functions the same as in the previous **Eternity** section. For details, please [refer here](https://github.com/akastrmix/Ultimate-Weapons/wiki/Effects#eternity).
## Homing
| Field | Description | Default value |
| --- | --- | :---: |
| `effective_probability` | Probability of the arrow being effective (0 to 1) | 1 |
| `effective_time` | Time duration in ticks the arrow remains effective (-1 for infinite) | -1 |
| `ignored_entities` | Entity types for the arrow to ignore | `#uws:homing_ignored` |
| `tracking_radius` | Distance at which an effective arrow homes in on the target | 6 |
| `tracking_acceleration` | Speed added to the arrow per tick while tracking | 100 |
| `tracking_speed_limit` | Maximum speed the arrow can reach while tracking | 3000 |
| `disable_crit` | Whether arrow crits are disabled | true |
| `particle_id` | Particle trails of the arrow | `minecraft:witch` |
| `particle_spread` | Particle delta | 0 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 1 |
| `use_cooldown` | Cooldown ticks between effective shots | 0 |
<br>

> [!TIP]
> In this context, the speed of an arrow shot at full charge typically reaches around 3000, while an uncharged shot reaches just over 300.
## Lifesteal
| Field | Description | Default value |
| --- | --- | :---: |
| `damage_percentage` | Percentage of the target’s health to drain | 25 |
| `heal_percentage` | Percentage of the damage dealt to heal | 25 |
| `item_damage_multiplier` | Multiplier applied to item damage based on dealt damage | 50 |
| `particle_id` | Particle played at the target on hit | `minecraft:block{block_state:"minecraft:redstone_block"}` |
| `particle_spread` | Particle delta | 0.125 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 50 |
| `sound_event` | Sound played at target on hit | `minecraft:entity.item.break` |
| `sound_pitch` | Pitch of the sound played on hit | 0.8 |
| `use_cooldown` | Cooldown ticks between uses | 0 |
## Lightning Strike
| Field | Description | Default value |
| --- | --- | :---: |
| `damage` | Damage dealt on hit | 4 |
| `damage_type` | Damage type | `uws:true_damage` |
| `lightning_immunity` | Immunity to lightning damage for players within bolt range | true |
| `use_cooldown` | Cooldown ticks between activations | 140 |
## Raze
| Field | Description | Default value |
| --- | --- | :---: |
| `valid_blocks` | Blocks that can be destroyed by the explosion | `#uws:raze_valid_blocks` |
| `mode` | destroy / keep / replace | destroy |
| `item_damage_multiplier` | Multiplier applied to item damage on activation | 50 |
| `particles` | List of particles to be played | *N/A* |
| `sound_event` | Sound played at the broken block when activating | `minecraft:entity.generic.explode` |
| `sound_pitch` | Pitch of the sound played when activating | 1 |
| `use_cooldown` | Cooldown ticks between activations | 40 |

**Inside a particle:**
| Field | Description |
| --- | --- |
| `id` | Particle id |
| `spread` | Particle delta |
| `speed` | Particle speed |
| `count` | Particle count |
## Replenish
| Field | Description | Default value |
| --- | --- | :---: |
| `replant_protection` | When enabled, a temporary entity is spawned upon replanting to prevent accidental breaking | true |
| `item_damage_multiplier` | Multiplier applied to item damage on activation | 0 |
| `particle_id` | Particle played at the replanted crop when activating | `minecraft:mycelium` |
| `particle_spread` | Particle delta | 0.125 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 5 |
| `sound_event` | Sound played at the replanted crop when activating | `minecraft:intentionally_empty` |
| `sound_pitch` | Pitch of the sound played when activating | 1 |
| `use_cooldown` | Cooldown ticks between activations | 0 |
## Resilience
| Field | Description | Default value |
| --- | --- | :---: |
| `effects` | List of status effects to be applied | *N/A* |

The `effects` field in the table functions the same as in the previous **Eternity** section. For details, please [refer here](https://github.com/akastrmix/Ultimate-Weapons/wiki/Effects#eternity).
## Shadow Step
| Field | Description | Default value |
| --- | --- | :---: |
| `effects` | List of status effects to be applied | *N/A* |
| `duration` | Time duration in ticks the state remains active, matching the duration of the status effects | 200 |
| `deactivate_conditions` | Conditions under which the state will be forcibly deactivated, available options: `hit`, `crit_hit`, `taken_hit`, `taken_crit_hit` | `[crit_hit,taken_hit]` |
| `particle_id` | Particle played at the player when activating | `minecraft:large_smoke` |
| `particle_spread` | Particle delta | 0.2 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 30 |
| `sound_event_activate` | Sound played at the player when activating | `minecraft:entity.generic.extinguish_fire` |
| `sound_pitch_activate` | Pitch of the sound played when activating | 1 |
| `sound_event_deactivate` | Sound played at the player when deactivating | `minecraft:entity.generic.extinguish_fire` |
| `sound_pitch_deactivate` | Pitch of the sound played when deactivating | 1 |
| `use_cooldown` | Cooldown ticks applied after the state ends | 600 |

The `effects` field in the table functions the same as in the previous **Eternity** section. For details, please [refer here](https://github.com/akastrmix/Ultimate-Weapons/wiki/Effects#eternity).
## Shatter
| Field | Description | Default value |
| --- | --- | :---: |
| `valid_blocks` | Blocks that can be affected by the effect | `#uws:shatter_valid_blocks` |
| `mode` | destroy / keep / replace | destroy |
| `item_damage_multiplier` | Multiplier applied to item damage on activation | 100 |
| `particle_id` | Particle played at the target block when activating | `minecraft:gust_emitter_small` |
| `particle_spread` | Particle delta | 0 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 1 |
| `sound_event` | Sound played at the target block when activating | `minecraft:entity.generic.explode` |
| `sound_pitch` | Pitch of the sound played when activating | 1 |
| `use_cooldown` | Cooldown ticks between activations | 20 |
## Smelting
| Field | Description | Default value |
| --- | --- | :---: |
| `xp_multiplier` | Multiplier applied to the values of dropped XP (disabled if set to 0 and below) | 1 |
| `item_damage_multiplier` | Multiplier applied to item damage on activation | 0 |
| `particle_id` | Particle played at the dropped ore when activating | `minecraft:flame` |
| `particle_spread` | Particle delta | 0.2 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 10 |
| `sound_event` | Sound played at the dropped ore when activating | `minecraft:intentionally_empty` |
| `sound_pitch` | Pitch of the sound played when activating | 1 |
| `use_cooldown` | Cooldown ticks between activations | 0 |