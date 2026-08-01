1. Make up an spell id for you spell. They are usually in snake case (foggy_glasses). Any instances of `spell_id` should be replaced with whatever id you chose
2. Make the strings file for your spell `res://strings/spell/spell_id.txt`
> [!IMPORTANT]
> The strings files use tabs for indentation howerver the Godot built in text editor uses spaces and will automatilly replace tabs with spaces when editing a file. Make sure to press Edit>indentation>convert indentation to tabs or use an external text editor for editing strings files

The strings file for you spell should follow this template
```
:name:
	Spell Name

:description:
	Longer description shown when hovering over the spell 

:label:
	Simple discription of effects. Often 3 words or less

:charge_characters:
	o
or
:charge_catagory:
	one of: common, uncommon, rare, unlimited (no charge requirement), limited (doesn't recharge), auto (recharges after submitting)

:max_charge:
	2

optional:
:flags:
	removes_word discharge_on_load (id of a character if its a character spell)
```

3. Create the spell script in `res://source/spells/spell_id.gd` it should inherit Spell if you don't select a tile to affect or TileModifierSpell if it does. Look at the spells already in the game or the foggy glasses for examples of spell scripts
4. Create a mod script to load your spell into the spell framework. 

```
func _ready():
	SpellLoader.add_spell("spell_id",1.0,Globals.SPELL_CATEGORY.OFFENSIVE)
```

5. optional: Put the spell's sprite in `res://arte/spells/spell_id.png` 

## Character Spells

Character spells aren't a part of the spell pool, but the SpellLoader still needs to know about them.
```
add_spell_data("spell_id")
```
This creates the proper data for the spell, without adding it to the spell pool.

Also, make sure you put one of the ids of the vanilla characters in the spells flags so the spell can't be replaced. It doesn't matter which character you put.
