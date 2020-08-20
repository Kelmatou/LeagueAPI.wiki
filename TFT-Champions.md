# TFT Champions

The following endpoints provide all details about champions in Team Fight Tactics. It also includes icons for each one of them.

## Methods

* Champion(byId: [TFTChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTChampionId.swift)) -> [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift)?
* Champion(byName: String) -> [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift)?
* Champions(byCost: Int) -> [[TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift)]
* Champions(withTrait: String) -> [[TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift)]
* AllChampions() -> [[TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift)]

## Champion (by [TFTChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTChampionId.swift))

### Parameters

* TFTChampionId: The unique identifier for a TFT Champion.

The function will run synchronously and returns a [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift) if found, nil otherwise. You can then access the icon of this champion with the property `icon`

### Usage example

```swift
let champion = league.tftAPI.getChampion(byId: TFTChampionId("TFT3_Ahri"))
if let champion = champion {
    print("Success!")
} else {
    print("Champion not found")
}
```

## Champion (by Name)

### Parameters

* ByName: The name of a champion.

The function will run synchronously and returns a [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift) if found, nil otherwise. You can then access the icon of this champion with the property `icon`

### Usage example

```swift
let champion = league.tftAPI.getChampion(byName: "Ahri")
if let champion = champion {
    print("Success!")
} else {
    print("Champion not found")
}
```

## Champions (by Cost)

### Parameters

The function will run synchronously and returns all champions of TFT with a certain cost. The result is contained in a [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift) Array.

### Usage example

```swift
let champions_2_cost = league.tftAPI.getChampions(byCost: 2)
```

## Champions (with Trait)

### Parameters

The function will run synchronously and returns all champions of TFT with a certain trait. The result is contained in a [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift) Array.

### Usage example

```swift
let sorcerer_champions = league.tftAPI.getChampions(withTrait: "Sorcerer")
```

## AllChampions

### Parameters

The function will run synchronously and returns all champions of TFT. The result is contained in a [TFTChampion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTChampion.swift) Array.

### Usage example

```swift
let champions = league.tftAPI.getAllChampions()
```
