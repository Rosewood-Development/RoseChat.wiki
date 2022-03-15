```yaml
#   _____                 _____ _           _
#  |  __ \               / ____| |         | |
#  | |__) |___  ___  ___| |    | |__   __ _| |_
#  |  _  // _ \/ __|/ _ \ |    | '_ \ / _` | __|
#  | | \ \ (_) \__ \  __/ |____| | | | (_| | |_
#  |_|  \_\___/|___/\___|\_____|_| |_|\__,_|\__|
# The locale to use in the /locale folder
# Default: en_US
locale: en_US

# Moderation Settings
moderation-settings:

  # Should the plugin check for messages that contain too many capital letters?
  # Default: true
  caps-checking-enabled: true

  # The maximum amount of capital letters that are allowed in one message.
  # Using this allows for players to use words like 'LOL'.
  # Default: 5
  maximum-caps-allowed: 5

  # Should the plugin lowercase messages found to contain too many capital letters?
  # If false, the message will not be sent.
  # Default: true
  lowercase-caps-enabled: true

  # Should the plugin send a warning message (defined in the locale file) when a player sends a message that contains too many capital letters?
  # Default: true
  warn-on-caps-sent: true

  # Should the plugin check for players sending multiple of the same, or similar, messages?
  # Default: true
  spam-checking-enabled: true

  # How many similar messages are allowed to be sent before it can be seen as spam?
  # Using this allows for players to correct themselves if they have a typo.
  # Default: 5
  spam-message-count: 5

  # How similar are the messages that count as spam?
  # For example, messages that are more than 70% similar will not be sent.
  # Default: 70.0
  spam-filter-sensitivity: 70.0

  # Should the plugin send a warning message (defined in the locale file) when a player spams?
  # Default: true
  warn-on-spam-sent: true

  # Should the plugin check for messages that contain URLs and IP addresseS?
  # Default: true
  url-checking-enabled: true

  # Should the plugin censor URLs and IP addresses?
  # If true, messages will be censored; periods and click functionality will be removed.
  # If false, the message will not be sent.
  # Default: true
  url-censoring-enabled: true

  # Should the plugin send a warning message (defined in the locale file) when a player sends a message contain a URL or IP address?
  # Default: true
  warn-on-url-sent: true

  # Should the plugin check for swear words?
  # Default: true
  swear-checking-enabled: true

  # How similar are the messages that count as swears?
  # For example, words that are more than 80% similar will not be sent.
  # Default: 80.0
  swear-filter-sensitivity: 80.0

  # If a player sends a message that contains one of these words, then the message will not be sent.
  blocked-swears:
    - bitch

  # Should the plugin send a warning message (defined in the locale file) when a player sends a message with  a blocked swear word.
  # Default: true
  warn-on-blocked-swear-sent: true

  # If a player sends a message that contains one of these words, then the word will be replaced.
  # Note: This does not affect words like 'assassin'.
  # Format: 'contains:replaced'
  swear-replacements:
    - fuck:f***
    - ass:butt

# Nickname Settings
nickname-settings:

  # The minimum length a nickname can be.
  # Default: 3
  minimum-nickname-length: 3

  # The maximum length a nickname can be.
  # Note: This does not include color codes.
  # Default: 32
  maximum-nickname-length: 32

  # Should spaces be allowed in nicknames?
  # Default: true
  allow-spaces-in-nicknames: true

  # Should non-alphanumeric characters, such as brackets, be allowed in nicknames?
  # Default: true
  allow-nonalphanumeric-characters: true

# General Miscellaneous Settings
chat-settings:

  # Should players be allowed to message other players on connected servers?
  # Requires BungeeCord
  # Default: true
  allow-bungeecord-messages: true

  # The sound that will be sent to a player when they receive a message.
  # Players can individually disable this in-game with /togglesound.
  # Valid sounds can be found at: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
  # Set to 'none' for no sound.
  # Default: BLOCK_NOTE_BLOCK_PLING
  message-sound: BLOCK_NOTE_BLOCK_PLING

  # Should players be allowed to use Discord formatting in-game?
  # For example, using **text** to bold something.
  # Default: true
  use-discord-formatting-in-game: true

# Discord Settings
discord-settings:

  # Should a player's in-game name (nickname, display name or username) be used instead of the Discord name?
  # Will only work if a player links their accounts.
  # Requires DiscordSRV
  # Default: true
  use-minecraft-ign-with-discord: true

  # Should messages sent in Discord be deleted when the same message is deleted in-game, and vice versa?
  # Requires DiscordSRV, ProtocolLib
  # Default: true
  delete-discord-messages: true

  # Should messages sent in Discord require in-game permissions?
  # For example, when sending a message with colour.
  # Requires DiscordSRV
  # Default: true
  require-permissions: true

  # Should messages that are blocked by moderation settings (e.g. swears) be deleted when sent from Discord?
  # The require-permissions setting needs to be enabled for this to work.
  # Requires DiscordSRV
  # Default: true
  delete-blocked-messages: true

  # Players can send messages with multiple lines when using DiscordSRV. This may spam the chat.
  # How many lines can a player send from discord? The rest will not be sent.
  # Requires DiscordSRV
  # Default: 3
  message-limit: 3

# These are the the other chat formats in the plugin.
chat-formats:

  # The format of a /message sent to another player.
  # Default: {message-sent-sender}{message-sent-arrow}{message-sent-receiver}{message}
  message-sent: '{message-sent-sender}{message-sent-arrow}{message-sent-receiver}{message}'

  # The format of a /message received from another player.
  # Default: {message-received-sender}{message-received-arrow}{message-received-receiver}{message}
  message-received: '{message-received-sender}{message-received-arrow}{message-received-receiver}{message}'

  # The format of a spied /message.
  # Default: {spy-prefix}{spy-players}{message}
  message-spy: '{spy-prefix}{spy-players}{message}'

  # The format of a group message.
  # Default: {group-prefix}{group-member-prefix}{player}{separator}{message}
  group: '{group-prefix}{group-member-prefix}{player}{separator}{message}'

  # The format of a spied group message.
  # Default: {spy-prefix}{group-prefix}{group-member-prefix}{player}{separator}{message}
  group-spy: '{spy-prefix}{group-prefix}{group-member-prefix}{player}{separator}{message}'

  # The format of a spied channel message.
  # Default: {spy-prefix}{channel-prefix}{player}{separator}{message}
  channel-spy: '{spy-prefix}{channel-prefix}{player}{separator}{message}'

  # The format of a button to delete messages sent from the server to a player.
  # Requires ProtocolLib
  # Default: {delete-message}
  delete-client-message: '{delete-message}'

  # The format of a button to delete a player's own messages.
  # Requires ProtocolLib
  # Default: {delete-message}
  delete-own-message: '{delete-message}'

  # The format of a the button to delete other players' messages.
  # Requires ProtocolLib
  # Default: {delete-message}
  delete-other-message: '{delete-message}'

  # The format of a previously deleted message.
  # Requires ProtocolLib
  # Default: {deleted-message}
  deleted-message: '{deleted-message}'

  # The format of a message that was sent to discord.
  # Requires DiscordSRV
  # Default: {discord}
  minecraft-to-discord: '{discord}'

  # The format of a message that was sent from discord.
  # Requires DiscordSRV
  # Default: {from-discord}{discord-player}{separator}{message}
  discord-to-minecraft: '{from-discord}{discord-player}{separator}{message}'

# Discord Format Settings
# Requires DiscordSRV
discord-formats:

  # Default: &l
  bold: '&l'

  # Default: &n
  underline: '&n'

  # Default: &m
  strikethrough: '&m'

  # Default: &o
  italic: '&o'

  # Default: <spoiler>%message%</spoiler>
  spoiler: <spoiler>%message%</spoiler>

  # Default: `%message%`
  code-block-one: '`%message%`'

  # Default: ```%message%```
  code-block-multiple: '```%message%```'

  # Default: &2> &o
  block-quotes: '&2> &o'

  # Default: {discord-channel-link}
  channel-link: '{discord-channel-link}'

# Settings for if you want to use MySQL for data management
mysql-settings:

  # Enable MySQL
  # If false, SQLite will be used instead
  # Default: false
  enabled: false

  # MySQL Database Hostname
  # Default: 
  hostname: ''

  # MySQL Database Port
  # Default: 3306
  port: 3306

  # MySQL Database Name
  # Default: 
  database-name: ''

  # MySQL Database User Name
  # Default: 
  user-name: ''

  # MySQL Database User Password
  # Default: 
  user-password: ''

  # If the database connection should use SSL
  # You should enable this if your database supports SSL
  # Default: false
  use-ssl: false

  # The number of connections to make to the database
  # Default: 3
  connection-pool-size: 3

# That's everything! You reached the end of the configuration.
# Enjoy the plugin!
```