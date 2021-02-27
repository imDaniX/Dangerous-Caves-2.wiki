# Caves Aging
The most ambitious feature is the Caves Aging. It automatically "ages" nearby caves, so these are looking more wild over time. To be more specific - it adds vines, small rocks, stalagmites into caves, changes stone types and removes torches.
***
## Configuration
```yaml
enabled: true
```
Controls whether or not the feature is enabled.
```yaml
worlds:
  - world
```
[List of worlds](Config#Worlds) where aging will be processed.
```yaml
chance: 50
```
[Chance](Config#Chances) of caves near player will be affected. Checking every [WORLD tick](Config#Ticks).
```yaml
use-chance-per-chunk: false
```
Use `chance` option per chunk near players rather than just per player.
