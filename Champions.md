# Champions

Champions provide quick information on current champion status like if he is enabled. But it also allows you to get championId, which is the unique identifier of a champion and that is reused in some other methods.

## Methods

* AllChampions(freeToPlayOnly: Bool = false, on: Region)
* Champion(by: ChampionId, on: Region)

## AllChampions

### Parameters

* freeToPlayOnly: Optional parameter to return only champions included in current free champion rotation. Default value is false to include all champions.
* Region: A region where the champion is deployed.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([Champion]?, String?)`. Champion array contains champions status and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getAllChampions(freeToPlayOnly: false, on: .EUW) { (champions, errorMsg) in
    if let champions = champions {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## Champion

### Parameters

* ChampionId: Represents the unique identifier of a champion. To get this identifier, see AllChampions section above.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(Champion?, String?)`. Champion contains status for a specific champion and will be nil only if  champion does not exists. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getChampion(by: ChampionId(103), on: .EUW) { (champion, errorMsg) in
    if let champion = champion {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```