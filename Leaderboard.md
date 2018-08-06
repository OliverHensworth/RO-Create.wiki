**Leaderboard**

This is the leaderboard set of functions of the RO-Create Framework for Roblox.

#### Methods
> [.newLeaderboard](#,newLeaderboard)

> [:addNewColumn](#,addNewColumn)

> [:editExistingColumn](#,editExistingColumn)

> [:removeColumn](#,removeColumn)

#### Properties
> [reason](#reason)  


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

# Properties
## .reason
> The reason for the ban, if one was set. This should be from 1 to 512 characters
in length.
>
> **Type: string|nil**

## .guild
> The guild in which this ban object exists.
>
> **Type: Guild**

## .user
> The user that this ban object represents.
>
> **Type: User**

### **Inherited from [[Container]]**  

## .client
> A shortcut to the client object to which this container is visible.
>
> **Type: Client**

## .parent
> The parent object of to which this container is a child. For example, the parent
of a role is the guild in which the role exists.
>
> **Type: Container|Client**
