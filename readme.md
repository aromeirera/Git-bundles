# Git-bundles
## Git-bundle1
### Exercisse 1
USER@DESKTOP-PI74NR6 MINGW64 ~/Desktop/Git revision (main)
$ git branch
* main

USER@DESKTOP-PI74NR6 MINGW64 ~/Desktop/Git revision (main)
$ git checkout -b dev
Switched to a new branch 'dev'

USER@DESKTOP-PI74NR6 MINGW64 ~/Desktop/Git revision (dev)
$ git checkout -b test
Switched to a new branch 'test'

USER@DESKTOP-PI74NR6 MINGW64 ~/Desktop/Git revision (test)
$ git switch dev
M       readme.md
Switched to branch 'dev'

USER@DESKTOP-PI74NR6 MINGW64 ~/Desktop/Git revision (dev)
$ git branch -d test
Deleted branch test (was 5690eba).

USER@DESKTOP-PI74NR6 MINGW64 ~/Desktop/Git revision (dev)

