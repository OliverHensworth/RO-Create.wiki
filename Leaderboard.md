**Leaderboard**

This is the leaderboard set of functions of the RO-Create Framework for Roblox.

#### Methods
> [.newLeaderboard](#.newLeaderboard)

> [:addNewColumn](#.addNewColumn)

> [:editExistingColumn](#.editExistingColumn)

> [:removeColumn](#.removeColumn)

#### Properties
> NONE


# Methods
## .newLeaderboard( info )
info should be represented by something along these lines:
```lua
{
    {"Leaderboard Column Name", "Type (String,Integer,Group)", "String" or Integer or GroupId}
}
```

> Creates a leaderboard

 `ROCreate.newLeaderboard( info )`.
>
> **Returns: nil**

## :addNewColumn( columnName, columnType, columnValue )

> Adds a column under the player's leaderboard

 `require([player].Leaderboard):addNewColumn( columnName, columnType, columnValue )`.
>
> **Returns: nil**

## :addNewColumn( columnName, columnType, columnValue )

> Adds a column under the player's leaderboard

 `require([player].Leaderboard):addNewColumn( columnName, columnType, columnValue )`.
>
> **Returns: nil**

## :editExistingColumn( columnName, columnString )

> Edits the player's column called 'columnName' and changes it to 'columnString'

 `require([player].Leaderboard):editExistingColumn( columnName, columnString )`.
>
> **Returns: nil**

## :removeColumn( columnName )

> Removes the player's column called 'columnName'

 `require([player].Leaderboard):editExistingColumn( columnName )`.
>
> **Returns: nil**
