***
# RestInstance
* `new RestInstance(Client, guildID)`

_Instanced Rest, this contains managers and methods for basic functionality, like the root class_
## Properties
### db

`RestInstance#db` - Contains DB objects for different databases, are used in other classes
> Returns `Object{}`
### Info

`RestInstance#info` - This is what other classes get from Rest instance, it contains some properties from this class for using
> Returns `Object{}`
### Client

`RestInstance#client` - Contains Client
> Returns `Discord#Client`
### Guild ID

`RestInstance#guildID` - Contains Guild ID
> Returns `String/Snowflake`
### Eco Manager

`RestInstance#ecoManager` - Contains Eco Manager instanced class, actually... it's useless
> Returns `EcoManager`
### User Manager

`RestInstance#userManager` - Contains User Manager instanced class
> Returns `UserManager`
### Bank Manager

`RestInstance#bankManager` - Contains Bank Account Manager instanced class
> Returns `BankManager`
### Inventory Manager

`RestInstance#inventoryManager` - Contains Inventory Manager instanced class
> Returns `InventoryManager`
### Item Manager

`RestInstance#itemManager` - Contains Item Manager instanced class
> Returns `ItemManager`
### Shop Manager

`RestInstance#shopManager` - Contains Shop Manager instanced class
> Returns `ShopManager`
### Transaction Manager

`RestInstance#transactionManager` - Contains Transactions Manager instanced class
> Returns `TransactionManager`