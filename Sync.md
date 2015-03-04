The Bitrig ports tree is periodically synced with the OpenBSD ports
tree that it originally forked from.  The general procedure will be
documented here (although this is still somewhat a work in progress).
This is not something a user would ever need to or want to do.

OpenBSD ports use cvs for version control so we have to use the git
mirror provided at xenocara.org.

TODO describe how we do the actual import into the openbsd branch.

Make sure you are starting with all up to date code.  Also make sure
you have no local changes on master branch.

```Shell
$ cd /usr/ports/
$ git fetch --all
$ git co master
$ git status
$ git merge origin/master
$ git co openbsd
$ git merge origin/openbsd
```

Find the first and last commit you need from the openbsd branch.  The
easiest way is to make note of the last commit you merged from
(otherwise you have to match the date and the commit message since the
hash will be different on the master and on openbsd branches) and then
use git log to find the commit right after.  The
latest commit you need is probably just the most recent commit on the
openbsd branch (unless you only want to do a partial sync).

```Shell
$ git log --reverse PREVIOUSMERGE..openbsd | head
$ git show
```

Now, using the two hashes you worked out above (FIRST, LAST):

```Shell
$ git co -b yourname_sync LAST
$ git rebase --onto master -i FIRST
```

You will now have to deal with any merge conficts.  Generally we do
not touch the commit messages.

TODO: rebase again for any new commits:

Once the rebase is completed, there are several checks that are made
before the sync branch can be pushed to master.  This is to catch
mistakes and to make sure no MAINTAINER lines have been added since we
do not use those.

```Shell
$ cd /usr/ports
$ find . -name Makefile | xargs grep MAINTAINER | \\
grep -v -e 'IS_' -e '???' -e 'MAINTAINERCLEANFILES' \\
-e 'MAINTAINER_MODE' -e 'MAINTAINERS' -e 'MAKE_FLAGS'
$ find . -name Makefile | xargs grep ^REVISION | grep -v pobj \\
| awk -F"=" '{print $1}' | uniq -d
$ make index
```

TODO test build/compare

TODO push to master

