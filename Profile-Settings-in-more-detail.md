# Overview
> Lets make settings less confusing!

Update v1.0.0 of Kai introduced server settings. Here is every setting Kai currently has for your server in more detail. This page will also get updated as more settings are added. To change settings on the server you first have to be a admin or have the `Manage Server` permission. Then you type the following line in any text channel.
```
/settings <The setting you want to change> <Change the setting to>
```
You can view all the current settings with:
```
/settings view
```

Here is a list of all the current settings as well as more detail around them.

# adBlock
```
/settings adBlock false
```
Will remove any messages with clickable links. For example: `https://www.google.com` will be removed, but `www.google.com` will not.

The setting can have values:
- "`true`" enables the setting.
- "`false`" disables the setting.

# autoMod
```
/settings autoMod 3
```
AutoMod removes any messages that contain blocked words. Changing setting to `0` will disable AutoMod across the whole server. To disable for a specific channel it is recommended to use `blacklistChannel`.

The setting can have values:
- "`0`" disables the setting.
- "`1`" For PG-13 channels.
- "`2`" For PG channels.
- "`3`" For kids channels.

# blacklistChannel
```
/settings blacklist
```
Tells AutoMod to ignore anything sent in the specified channel. Using the setting `/settings blacklist` will show a list of all blacklisted channels on that server.

The setting can have values:
- "`true`" added to the blacklist.
- "`false`" removes from the blacklist.

# blockWord
```
/settings blockWord Kai 3
```
Will added the specified word to the AutoMod blacklist. Please note: this is added to the **global** blacklist. So please don't add names or places.

The setting has parameters:
```
/settings blockWord <Word to be blocked> <Moderation level>
```
- `<Word to be blocked>` word that is not a name or place.
- `<Moderation level>` removes from the blacklist.

When selecting moderation level, remember channel levels:
- "`1`" For PG-13 channels.
- "`2`" For PG channels.
- "`3`" For kids channels.

# botPrefix
```
/settings botPrefix !
```
Changes the prefix used to summon the bot.

The setting can have only one value: `<New Character>`

# debugMode
```
/settings debugMode false
```
Will send error messages to text channel. Mostly used for fixing bugs without checking logs.

The setting can have values:
- "`true`" enables the setting.
- "`false`" disables the setting.

# modLog
```
/settings modLog false
```
Will send a copy of the message AutoMod blocked and the reason why in a specified channel. Automatically blacklists the channel and sets it as the default channel for mod logs.

The setting can have values:
- "`true`" enables the setting and sets the current channel as the log.
- "`false`" disables the setting removes the channel from being the log.

# removeCommands
```
/settings removeCommands false
```
Will remove the message that summoned the bot. 

The setting can have values:
- "`true`" enables the setting.
- "`false`" disables the setting.

# spamFilter
```
/settings spamFilter true
```
Will remove the message that are longer then 300 characters.

The setting can have values:
- "`true`" enables the setting.
- "`false`" disables the setting.
