The Bitrig ports tree is periodically synced with the OpenBSD ports
tree that it originally forked from.  The general procedure will be
documented here (although this is still somewhat a work in progress).
This is not something a user would ever need to or want to do.

OpenBSD ports use cvs for version control so we have to use the git
mirror provided at xenocara.org.

TODO describe how we do the actual import into the openbsd branch.

```
$ cd /usr/ports/
```

Once the rebase is completed, there are several checks that are made
before the sync branch can be pushed to master.  This is to catch
mistakes and to make sure no MAINTAINER lines have been added since we
do not use those.

```
$ cd /usr/ports
$ find . -name Makefile | xargs grep MAINTAINER | \\
grep -v -e 'IS_' -e '???' -e 'MAINTAINERCLEANFILES' \\
-e 'MAINTAINER_MODE' -e 'MAINTAINERS' -e 'MAKE_FLAGS'
$ find . -name Makefile | xargs grep ^REVISION | grep -v pobj \\
| awk -F"=" '{print $1}' | uniq -d
$ make index
```

