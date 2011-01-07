# Our philosophy

Cinch is supposed to be a lightweight and easy to learn framework
for writing IRC bots.

## Easy to learn
Easy to learn means that our users should not be confronted with
IRC internals. We do, however, expect our users to have a basic
understanding in IRC nomenclature, for example terms
like "channel", "nick" and "join" should not be new to you. You
do, however, not have to know what the numeral "332" means, or
any other numeral for that matter.

Being easy to learn also implies, in our opinion, that *convention
over configuration*, as practiced by Rails (and as such Autumn, Rbot
and a few other IRC frameworks which mimic Rails) is not a good
choice. We don't want our users to spend hours reading a manual,
figuring out a predefined configuration file format or even a
directory structure. With Cinch, you should be able to have your first
bot up and running in under 10 to 20 minutes (basic Ruby knowledge
assumed.) Of course we do provide sane defaults, but those mostly
affect IRC internals and maybe you won't change most of them at any
time, but if you want to, it's no problem whatsoever.

## Lightweight
Being lightweight goes hand in hand with being easy to learn and
not counting on a convention. By not shipping generators, a
forced directory structure or even dozens of prewritten plugins
you might not even want (we are looking at you, Rbot), we can
keep the size of the code, the final gem **and** memory
consumption small and speed high.

## Consequences
But does being easy and lightweight mean that Cinch is suitable only
for trivial tasks? That it doesn't support complex use cases? By no
means! Cinch supports all standard IRC features (as per the various
RFCs) as well as some IRCd specific features. Furthermore, our plugin
API is highly flexible (relying on regexps for string processing) and
powerful enough to process any kind of incoming message. Channel
messages, private messages, kicks, invites and so on are easily hooked
on, even timers are supported (which themselves rely on the plugin
API, proving how efficient it is.)

## But what about ...
Our sheet anchor for offering "heavy" features like a CLI tool or an
external configuration format is using separate gems that complement
Cinch. For example we have plans for *cinch-cli*, a tool for easily
generating, starting and daemonizing bots. Such external gems are easy
to install and won't bloat the main Cinch library.

## Final words

We hope that this document was able to allay any of your doubts, if
such existed. We really believe that Cinch can and does serve both
novices and so called *power users* and if you should meet any kind of
problem (maybe you're not able to figure out a feature, or maybe
you're missing access to a certain aspect of IRC?), **please** let us
know and we will be more than willing to figure something out for you.
