# TFT Traits

The following endpoints provide all details about traits in Team Fight Tactics. It also includes icons for each one of them.

## Methods

* TraitInfos(byId: [TFTTraitId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTTraitId.swift)) -> [TFTTraitInfo](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTTraitInfo.swift)?
* TraitInfos(byName: String) -> [TFTTraitInfo](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTTraitInfo.swift)?
* AllTraitInfos() -> [[TFTTraitInfo](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTTraitInfo.swift)]

## TraitInfos (by [TFTTraitId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTTraitId.swift))

### Parameters

* TFTTraitId: The unique identifier for a TFT Trait.

The function will run synchronously and returns a [TFTTraitInfo](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTTraitInfo.swift) if found, nil otherwise. You can then access the icon of this trait with the property `icon`

### Usage example

```swift
let trait = league.tftAPI.getTraitInfos(byId: TFTTraitId("Set3_Blademaster"))
if let trait = trait {
    print("Success!")
} else {
    print("Trait no found")
}
```

## TraitInfos (by Name)

### Parameters

* ByName: The name of a trait.

The function will run synchronously and returns a [TFTTraitInfo](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTTraitInfo.swift) if found, nil otherwise. You can then access the icon of this trait with the property `icon`

### Usage example

```swift
let trait = league.tftAPI.getTraitInfos(byName: "Blademaster")
if let trait = trait {
    print("Success!")
} else {
    print("Trait no found")
}
```

## AllTraitInfos

### Parameters

The function will run synchronously and returns all traits of TFT in a [TFTTraitInfo](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTTraitInfo.swift) Array.

### Usage example

```swift
let traits = league.tftAPI.getAllTraitInfos()
```
