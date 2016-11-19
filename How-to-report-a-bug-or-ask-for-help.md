When reporting a bug, or asking us for help with a problem, either in
our IRC channel (irc://irc.freenode.net/cinch) or on the bug tracker, be sure to include the
following information:

- The version of Cinch you are using
  + If you installed Cinch using rubygems, AUR or the OpenSUSE packages, include the version of the gem/package
  + If you installed from git, include the SHA from which you are running
  + If you installed using a different source, which we actually don't know of, include the source and the version
  
- The platform, Ruby interpreter and Ruby version you are using, e.g.
  "Linux, MRI, 1.9.2p180". Also check if we explicitly list your
  platform as unsupported before reporting a bug.
  
- **All** code required to reproduce the problem – but only code that
  actually _is_ required. Remove any other plugins, methods etc. That
  means you should provide a minimum example.
  
- As much of the log produced by the default logger as possible. You
  should of course remove any sensitive information like passwords. We
  also do not want to read hundreds of lines of conversation that are
  unrelated to the actual problem. The easiest solution for getting a
  superb log is: Start your bot, reproduce the bug as early as
  possible, quit the bot, remove any sensitive information from the
  log, done.
  
- A proper description of the problem, written in clear and coherent English, stating
  + all steps required to reproduce the problem
  + the manifestation of the problem
  + what the expected result/behaviour is