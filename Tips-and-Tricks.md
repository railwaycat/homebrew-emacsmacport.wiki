### Start Emacs.app GUI from command line/Shell
Both `brew` and `brew cask` installation will place an `emacs` command under your `$(brew --prefix)/bin`, however this `emacs` command behaviors different because of the method behind: `brew cask` installs a single macOS app bundle and `brew` installs files following the UNIX tradition, under `$(brew --prefix)` directory. 

By default, run `emacs` command from command line will starts the Emacs.app GUI if you installed from `brew cask` and the same command will starts the Emacs TUI (emacs -nw) if you installed from `brew`. 

For `brew` users, an option `--with-starter` could be used to place a simple GUI starter under `$(brew --prefix)/bin` as `emacs` command, this starter will starts the Emacs.app GUI as the same behavior as `brew cask`.

Other starter scripts can be found from this [gist](https://gist.github.com/railwaycat/4043945) and its comments. 