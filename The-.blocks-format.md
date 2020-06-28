The .blocks format is a simple file format used to store and load ships and buildings in the mod, a player can setblock a ship_builder or a structure_builder and then stand on it to see the corners, when right clicked the structure will be saved as (number).blocks in your config folder under Blockwake/ships or Blockwake/buildings ships only allow certain materials to be used wheras structures can use any. 

The .blocks format is currently slightly unsafe it uses Blockstate IDs which may cause problems further down the line, this may be changed in the future
the format is such:
`(blockstate id) (relx) (rely) (relz)`
with one block per line, where relx/y/z refer to the relative coordinates from the builder block

A player can spawn any structure as physical blocks using the .blocks loader (textured as a stick) by renaming it to the name of the file they want to load and using or shift-using the item for loading ships and buildings respectively

A player could theoretically in the mods current state, make there own ship and replace the contents of one of the default files with that, however config may forceload over the top of it