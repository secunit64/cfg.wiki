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

List of Applications

```
1Password 7.app
Adobe Acrobat DC
Adobe Acrobat Reader DC.app
Adobe Creative Cloud
Adobe Dimension CC
Adobe Lightroom CC
Adobe Lightroom Classic
Adobe Photoshop CC 2019
Affinity Designer.app
Affinity Photo.app
Affinity Publisher Beta.app
Alfred 3.app
AmpMe Desktop.app
Anaconda-Navigator.app
App Store.app
Atom.app
Automator.app
Backup and Sync.app
BibDesk.app
Blender.app
Blenderplayer.app
CLion.app
Calculator.app
Calendar.app
CamRanger.app
Capo.app
Chess.app
Cisco
Contacts.app
Crestron
Crestron AirMedia.app
DVD Player.app
DaisyDisk.app
Dashboard.app
DesktopStreamer.app
Dictionary.app
Docker.app
Dropbox.app
Epic Games Launcher.app
Espresso.app
Evernote.app
FaceTime.app
Firefox.app
FocusTime.app
Font Book.app
Go2Shell.app
Google Chrome.app
HandBrake.app
Hemingway Editor.app
Image Capture.app
Julia-1.1.app
Keynote.app
Kindle.app
Launchpad.app
Leap Motion App Home.app
Leap Motion Orientation.app
Leap Motion.app
MATLAB_R2017b.app
Magnet.app
Mail.app
Managed Software Center.app
Maps.app
Messages.app
Microsoft Excel.app
Microsoft OneNote.app
Microsoft Outlook.app
Microsoft PowerPoint.app
Microsoft Silverlight
Microsoft Word.app
Mission Control.app
Notes.app
Numbers.app
ON1 Photo RAW 2018
OmniFocus.app
OmniGraffle.app
OmniPlan.app
OneDrive.app
PDF Expert.app
Pages.app
Papers.app
ParaView-5.4.1.app
Parallels Client.app
Photo Booth.app
Photos.app
Pinegrow.app
Pocket.app
Preview.app
Prezi Next.app
Prezi.app
PyCharm.app
QuickTime Player.app
R.app
RStudio.app
Raindrop.io.app
Reminders.app
Report Phishing.app
Riffstation.app
Safari.app
Self Service.app
Send to Kindle
Siri.app
Skype Meetings App.app
Skype for Business.app
Skype.app
Slack.app
Sparkle.app
Spotify.app
Stickies.app
Sublime Text.app
System Preferences.app
TeX
TeXShop.app
TeamViewerQS.app
Texpad.app
TextEdit.app
The Unarchiver.app
Time Machine.app
Tonebridge Guitar Effects.app
Tuxera Disk Manager.app
Unity
Utilities
VLC.app
VMware Fusion.app
Vidyo Neo.app
Visual Studio Code.app
VyprVPN.app
WebStorm.app
WhatsApp.app
Xcode.app
calibre.app
iA Writer.app
iBooks.app
iTerm.app
iTunes.app
nteract.app
zoom.us.app

```