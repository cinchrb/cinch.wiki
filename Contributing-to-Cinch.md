## Note
Right now, this document is rather a list of bullet points than an actual document describing how to contribute to Cinch. We'll add to it piece for piece.

## The different branches
Cinch development takes place in three major branches.

### maint
Bug fixes will be written against this branch and patch-level releases will be built from this branch.

### master
New features will be written against this branch.

### develop
All changes will be written in feature branches, which first get applied and tested on develop, before they make their way to maint or master.

After each release, the develop branch will be reset to the state of master, to start off with a clean state. It is also possible that develop also gets reset in the middle of a release cycle. You shouldn't branch from develop if you want to write bug fixes or new features.