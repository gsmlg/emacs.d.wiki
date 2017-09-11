Welcome to the emacs.d wiki!

# Merge Upstream Log

- 2017-09-11
```
zddi-gao-air% git pull purcell master
From https://github.com/purcell/emacs.d
 * branch            master     -> FETCH_HEAD
Auto-merging lisp/init-javascript.el
Removing lisp/init-fci.el
Auto-merging init.el
Auto-merging .gitignore
Merge made by the 'recursive' strategy.
 .gitignore                |  1 +
 LICENSE                   |  2 +-
 README.md                 |  1 +
 init.el                   |  1 -
 lisp/init-benchmarking.el | 46 ++++++++++++++++++++++++++++++++++++++++++++--
 lisp/init-company.el      |  3 ++-
 lisp/init-docker.el       |  1 +
 lisp/init-fci.el          | 38 --------------------------------------
 lisp/init-grep.el         |  8 ++++++--
 lisp/init-haskell.el      |  2 +-
 lisp/init-ivy.el          | 35 ++++++++++++++++++++++-------------
 lisp/init-javascript.el   |  2 +-
 lisp/init-org.el          | 10 ++++++++++
 lisp/init-rails.el        |  3 ++-
 lisp/init-ruby-mode.el    |  2 --
 15 files changed, 92 insertions(+), 63 deletions(-)
 delete mode 100644 lisp/init-fci.el
```