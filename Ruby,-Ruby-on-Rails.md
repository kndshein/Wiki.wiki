#### rbenv

1. Check if rbenv is installed using `rbenv`. If installed upgrade using `git -C "$(rbenv root)"/plugins/ruby-build pull`
2. `sudo apt install rbenv`
3. `mkdir -p "$(rbenv root)"/plugins`
4. `git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build`
5. View possible ruby versions `rbenv install --list`

#### Ruby
1. Install ruby version with numerical beginning `rbenv install 3.0.0` (at the time of writing this, the latest version without dev is 3.0.0)
2. `rbenv versions` to check all installed versions. `*` is placed next to the currently used version
3. `rbenv global 3.0.0` to switch to the newly installed version
4. `rbenv versions` to confirm
5. `rbenv rehash` then restart the terminal.

#### Install a gem to install Rails

1. List gems with `gem list`
1. Run `gem install pry` to install a gem called pry.  It's a ruby REPL command
1. Run `rbenv rehash` to tell computer we've installed a new gem
1. List gems with `gem list` look for `pry`
1. Run `pry` to start pry command
1. Inside pry type `2 + 2`
1. If that works, type quit