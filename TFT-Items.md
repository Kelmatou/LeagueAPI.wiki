# TFT Items

The following endpoints provide all details about items in Team Fight Tactics. It also includes icons for each one of them.

## Methods

* Item(byId: [TFTItemId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTItemId.swift)) -> [TFTItem](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTItem.swift)
* Item(byName: String) -> [TFTItem](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTItem.swift)?
* Items() -> [[TFTItem](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTItem.swift)]

## Item (by [TFTItemId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTItemId.swift))

### Parameters

* TFTItemId: The unique identifier for a TFT Item.

The function will run synchronously and returns a [TFTItem](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTItem.swift) if found, nil otherwise. You can then access the icon of this item with the property `icon`

### Usage example

```swift
let item = league.tftAPI.getItem(byId: TFTItemId(1))
if let item = item {
    print("Success!")
} else {
    print("Item not found")
}
```
