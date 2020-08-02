# Riot Accounts

Riot Accounts are common data throughout all games about a player. It contains the SummonerPuuid and RiotId.

## Methods

* Account(byPuuid: [SummonerPuuid](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/SummonerPuuid.swift), on: [WorldRegion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/WorldRegion.swift))
* Account(byRiotId: [RiotId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotId.swift), on: [WorldRegion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/WorldRegion.swift))
* AccountActiveShards(puuid: [SummonerPuuid](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/SummonerPuuid.swift), game: [ShardGame](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/RiotGames.swift), on: [WorldRegion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/WorldRegion.swift))

## Account (by [SummonerPuuid](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/SummonerPuuid.swift))

### Parameters

* SummonerPuuid: Represents the unique identifier of a summoner.
* WorldRegion: The global region where RiotAccount exists.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(RiotAccount?, String?)`. [RiotAccount](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotAccount.swift) contains the SummonerPuuid and RiotId of the player found. Result will be nil only if player with *SummonerPuuid* was not found on this WorldRegion. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getAccount(byPuuid: SummonerPuuid("Mopk9O_5xL3InZzRnXOMW0ay0FDpTcfKwjeWMLDLvVZhNa17JsrjXJt8jRfxq23R_Ct5RHLLh4-6dA"), on: .Europe) { (riotAccount, errorMsg) in
    if let riotAccount = riotAccount {
        print("Success!")
    } else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## Account(by [RiotId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotId.swift))

### Parameters

* RiotId: A Player global identifier. It is composed of the name appearing in game as well as a tag
* WorldRegion: The global region where RiotAccount exists.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(RiotAccount?, String?)`. [RiotAccount](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotAccount.swift) contains the SummonerPuuid and RiotId of the player found. Result will be nil only if player with *RiotId* was not found on this WorldRegion. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getAccount(byRiotId: RiotId(gameName: "Sc0ra", tagLine: "EUW"), on: .Europe) { (riotAccount, errorMsg) in
    if let riotAccount = riotAccount {
        print("Success!")
    } else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## AccountActiveShards

### Parameters

* SummonerPuuid: Represents the unique identifier of a summoner.
* ShardGame: a Riot's game compatible with shard api
* WorldRegion: The global region where RiotAccount exists.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(RiotAccountActiveShard?, String?)`. [RiotAccountActiveShard](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotAccountActiveShard.swift) contains the shard value. Result will be nil only if player with SummonerPuuid was not found on this WorldRegion, in the specified game. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let shardGame = ShardGame(.LEGENDS_OF_RUNNETERRA) else { return }
league.riotAPI.getAccountActiveShards(puuid: SummonerPuuid("Mopk9O_5xL3InZzRnXOMW0ay0FDpTcfKwjeWMLDLvVZhNa17JsrjXJt8jRfxq23R_Ct5RHLLh4-6dA"), game: shardGame, on: .Europe) { (riotActiveShard, errorMsg) in
    if let riotActiveShard = riotActiveShard {
        print("Success!")
    } else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```