# Champion Mastery

Champion mastery is the experience a summoner acquires on every champions. Each mastery level on a champion increase summoner's mastery score.

## Methods

* ChampionMasteries(by: [SummonerId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/SummonerId.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))
* ChampionMastery(by: [SummonerId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/SummonerId.swift), for: [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))
* MasteryScore(for: [SummonerId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/SummonerId.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))

## ChampionMasteries

### Parameters

* SummonerId: Represents the unique identifier of a summoner. See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/Summoners) to get this identifier.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([ChampionMastery]?, String?)`. [ChampionMastery](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/ChampionMastery.swift) array contains masteries and will be nil only if summoner was not found on this region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getChampionMasteries(by: SummonerId("xc8IRVLGV1Gb75sbz8JoLdRvIJ_yAKNsSG1RBQVtnGZqZV8"), on: .EUW) { (championMasteries, errorMsg) in
    if let championMasteries = championMasteries {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## ChampionMastery

### Parameters

* SummonerId: Represents the unique identifier of a summoner. See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/Summoners) to get this identifier.
* ChampionId: Represents the unique identifier of a champion. See [Champions](https://github.com/Kelmatou/LeagueAPI/wiki/Champions) to get this identifier.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([ChampionMastery]?, String?)`. [ChampionMastery](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/ChampionMastery.swift) contains mastery for a specific champion and will be nil only if summoner was not found on this region or champion does not exists. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getChampionMastery(by: SummonerId("xc8IRVLGV1Gb75sbz8JoLdRvIJ_yAKNsSG1RBQVtnGZqZV8"), for: ChampionId(103), on: .EUW) { (championMastery, errorMsg) in
    if let championMastery = championMastery {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## MasteryScore

### Parameters

* SummonerId: Represents the unique identifier of a summoner. See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/Summoners) to get this identifier.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(Int?, String?)`. The Int value represents the total mastery score and will be nil only if summoner was not found on this region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getMasteryScore(for: SummonerId("xc8IRVLGV1Gb75sbz8JoLdRvIJ_yAKNsSG1RBQVtnGZqZV8"), on: .EUW) { (masteryScore, errorMsg) in
    if let masteryScore = masteryScore {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```