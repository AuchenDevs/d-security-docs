---
label: Setup
icon: tools
order: 900
---
# Setup
To get started by protecting your server you must start by adding the bot to your server. You can do this by using [this invitation](https://discord.com/oauth2/authorize?client_id=1031537502017826826)


!!! Regarding permissions
The default invite has ticked by default `Administrator` permission, which is recommended, but if you are not comfortable with it, you can go check the permission table to see which modules require which permissions
!!!

### Setting up rank system
**D-Security** works with a custom permissions' system, to avoid bias by Discord roles, allowing a better control over your server. 

By default, when adding the bot to a new server, the server ownership will automatically receive the **Owner** `(5)` role. To give permissions to other users the `/rank set <rank>` command can be used 

Rank | ID | Description
--- | --- | ---
Owner | 5 | The guild ownership. Has access to all public commands
Extra owner | 4 | The right-hand of the ownership. Can manage all the ranks and are immune to automod
Trusted administrator | 3 | Highly trusted staff members. Have permission to manage automod & joingate modules, dmlock...
Administrator | 2 | Staff members in charge of maintaining the order of the server. Can ban, quarantine...
Moderator | 1 | Staff members in charge of maintaining the order, but with a limited-range of commands. Can timeout, kick...
User | 0 | Regular users with no permissions over D-Security



### Changing the automod modules
All the automod modules are disabled by default. You can firstly see a list of all the modules by using `/automod info`, which will give you a detailed list of all the modules. To get to know better the modules you can check out the [automod category](/Automod/index.md). To enable them you can use the `/automod module <module>`

