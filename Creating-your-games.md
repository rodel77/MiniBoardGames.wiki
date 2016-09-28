For make your own games on MiniBoardGames spigot plugin you need to own one copy of the plugin and follow these steps:

## Setup

All minigames go to be written in Java using MBG API then create a new java project and add MiniBoardGames (version).jar to project library

Then create a class and extend it from **_mx.com.rodel.games.Game_** this is a abstract class and now here you can start to develop your first game

> Note: You can add all extended class you want, and the plugin go to load it, then you can make minigame packs in one Java Project

## Writing your first game

When you extend the class it go to throw you a error saying you need to add unimplemented methods, those functions is information for your game then add it:

`getName()` In this method write the name of the name in upper-lower without spaces case (ex: MySuperFunnyGame)

> Note: This name is for commands/stats and raw programming names and display name in GUI, Play Menu or others names for players can be changed in **config.yml**

`getMinPlayers()` In this method write the minimum players to join in the game (ex: 1)

`getMaxPlayers()` In this method write the maximum players to join in the game (ex: 2)

`getIcon()` In this method set the icon of your game, this icon go to be display when player use /mbg play (ex: `Material.STONE`)

`getMinigameNameColor()` In this method set the color for the game name in GUI, Play Menu or others (ex: ChatColor.RED)

**Optional** `getGUISize()` In this method you can set the gui size, i create 2 constants BIG_GUI = 54 and SMALL_GUI = 27 (ex/default: 54)

Now you need to override `onGameStart()`, in this method you can write all code to initialize your game like GUI items, play vars, card decks, timers etc, and this method go to be executed when the game start

Congrats you make your first GUI Game! 

> Note: You don't need worry about create all guis, close system or manage games because MBG API make all these things, only worry about game rules items in screen and gameplay

##Instance (It's only a clarification for questions)

Your custom minigame class is a instance for each gameplay (Isn't a global instance)

Then when the game end the instance can't handle more events

And when player use /mbg play - /mbg force your class go to be initialized and added to current gameplays list

This is for some people that thing they can save variables like times played and go to stay all the time

##Inventories

This plugin create one inventory for each player in the game, and you can get all inventories/players with `players HashMap`

I create this "client-side" (But managed from the server) inventory system for create games like Naval Battle, Private card games etc

But for make easier item system i create these functions:

###Methods for specific player

`getClientInventory(UUID uuid)` Get player GUI

`getItem(UUID uuid, int slot)` Get item from player GUI

`sendItem(UUID uuid, ItemStack item, int slot)` Put item in specific player GUI

`sendItem(UUID uuid, int slot, Material, int data, int amount, String name)` Same as last method but with quick item creator

`createItem(Material material, int data, int amount, String name)` It's only a simple item creator

`mergeItem(UUID uuid, int from, int to, boolean replace)` Move/Replace item trough slots

`removeItem(UUID uuid, int slot)` Put air in specific slot

###Methods for all players

`sendItemToAll(ItemStack item, int slot)` Put item in all players GUI

`sendToAllClients(ItemStack item, int slot, Material material, int data, int amount, String name)` Same as last method but with quick item creator

Then with this methods you can make a function to draw cards to specific player

And when player put the card send the card to all clients

##Other methods (Override)

You now you need override `onGameStart()` for initialize all variables/send first items but i made more methods/events for override:

`loop()` Override this method and each 5 ticks will be called

`onPlayerClickOnGUI(InventoryClickEvent e)` Override this method and when players click in gui from your instance will be called

`registerConfigNodes(HashMap<String, Object> nodes)` Override this method and add your config nodes to argument 1 then return the argument 1 [More info about configuration API](https://github.com/rodel77/MiniBoardGames/wiki/Creating-your-games#configuration-api)

`registerDBStats(LinkedHashMap<String, String> stats)` Override this method and add your stats to argument 1 then return the argument 1 [More info about database stats API](https://github.com/rodel77/MiniBoardGames/wiki/Creating-your-games#database-stats-api)

> Note: This method has a clean return, MBG don't call this function if player click in -999 or player is spectator and also only call it if the player is in `players HashMap`

##Other methods (Utilities)

`getCover()` Return a black plane glass without name for games background

`endGame(boolean registerStats)` Close the gui and remove current instance from gameplay list

##Configuration API

I create a Configuration API for create configurable strings/rules/others in your games.

###Setup configuration nodes

Override `registerConfigNodes(HashMap<String, Object> nodes)` add your nodes to argument 1 and return it. Example:

`
@Override

	public HashMap<String, Object> registerConfigNodes(HashMap<String, Object> nodes) {

		nodes.put("win", "&aYou win {points} points!");

                nodes.put("points", 10);

		return nodes;

	}
`

##Database Stats API

