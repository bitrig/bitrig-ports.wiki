This page just provides a list of the git hash ranges used for each port sync.
It references the openbsd branch which is imported from cvs (although we
will switch to using xenocara here in the near future).

| Sync Date | Start Commit | End Commit | Tag Name |
|-----------|--------------|------------|----------|
|2015/01/01|?|010b3be|sync_20141219|
|2015/01/16|cc5812c|ba1a82b|sync_20150113|
|2015/02/05|18478e4|6326bbf|sync_20150203|
|2015/03/20|8f104bd|0f2ff2a|sync_20150303|
|2015/03/22|8c65cd6|853870a|NA (intermediate sync)|
|2015/04/09|f28e8ae04fd|87867cb1f|sync_20150323|
|2015/04/09|a8df1695b0552|4b466655|NA (intermediate sync)|
|2015/05/20|238456b136618|8ff91c230603227edfe0|NA (intermediate sync)|
|?|8dbfb63|8285e3b8376797|?|

Note: Commits 11c0c8f and 0850170 from the openbsd branch should be
skipped in the next sync (tor update) since they were cherry-picked
into the current sync.
