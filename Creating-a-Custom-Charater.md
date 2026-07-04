1. Make an id for your character. It should be snake_case. Replace any char_id in the guide with this id.
2. Make the strings file for your character `res://strings/character/char_id.txt`. it should look like this:

```
:title:
	Strawman

:name:
	{"Housebroken" if trans}{"Straw Man" not trans}

:description:
	A wouge stwawman made by the pawty
	May expwode unpwedictabwy

:spell_description:
	Make all the tiles on the board bombs.

:info_title:
	Info

:info:
	An explosive chalange

:sex:
	{"F" if trans}{"M" not trans}

:pronouns:
	she/her

:height:
	5-10

:weight:
	{"144" if trans}{"140" not trans}

:occupation:
	STRAWMAN
```

3. Create the sprite for your character. You can base it off of one the vanilla character sprites. It should be at `res://source/source/characters/sprites/char_id.tscn` 
4. Create the character script at `res://source/characters/char_id.gd`. It should look like this:  
```
func _init():
 id = "char_id"
 starting_spells = ["starting_spell_id"]


func get_gender():
 if is_trans():
  return Gender.FEMALE
 else:
  return Gender.MALE
```   
(The get_gender function isn't used but may be in a future update)

5.  Create the character scene at `res://source/characters/char_id.tscn`. It should have a Node2D with the character script attached and the character sprite named `Sprite` as a child
6. In your mod script call load("res://mods/framework/character_loader.gd").add_character("char_id","starting_spell_id").  
Note that character spells do not need to be registered seperatly with the framework and should have the tag of their character's id in the spell's strings file
7. (optional) Make icons for your character. They should be 34x34 each and be in a spritesheet stacked verticlly with the trans version on the bottom. Load it and put it as the third argumant for the add_character function

### Nobody Fight. 

By default custom characters will use the lexicographer's nobody fight  
If you want a custom one follow the guide the create an enemy. you will most likely want to inherit nobody's scene `res://source/enemies/nobody.tscn` and extend it's script `res://source/enemies/nobody.gd`

Put the path the the custom nobody scene as the fourth argument to the add character function