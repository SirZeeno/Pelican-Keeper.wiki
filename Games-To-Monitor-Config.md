# GamesToMonitor Class Structure

```
public class GamesToMonitor
{
    public string Uuid { get; set; }
    public CommandExecutionMethod Protocol { get; set; }
    public string? RconPortVariable { get; set; }
    public int? RconPort { get; set; }
    public string? RconPasswordVariable { get; set; }
    public string? Command { get; set; }
    public string? QueryPortVariable { get; set; }
    public string? MaxPlayerVariable { get; set; }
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
    "MaxPlayerVariable": "MAX_PLAYERS",
    "Command": "ListPlayers"
}
```

This is another example, but this time with an ARK: Survival Ascended server (It doesn't use Steam, so no A2S is possible). Since this is using RCON as the protocol, you will need to give it a bit more information because this will rely on the in-game commands to be able to tell the current player count. You still have your typical Game and Protocol variables, but now you have the Rcon port, Rcon Password, Max Player, and Command variables to worry about. Finally, you will need to specify what command the bot can use to get the player count of the server, which varies from game to game (not every game will have one).

## Pelican API
```
{
    "Game": "Minecraft",
    "Protocol": "PelicanApi",
    "Command": "YOUR_PLAYER_COUNT_COMMAND"
}
```

Finally, This is the Pelican API. It works similarly to the Steam query, but instead, it will send a command directly through the Pelican console. This is only applicable in a small number of games, one of them being Minecraft, because the console in the panel isn't an actual console for the game. But like Rcon, you have to supply the command that will return the player count.

## Side Note!
Since all the games provide a different response when asked the player count, all of these protocols can take advantage of the PlayerCountExtractRegex variable, where you supply a regex that will extract the current player count from the response the server provides. I plan to extract the player count without having to provide that in the future, but that requires a lot of testing and installing every type of game available on Pelican to test the responses from the server when 0,1, and 2 players are on the server. All of which would take quite a bit of time to test because I don't own all of those games, and I am doing this in my spare time.<br><br>

If you want to help integrate your favorite games into this list of automatically supported games. Open an Issue with the Game name, Protocol used, and Server response for 0, 1, and 2 Players in the game, and I'll take a look at it and implement it as soon as possible. Though anything using A2S should generally already be supported, Rcon and Pelican API responses are the biggest issue.

## Games Supported (That I tested) (More Coming)
* Ark SA
* Ark SE
* Palworld
* 7 Days To Die