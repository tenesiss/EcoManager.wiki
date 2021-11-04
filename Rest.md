Welcome to the EcoManager wiki!

Classes

***
# Rest
* `new Rest(Client);`

_This is the most basic object in the library, this is used by RestInstance and is not useful for further developing_
## Properties
### Client

`Rest#Client` - This property contains the client object given when Rest was instanced (`new Rest(client)`)
> Returns `Discord#Client`
### Discord

`Rest#Discord` - Returns Discord library
> Returns `require('discord.js')`
## Methods
### Instance

`Rest#instance` - Instances Rest
> Parameters
* guildID - The ID of the guild that will use the instance
> Returns `RestInstance`
