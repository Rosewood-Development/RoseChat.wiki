* Heavily optimized messages.
  * Messages should now send a lot quicker, especially when using a large amount of hover/click events.
  * Thanks Nicole!

* Updated to Java 17
  * If you wish to use this plugin on a 1.16.5 server (newer versions do not need this), you will need to use [Paper](https://papermc.io/) (or a fork of Paper), Java 17, and add the flag -DPaper.IgnoreJavaVersion=true to your server's startup parameters.

* Added support for third-party discord plugins.
  * Set `support-third-party-plugins` to true in RoseChat's `config.yml`
  * This allows other plugins, such as InteractiveChatDiscordAddon, to work properly.
  * This also allows Webhook sending from DiscordSRV.
  * Due to limitations with DiscordSRV, deleting Discord messages from in-game will be disabled when this is enabled.
  * When using this setting, you may need to change a few things:
    * You may need to change DiscordSRV's `MinecraftChatToDiscordMessageFormat` and `MinecraftChatToDiscordMessageFormatNoPrimaryGroup` to just `%message%`, as RoseChat edits the entire message sent to Discord.
    * You may also need to change DiscordSRV's `Experiment_MCDiscordReserializer_ToDiscord` and `Experiment_MCDiscordReserializer_ToMinecraft` to true to allow formatting from Minecraft to appear in Discord, and Discord formatting to appear in Minecraft.
    * You may also want to edit RoseChat's `discord` custom placeholder, to remove the player name, if using Webhooks.

* Completely rewrote emojis, tags, and replacements.
  * These are now all in one file, `replacements.yml`, you will need to manually swap to using this file. 
  * More information can be found [here](https://github.com/Rosewood-Development/RoseChat/wiki/Configuration-Files#replacementsyml).
  * The option `is-emoji` is now required for /toggleemoji to work.
  * Allows 'inline replacements', e.g. a creating a replacement for `(Hover Me)[Nice Hover!]` to create a hoverable message is possible.
  * The permissions for these follow the same format as before.
    * `rosechat.replacements.<location>`, e.g. `rosechat.replacements.channel.global` for sending replacements in a specific location.
    * `rosechat.replacement.<replacement>` e.g. `rosechat.replacement.heart` for sending a specific replacement.
  * You may need to recreate your replacements.yml file.

* Reworked custom placeholders
  * A new format is required for Hover and Click events to improve readability.
  * You may need to recreate your custom-placeholders.yml file.

* Added the `[item]` replacement.
  * Show your item in chat!

* Added the option to set the /nickcolor and /chatcolor of other players.

* Fixed issues with deleting messages.
  * Deleting messages should no longer error, and work in sync with Discord.

* Added support for relational placeholders.

* Added PlaceholderAPI placeholders for emojis.
  * Use `%rosechat_emoji_<id>%` to use the emoji!

* Temporarily removed IridiumSkyblock support
  * The majority of users are on IridumSkyblock 4.0+, where they no longer have an API. -_-

* More API changes
  * The [API page](https://github.com/Rosewood-Development/RoseChat/wiki/API-Getting-Started) will contain up to date information, but please be aware that the plugin is still in Beta, and API breaking changes may be made.

* Several smaller fixes.