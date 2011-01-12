This document will list all currently planned features for future versions of Cinch. Note, however, that this list might not be complete and that it will be extended as time passes and new ideas come up. Furthermore, features might be moved between versions at any time.

Note: If you want to propose a feature, please **do not** do so by editing this document but by either talking to us in person or by opening an issue in our bugtracker.

Feature proposal: propose features on Wiki page

# Version 1.1.0
This version will be released soon and it will come with many bugfixes and even more improvements and new features. The exact list of changes will be available from the changelog and we will not bother with adding them here, sorry!

# Version 1.2.0
- An API for plugging in persistent stores
- Support for SASL
- A fair scheduler for outgoing messages
- Filtering of color codes and helpers for adding color codes
- Per-server defaults for throttling and other options
- Ability for matchers to specify targets (private/channel)
- Per-match help messages (Example: https://gist.github.com/5543a93e31830199cbfb)
- A command for determining the current ping to the IRC server
- More meaningful error messages when Cinch methods are used incorrectly
- A method for determining the bot's ping
- An API for accessing plugin information
- A :leaving signal, combining :part, :quit, :kick and :kill
- A way of changing a plugin's prefix/suffix, from the bot's config
- Fully support ACTIONs (/me)
- Support for multiple loggers at once
- Fine-grained log levels
- Methods for setting the bot's global modes
- Methods for getting all ops, half-ops etc in a channel
- Rejoin dynamically joined channels after a reconnect
- A new option for message splitting that prefixes each part with the addressed nickname
- Make Bot#msg behave like Kernel#puts with regard to arrays


# Version 1.3.0
This version number might or might not be skipped.

# Version 2.0.0
- Support for various features of DCC (CHAT, SEND, XMIT, RDCC)
- Provide a full test suite