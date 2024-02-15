# 1. Discord

 - Class 'Discord' is consisted of class itself and every subclasses needed for this library.
 - The title class(\Discord) builds The Gateway API(https://discord.com/developers/docs/topics/gateway)
   needed for the entire bot run.
 - This library assumes that your bot includes all privileged intents: 'GUILD_PRESENCES', "GUILD_MEMBERS', and 'MESSAGE_CONTENT'.
 - Sending more than 120 Gateway requests in every 60 seconds can make your bot rate limited by Discord Server.
 - This library does not support bot server sharding.
 - Since this class functions include some 'echo' functions, your PHP console can show some messages.
   If you want to get rid of them, you can delete their original 'echo' functions.

# 2. Help

> The statements below are for PHP or programming beginners.
> Advanced users are good to pass it.

 - To use class internal functions, you must declare the intended class as an object using 'new' indicator, as below.
```php
    $appcmd = new \Discord\AppCommand
```
 - Then, you can use functions, get or set attributes of the class.
```php
    $appcmd->id = Null;
        // sets the attribute 'id' as Null. This is done when you have to pass the object as a parameter.

    $NewVariable = $appcmd->EventData;
        // gets the attribute 'id' value. This is done when you recieve the data from Discord API, and you are free to use it!

    $appcmd->get_global_list();
        // executes the function 'get_global_list()'. 
```
 - Some Functions have parameters with '?' in front of its datatype. This means that the parameter is 'Nullable'. You can pass a value to the parameter or not, whatever you want.
```php
    $appcmd->get_global_list();
    $appcmd->get_global_list(True);
        // since the function's parameter 'with_localizations' is Nullable, both are valid to use.
```

# 3. Setting Up

## Config File

 - This library needs a JSON config file which contains information about your discord bot.
 - The file name must be 'config.json'.
 - The file must be located right in the library folder.
 - The file must contain these keys and according values: "token", "app_id", and "guild_id".
 - "token" means your Bot Token and "app_id" means your Bot Application ID. Both can be viewd at your Discord Developer Portal.

## Library Contained

 - This library contains the library 'ReactPHP'.
 - You can see more infos here: https://github.com/reactphp

# 4. SubClasses

 - Reference
   - API Reference
     - [Discord\DataFormat\Image]
 - Interactions
   - Application Command
     - [Discord\AppCommand](#discord-appcommand)
     - [Discord\AppCommand\Options](#discord-appcommand-options)
     - [Discord\AppCommand\Options\Choices](#discord-appcommand-options-choices)
   - Message Components
     - [Discord\Channel\Message\Components](#discord-channel-message-components)
     - [Discord\Channel\Message\Components\Buttons](#discord-channel-message-components-buttons)
     - [Discord\Channel\Message\Components\TextInputs](#discord-channel-message-components-textinputs)
     - [Discord\Channel\Message\Components\SelectMenus](#discord-channel-message-components-selectmenus)
   - Common Interaction
     - [Discord\Interaction]
     - [Discord\Interaction\Data\AppCommandData]
     - [Discord\Interaction\Data\AppCommandData\Option]
     - [Discord\Interaction\Data\MessageComponentData]
     - [Discord\Interaction\Data\ModalSubmitData]
     - [Discord\Interaction\Data\ResolvedData]
     - [Discord\Interaction\Response]
     - [Discord\Interaction\Response\AutoComplete]
     - [Discord\Interaction\Response\Messages]
     - [Discord\Interaction\Response\Modal]
   - Message Interaction
     - [Discord\MessageInteraction]
 - Applications
   - Application
     - [Discord\Application]
     - [Discord\Application\InstallParams]
   - Application Role Connection
     - [Discord\Application\RoleConnection]
     - [Discord\Application\RoleConnection\Metadata]
 - Users
   - User
     - [Discord\User]
     - [Discord\User\ApplicationRoleConnection]
     - [Discord\User\ApplicationRoleConnection\Metadata]
     - [Discord\User\Connection]
 - Channels
   - Channel
     - [Discord\Channel]
     - [Discord\Channel\ArchivedThreads]
     - [Discord\Channel\DefaultReaction]
     - [Discord\Channel\FollowedChannel]
     - [Discord\Channel\ForumTag]
     - [Discord\Channel\Overwrite]
     - [Discord\Channel\ThreadMember]
   - StageInstance
     - [Discord\StageInstance]
 - Messages
   - Message
     - [Discord\Channel\Message]
     - [Discord\Channel\Message\AllowedMentions]
     - [Discord\Channel\Message\Attachments]
     - [Discord\Channel\Message\Components]
     - [Discord\Channel\Message\Components\Buttons]
     - [Discord\Channel\Message\Components\SelectMenus]
     - [Discord\Channel\Message\Components\TextInputs]
     - [Discord\Channel\Message\Embeds]
     - [Discord\Channel\Message\Embeds\Author]
     - [Discord\Channel\Message\Embeds\Fields]
     - [Discord\Channel\Message\Embeds\Footer]
     - [Discord\Channel\Message\Embeds\Image]
     - [Discord\Channel\Message\Embeds\Provider]
     - [Discord\Channel\Message\Embeds\Thumbnail]
     - [Discord\Channel\Message\Embeds\Video]
     - [Discord\Channel\Message\Reference]
   - Emoji
     - [Discord\Emoji]
   - Sticker
     - [Discord\Sticker]
     - [Discord\Sticker\Pack]
   - Webhook
     - [Discord\Webhook]
 - Guilds
   - Guild
     - [Discord\Guild]
     - [Discord\Guild\Ban]
     - [Discord\Guild\GuildOnboarding]
     - [Discord\Guild\GuildOnboarding\Prompts]
     - [Discord\Guild\GuildOnboarding\Prompts\Options]
     - [Discord\Guild\Integration]
     - [Discord\Guild\Integration\Account]
     - [Discord\Guild\Integration\Application]
     - [Discord\Guild\Member]
     - [Discord\Guild\Preview]
     - [Discord\Guild\Prune]
     - [Discord\Guild\Role]
     - [Discord\Guild\WelcomeScreen]
     - [Discord\Guild\WelcomeScreen\Channel]
     - [Discord\Guild\Widget]
     - [Discord\Guild\WidgetSettings]
   - AuditLog
     - [Discord\AuditLog]
     - [Discord\AuditLog\Change]
     - [Discord\AuditLog\Entry]
     - [Discord\AuditLog\Entry\OptionalInfo]
   - AutoModeration
     - [Discord\AutoModeration\Action]
     - [Discord\AutoModeration\Action\Metadata]
     - [Discord\AutoModeration\Rule]
     - [Discord\AutoModeration\Rule\TriggerMetadata]
   - Guild Scheduled Event
     - [Discord\GuildScheduledEvent]
     - [Discord\GuildScheduledEvent\EntityMetadata]
     - [Discord\GuildScheduledEvent\User]
   - Guild Template
     - [Discord\GuildTemplate]
   - Invite
     - [Discord\Invite]
     - [Discord\Invite\InviteMetadata]
   - Voice
     - [Discord\Voice\Region]
       
# 5. Special Values

## <a id="locales">Locales [string]</a>

 - **"id"**	: Indonesian	(Bahasa Indonesia)
 - **"da"** : Danish (Dansk)
 - **"de"** : German (Deutsch)
 - **"en-GB"** : English, UK (English, UK)
 - **"en-US"** : English, US (English, US)
 - **"es-ES"** : Spanish (Español)
 - **"fr"** : French (Français)
 - **"hr"** : Croatian (Hrvatski)
 - **"it"** : Italian (Italiano)
 - **"lt"** : Lithuanian (Lietuviškai)
 - **"hu"** : Hungarian (Magyar)
 - **"nl"** : Dutch (Nederlands)
 - **"no"** : Norwegian (Norsk)
 - **"pl"** : Polish (Polski)
 - **"pt-BR"** : Portuguese, Brazilian (Português do Brasil)
 - **"ro"** : Romanian, Romania (Română)
 - **"fi"** : Finnish (Suomi)
 - **"sv-SE"** : Swedish (Svenska)
 - **"vi"** : Vietnamese (Tiếng Việt)
 - **"tr"** : Turkish (Türkçe)
 - **"cs"** : Czech (Čeština)
 - **"el"** : Greek (Ελληνικά)
 - **"bg"** : Bulgarian (български)
 - **"ru"** : Russian (Pусский)
 - **"uk"** : Ukrainian (Українська)
 - **"hi"** : Hindi (हिन्दी)
 - **"th"** : Thai (ไทย)
 - **"zh-CN"** : Chinese, China (中文)
 - **"ja"** : Japanese (日本語)
 - **"zh-TW"** : Chinese, Taiwan (繁體中文)
 - **"ko"** : Korean (한국어)

# 6. Functions

## OnEvent()

 - Syntax: **OnEvent(string $event, callback $callback)**
 - Usage: Runs the callback function when the specified event happens. <br/>
   (Actually, it is when the bot program recieves the event from the Gateway API.)
 - Example:

```php
    $client = new \Discord;
    $client->OnEvent("Ready", function($data){
    var_dump($data);
    });
```

## run()

> You MUST execute this function at the very last of your php script.
> Every code after this function may get ignored or cause errors.

 - Syntax: **run()**
 - Usage: Initiates and runs the bot, using Gateway API.