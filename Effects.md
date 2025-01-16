# Effect list
Below are all the UWS effects, along with their associated items, triggering methods, and the minimum required data for triggering.
| Effect | Item | Triggering | Required data |
| --- | --- | --- | --- |
| Anchor | Voidbox | advancement | `custom_data` |
| Edging | Bloodlust | advancement | enchantment or `custom_data` |
| Eternity | Exodus | advancement | enchantment or `custom_data` |
| Explosion | Excalibur | enchantment | enchantment |
| Goldregen | Golden Head | advancement | `consumable` and `custom_data` |
| Homing | Artemis' Bow | enchantment | enchantment |
| Lifesteal | Death's Scythe | enchantment | enchantment |
| Lightning Strike | Axe of Perun | enchantment | enchantment |
| Resilience | Barbarian Chestplate | enchantment | enchantment |
| Shatter | World Breaker | enchantment | enchantment |
<br>

# Customization
## Anchor
| Key | Description | Default value |
| --- | --- | :---: |
| `particle_id` | Particle played when teleporting | `minecraft:large_smoke` |
| `particle_spread` | Particle delta | 1 |
| `particle_speed` | Particle speed | 0 |
| `particle_count` | Particle count | 5 |
| `sound_event_mark_location` | Sound played when placing first block | `minecraft:entity.ender_dragon.hurt` |
| `sound_pitch_mark_location` | Pitch of the above sound | 0.5 |
| `sound_event_teleport` | Sound played when teleporting | `minecraft:entity.enderman.teleport` |
| `sound_pitch_teleport` | Pitch of the above sound | 1 |
| `use_cooldown` | Cooldown ticks between each teleport | 0 |
## Edging
| Key | Description | Default value |
| --- | --- | :---: |
| `kill_count` | Total mobs killed | 0 |
| `tier0_level` | Default sharpness level | 5 |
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
| `use_cooldown` | Cooldown ticks between increases in kill count | 1 |
## Eternity
| Key | Description | Default value |
| --- | --- | :---: |
| `effects` | List of status effects to be applied | *N/A* |

## Editing continues...