# GamesToMonitor Class Structure

```
public class GamesToMonitor
{
     public string Game { get; init; } = null!;
     public CommandExecutionMethod Protocol { get; init; }
     public string? RconPortVariable { get; set; }
     public string? RconPasswordVariable { get; set; }
     public string? RconPassword { get; set; }
     public string? Command { get; set; }
     public string? QueryPortVariable { get; set; }
     public string? MaxPlayerVariable { get; set; }
     public string? MaxPlayer { get; set; }
     public string? PlayerCountExtractRegex { get; set; }
}
```

This is the class structure of what it will try to read when it reads the GamesToMonitor.json, but the only required fields for each Server you want to monitor are the Game and the Protocol you want to use. The rest of the variables are dependent on the protocol you choose to use. Let me show you...

## A2S (Steam Query)
```
{
    "Game": "ARK: Survival Evolved",
    "Protocol": "A2S",
    "QueryPortVariable": "QUERY_PORT"
}
```

This is an example of an ARK: Survival Evolved server. Since you chose the A2S protocol, you only need to give either the Query Port Variable, where the Bot can find the Query port. From this point on, the bot will request the information of a server through Steam.

## RCON
```
{
    "Game": "ARK: Survival Ascended",
    "Protocol": "RCON",
    "RconPortVariable": "RCON_PORT",
    "RconPasswordVariable": "ARK_ADMIN_PASSWORD",
    "Command": "ListPlayers"
}
```

This is another example, but this time with an ARK: Survival Ascended server (It doesn't use Steam, so no A2S is possible). Since this is using RCON as the protocol, you will need to provide it with a bit more information, as it relies on in-game commands to determine the current player count. You still have your typical Game and Protocol variables, but now you have the Rcon port, Rcon Password, and Command variables to worry about. Finally, you will need to specify what command the bot can use to get the player count of the server, which varies from game to game (not every game will have one).

## Java Minecraft
```
{
    "Game": "Forge Minecraft",
    "Protocol": "MinecraftJava",
    "QueryPortVariable": "SERVER_PORT"
}
```
## Bedrock Minecraft
```
{
    "Game": "Purpur-Geyser-Floodgate",
    "Protocol": "MinecraftBedrock",
    "QueryPortVariable": "SERVER_PORT"
}
```

Here we have Java and Bedrock Minecraft, which have their own communication protocol. To simplify the process for every user hosting a Minecraft server, I have adopted both Java and Bedrock Minecraft communication protocols. These are similar to A2S, in which they only require the Game Name, Protocol, and Query port. Since the query is universal, no matter what modification of Minecraft you play, you don't need to provide more information than that.

## Side Note!
Since all the games provide a different response when asked the player count, all of these protocols can take advantage of the PlayerCountExtractRegex variable, where you supply a regex that will extract the current player count from the response the server provides. I plan to extract the player count without having to provide that in the future, but that requires a lot of testing and installing every type of game available on Pelican to test the responses from the server when 0,1, and 2 players are on the server. All of which would take quite a bit of time to test because I don't own all of those games, and I am doing this in my spare time.<br><br>

If you want to help integrate your favorite games into this list of automatically supported games. Open an Issue with the Game name, Protocol used, and Server response for 0, 1, and 2 Players in the game, and I'll take a look at it and implement it as soon as possible. Though anything using A2S should generally already be supported, Rcon and Pelican API responses are the biggest issue.

## Games Supported (That I tested) (More Coming)
* Ark SA
* Ark SE
* Palworld
* 7 Days To Die
* Forge Minecraft
* NeoForge
* Purpur-Geyser-Floodgate
* Valheim (None Cross-Platform)