
## Enemy Damage Multipliers  
| Name | Explanation | Default Value | Observation |  
| :------------------------------- | :---------------------------------------------------------- | :------------: | :---------------------------------------------------------- |  
| **goomba_damage_multiplier** | How much damage the character takes from Goombas (percentage). | 100 | — |  
| **bat_damage_multiplier** | How much damage the character takes from bats (percentage). | 100 | — |  
| **piranha_plant_damage_multiplier** | How much damage the character takes from Piranha Plants (percentage). | 100 | — |  
| **flying_enemy_damage_multiplier** | How much damage the character takes from flying enemies (percentage). | 100 | Includes Bullet Bills, Bokkends, Haunted Chairs, Spindrifts, Fly Guys, and Snufits. |  
| **water_enemy_damage_multiplier** | How much damage the character takes from fish, sharks, clams, and eels (percentage). | 100 | — |  

If the damage multiplier is set to 1000, the character will explode when git by the enemy.

If the damage multiplier is set to -1, the enemy will die when character is hited.

---

## Hazard Damage Multipliers  
| Name | Explanation | Default Value | Observation |  
| :------------------------------- | :-------------------------------------------------------------- | :------------: | :------------------ |  
| **disable_fall_damage**       | 	Disable fall damage. | false | —  |
| **disable_burning**       | 	Disable burning. | false | —  |
| **burning_damage_multiplier** | How much damage the character takes when burning (percentage). | 100 | — |  
| **lava_damage_multiplier** | How much damage the character takes from lava (percentage). | 100 | — |  
| **bad_gas_damage_multiplier** | How much damage the character takes from bad gas (percentage). | 100 | — |  
| **water_damage_multiplier** | How much damage the character takes when holding their breath underwater (percentage). | 100 | — |  
| **snow_water_damage_multiplier** | How much damage the character takes when holding their breath in snow water (percentage). | 100 | — |  

---

## Healing  
| Name | Explanation | Default Value |
| :--------------------------- | :----------------------------------------------------------- | :------------: | 
| **disable_coin_heal** | Disables healing from coins. | false | — |  
| **coin_heal_multiplier** | Adjusts healing from coins (percentage). | 100 | Can be negative, causing coins to deal damage instead of healing. |  
| **disable_breath_heal** | Disables healing when breathing at the water surface. | false | — |  

---
## Etc
| Name | Explanation | Default Value |
| :--------------------------- | :----------------------------------------------------------- | :------------: | 
| **disable_damage**       | 	Disable damage. | false | 
| one_hit       | The character die after being hit once. | false |  
| explode_on_death       |  Creates a small explosion on death.| false |