1. Come up with an id for your effect, for the rest of this guide replace `effect_id` with the id your chose.
2. Create the strings file for spell in `res://strings/status/effect_id.txt`. This is the strings file for the negative effect as an example
```
:name:
	Negative

:description:
	Tile has a negative value.

:flags:
	no_faceless_effect harmful
```

3. Create the script for your status in `res://source/tile_status/effect_id.gd` it should extend status. In you status' script add the following function override:
```
func update_frame() -> void :
	tile.tile_sprite.set_frame(0)
	tile.tile_sprite.update_texture()
```
4. Create any functions that your effect need to function. There are 4 times your spells scripts will be called by the framework:   
   * When a word is submitted, passing the tile board as an argument
   * For every tile with the effect in the word and For every a tile with the effect on the board these functions should be used to update the intents above the tile board, the word builder and the instance of your status on that tile will be passed as arguments
   * To get the value multiplier for a tile with the status on it, the tile will be passed as an argument  

5. In your mod's script call  
```
TileStatusLoader.add_tile_status("effect_id",preload("path/to/plastic_tile_texture"),preload("path/to/wood_tile_texture"))
```
then add you status' functions to TileStatusLoader.word_affects, TileStatusLoader.board_affects, TileStatusLoader.trigger_funcs, and TileStatusLoader.tile_value_multiplier_functions.

6. If your tile has a custom letter, value, or deboss(shadow under letter) color, add an entry to tile_face_color, tile_value_color, or tile_deboss_color with the key of you status' id and the value of an array of two colors, the first used for wood tiles and the second for plastic tiles.

