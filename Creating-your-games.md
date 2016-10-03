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

You configuration nodes go to be added like this: **minigames.{gamename}.{node}**

###Getting your nodes

Well, now you add your nodes to the config.yml file, now you can get the values:

`getConfigNode(String node, Class<E> type)` Use this method to get configuration values, in node argument only put the string you put when register nodes (ex: win) and in type argument put the type of the value you wan't to get (ex: Integer.class) (Also the plugin go to return this node value **minigames.{gamename}.{node}**)

`getStringNode(String node, String... replacers)` This is like the other method but like string shortcut and placeholder support, in argument one set the node you wan't to get (ex: win) and in second argument set the replaces (Or empty for don't use replacers):


For make a replace when you need register string like this (_You have {points} points!_)

And when your use the string config you can add this in replacers (_{points}:1_)

Congrats now you can add configurable parts to your games!

##Database Stats API

When you add new game it go to generate new table in your database, with the columns:
* player
* timesPlayed

###Setup database columns

Is similar to configuration API, override the method `registerDBStats(LinkedHashMap<String, String> stats)` and add the values to the `stats` argument, in key set the column name (ex: points) and in value set the sql type (ex: INT(10))

> Note 1: Add all stats to first argument or the stats can't be pushed successfully

> Note 2: All stats generate a configuration node for make translations when player use stats/top commands for generate that string in Upper-Lower case with spaces (ex: Times Played) register your name stats like this (ex: helloWorld mobsKilled) and not like this (ex: helloworld, mobskilled)

##Other APIS

I made other apis to make easier the game creation some of this functions you can find it in `mx.com.rodel.utils.Helper` and i think you can understand what is their function

But i made others for more specific things:

###Timer/Cooldown API

This api is used in all games, you can check it opening WhackAMole in my test server i start making a cooldown in each game but i think all games need it

For initialize timer (No start) make new local variable with the class constructor `mx.com.rodel.utils.TimerAPI` and in argument 1 set the time in milliseconds (ex: 1000 [1 second])

Then use `start()` function to start the count

Now you can use `getRemaining()` to get the remaining time in milliseconds

And in your `loop()` minigame function you can check if the timer end with `isFinished()`

If you need restart the cooldown execute again `start()` and if you need change the end time redefine again your variable

But you probably need add information of the cooldown to players ingame, for this you can use `sendToAllClients(ItemStack item, int slot)` from Game class and `getItemTimer()` from TimerAPI class, this go to return a clock the name/amount of remaining time their name can be changed in config.yml (mbg.timer)

> Note: Is recommended add it in loop





