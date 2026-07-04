1. Make up an id for your enemy. They are usually in snake case (foggy_glasses). Any instances of `enemy_id` should be replaced with whatever id you chose
2. Make a strings file for your enemy `res://strings/enemies/enemy_id.txt` with the following format:
```
:name:
	Enemy Name

:phonebook:
	Enemy phonebook entry
```

3. Create a scene and script for your enemy in `res://source/enemies` named enemy_id.tscn and enemy_id.gd.
The enemy script should extend Enemy. Look at the vanilla enemies and the paparazzi scripts for examples. Additionally, differently from vanilla enemies, you need to define _get_health_scaling() which returns an array of length 4 for health values at different difficulties.
4. Create the scene for your enemy sprite `res://source/enemies/sprites/enemy_id_sprite.tscn`. It should be an inherited scene of `res://source/battle_unit_sprite.tscn` 
The AnimPlayer must have a flinch animation and should preferably have a dying and die animation as well as any animations for attacks
5. In your mod script call `load("res://mods/framework/enemy_loader.gd").add_enemy("enemy_id",act,floor)` replacing act and floor with the act and position in the act that your enemy will appear in respectively.

Although it is no longer included in the mod, the repo still contains an example enemy named paparazzi for reference