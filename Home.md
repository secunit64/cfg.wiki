My Start Up Script for setting up OS X:

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew tap homebrew/cask
brew tap homebrew/cask-drivers
brew tap homebrew/cask-versions
brew tap homebrew/science
brew tap homebrew/services

brew cask install 1password
brew cask install adobe-creative-cloud
brew cask install anaconda
brew cask install atom
brew cask install blender
brew cask install clion
brew cask install docker
brew cask install dropbox
brew cask install espresso
brew cask install evernote
brew cask install go2shell
brew cask install google-chrome
brew cask install iterm2
brew cask install julia
brew cask install kindle
brew cask install mactex
brew cask install minikube
brew cask install omnifocus
brew cask install omnigraffle
brew cask install omniplan
brew cask install pinegrow
brew cask install prezi
brew cask install pycharm
brew cask install r-app
brew cask install raindropio
brew cask install rstudio
brew cask install skype
brew cask install spotify
brew cask install sublime-text
brew cask install texpad
brew cask install unity
brew cask install vagrant
brew cask install virtualbox
brew cask install visual-studio-code
brew cask install webstorm
```

With `brew install`

```
brew install cmake
brew install cookiecutter
brew install elixir
brew install emacs
brew install erlang
brew install ffmpeg
brew install git
brew install git-lfs
brew install go
brew install hdf5
brew install ilmbase
brew install imagemagick
brew install kubernetes-cli
brew install netcdf
brew install nginx
brew install postgresql
brew install sbcl
brew install wxmac
brew install xvid

```

Other miscellaneous installs

```
    curl -o /tmp/ql.lisp http://beta.quicklisp.org/quicklisp.lisp
    sbcl --no-sysinit --no-userinit --load /tmp/ql.lisp \
       --eval '(quicklisp-quickstart:install :path ".quicklisp")' \
       --quit
    # for emacs slime integration - https://lisp-lang.org/learn/getting-started/
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
    nvm install node
    npm install -g brunch 
    npm install -g webpack
    npm install --global generate generate-license
    apm install nuclide emmet language-elixir atomic-emacs
    mix local.hex
    mix archive.install https://github.com/phoenixframework/archives/raw/master/phoenix_new.ez
    curl https://sh.rustup.rs -sSf | sh
```