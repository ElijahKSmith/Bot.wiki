```
summoner [arg]
```

Looks up a Summoner using the Summoner Name `arg`. Returns information about the summoner including level, ranks, top 3 champions, and profile icon. Also currently returns an OP.GG link for the summoner for the information that the bot does not currently support.

```
history [summoner] <queueid>
```

Looks up the match history for the Summoner `summoner` and returns the matchid, champion played, win or loss, and queue/queueid. Returns the 10 most recent matches in the Summoner's match history but can return up to 100 using the arrow reactions on the match history embed. Optional argument `queueid` will filter to only show matches played in a specific queue, available queueids can be found [here](http://static.developer.riotgames.com/docs/lol/queues.json).

```
match [matchid]
```

Looks up detailed match information for the supplied `matchid`.

```
champion [champ]
```

Returns information about a champion `champ` in the language specified in `config.json` (default: en_US).

### Test Commands

These commands are to test bot functionality and connection to Discord/Riot API. They are subject to change/removal at any time.

```
ping
```

Returns the bot's ping to the Discord API.

```
echo [arg]
```

Returns whatever content that was present in `arg`.
