First of all, you will need to download the UHC mod, that is only required on the Minecraft server. Note that the [Plasmid API](https://github.com/NucleoidMC/plasmid) is required for the UHC mod to work.

You will configure the UHC using a [data pack](https://minecraft.fandom.com/wiki/Data_Pack). You can learn how to create a data pack on the [official Minecraft wiki](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack).

Navigating through the original UHC data pack will help you understand how it all works and what are the default configurations, so it is also a good thing to extract the `resources/data` folder from the JAR file. In this tutorial you will add our own game with your own data pack.
_Note: You can always override the original UHC data pack._

## Creating a Game Config
Plasmid provides data pack support for the `games` folder in order to create game configurations through JSON files. You can learn more about it on [the Plasmid wiki](https://github.com/NucleoidMC/plasmid/wiki/Getting-Started#creating-a-config). The UHC currently provides a single `type` of game: `uhc:uhc` and you will use that as well. Then, set up a name using the `name` or `translation` key. Now, you need to know about the UHC-required JSON keys:

### `players`
This key is a custom player config JSON object provided by Plasmid that defines how much players are needed to start the game:
- `min` - The bare minimum amount of players required for the game to even work
- `max` - The ideal maximum amount of players required for the game 
- `threshold` (optional, `min` by default) - The ideal minimum amount of players 
- `countdown` (optional)
  - `ready_seconds` (optional, 30 by default)
  - `full_seconds` (optional, 5 by default)

Example:
```json
"players": {
  "min": 1,
  "threshold": 2,
  "max": 10,
  "countdown": {
    "ready_seconds": 45,
    "full_seconds": 10
}
```