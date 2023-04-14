**Fluidized Tanks doesn't really need a wiki, but here is the following json configuration for if you want to define your own tank:**

-----------------------------------------------------------------------------------------------------------------------------------------------

The json file name and folder it resides in determines the id of your tank:

For example: the file `fluidizedtanks/diamond.json` describes a tank of id: `fluidizedtanks:diamond`
```json
{
  "capacity": 100000, 
  "colour": "0x4AEBE4"
}
```

The above json declares the tank `fluidizedtanks:diamond` having the capacity of `100000mb` with the colour `0x4AEBE4`.

As of 0.1, the current properties definable for a tank are the following:
- `capacity` takes a number, not bigger than max integer
- `colour` takes either a number, or a hex string

-----------------------------------------------------------------------------------------------------------------------------------------------

As for recipes, or any other means of getting the item, give the item a string nbt tag with the name `TankDefinitionId`, and have the value to be your tank's id, this should properly convert the tank item.