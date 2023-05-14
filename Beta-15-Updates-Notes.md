### RoseChat Beta 15 Update Notes

* Heavily Optimizated the plugin
  * Messages sent to multiple players are now asynchronous
  * Tokens are now cached and re-used.

* Added [support](https://github.com/Rosewood-Development/RoseChat/wiki/Plugin-Support) for several plugins
  * The following plugins can have RoseChat channels:
    * WorldGuard (Region Whitelist and Blacklist Channels)
    * Towny (Town, Nation and Ally Channels)
    * SuperiorSkyblock (Team, Local, and Coop Channels)
    * SimpleClans (Clan and Ally Channels)
    * mcMMO (Party Channels)
    * MarriageMaster
    * KingdomsX (Nation, Kingdom, Ally, Truce, and Enemy Channels)
    * IridiumSkyblock (Local, Team, and Trusted Channels)
    * FacitonsUUID (Faction, Ally, Mod, and Truce Channels)
    * FabledSkyblock (Team and Local Channels)
    * BentoBox (Local, Team, and Coop Channels)
  * Added auto-join support for plugin support channels. If enabled, when a player, for example, joins an island, they will join the channel.
  * Added "conditional channels", which allow a player to join, or receive messages from, a channel when meeting a certain condition.
  * Added "override commands" for channels.
    * Channels can use commands that other plugins use. For example `/island chat` can be re-routed to use a RoseChat channel.

* Implemented "shout commands"
  * When configured, players can type in channels by using a prefix. For example, `!hello` may send a message to the global channel.

* Spam and swear filter sensitivity has been inverted, as it didn't make much sense.
  * A sensitivity of 70.0 should be changed to 30.0

* Fixed a signifcant delay when using /chat sudo

* Renamed `rosechat.admin` permissions to `rosechat.chat`, for example, `rosechat.admin.mute` is now `rosechat.chat.mute`.

* Added `/chat toggle` command, with the permission `rosechat.chat.toggle.<channel>`.
  * Allows a player to disable seeing a channel.

* Various other small fixes

This page will be deleted after one week.