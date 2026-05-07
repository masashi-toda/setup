
# Setup

## 1. コマンドラインツール
    - xcode-select --install
    - xcode-select -p

## 2. Mac OS
	https://qiita.com/itigoppo/items/37c50de44387f039047f
	https://dev.classmethod.jp/articles/mac-recommended-initial-settings/
    * Doc
    - defaults write com.apple.dock autohide-time-modifier -float 0.5
    - defaults write com.apple.dock autohide-delay -float 0
    - defaults write com.apple.dock tilesize -int 50
    - defaults write com.apple.dock magnification -bool true
    - defaults write com.apple.dock largesize -int 64
    - defaults write com.apple.dock orientation -string left
    - defaults write com.apple.dock hide-notification-badges -bool true
    - defaults write com.apple.dock mru-spaces -bool "false"
    - defaults write com.apple.dock show-recents -bool false
    - killall Dock
    * Finder
    - defaults write com.apple.finder AppleShowAllFiles -bool true
    - defaults write NSGlobalDomain AppleShowAllExtensions -bool true
    - defaults write com.apple.finder ShowPathbar -bool true
    - defaults write com.apple.finder ShowStatusBar -bool true
    - defaults write com.apple.finder NewWindowTarget -string "PfHm"
    - defaults write com.apple.finder FXDefaultSearchScope -string "SCcf"
    - defaults write com.apple.finder ShowItemInfo -bool true
    - defaults write com.apple.finder DisableAllAnimations -bool true
    - killall Finder
    * OS
    - defaults write NSGlobalDomain KeyRepeat -int 2
    - defaults write NSGlobalDomain InitialKeyRepeat -int 15
    - defaults write NSGlobalDomain NSWindowResizeTime -float 0.001
    - defaults write NSGlobalDomain NSAutomaticCapitalizationEnabled -bool false
    - defaults write NSGlobalDomain AppleShowScrollBars -string "Always"
    - defaults write NSGlobalDomain NSQuitAlwaysKeepsWindows -bool true
    - defaults write NSGlobalDomain NSAutomaticSpellingCorrectionEnabled -bool false
    - defaults write NSGlobalDomain NSAutomaticQuoteSubstitutionEnabled -bool false
    - defaults write NSGlobalDomain NSAutomaticDashSubstitutionEnabled -bool false
    - defaults write NSGlobalDomain NSScrollAnimationEnabled -bool false
    - defaults write NSGlobalDomain _HIHideMenuBar -bool true
    - defaults write -g ApplePressAndHoldEnabled -bool false
    - defaults write -g com.apple.swipescrolldirection -bool false
    - defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool true
    - defaults write com.apple.desktopservices DSDontWriteUSBStores -bool true
## 3.Homebrew
    - https://brew.sh/ インストールコマンドをコピーして実行
    - brew -v
## 4.Softwares (GUI)
    - brew install --cask ghostty
    - brew install --cask cursor
	- brew install git
	- brew install gh
