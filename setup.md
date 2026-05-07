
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

## 5.Oh-My-Zsh
```
plugins=(
  git
  aliases
  history
  copyfile
  copypath
  docker
  docker-compose
  mise
  brew
  github
  golang
  you-should-use
  zsh-completions
  zsh-autosuggestions
  zsh-syntax-highlighting
  zsh-fzf-history-search
)
```

## 6.ghostty config
```
# ~/.config/ghostty/config

# ========================================
# Shift+Enter設定（環境によっては必要）
# ========================================
# 通常は不要ですが、Shift+Enterが効かない場合は以下を追加
# keybind = shift+enter=text:\n

# ========================================
# フォント設定
# ========================================

# Nerd Fontを使用（アイコン表示に対応）
#font-family = "JetBrains Mono"
font-family = BlexMono Nerd Font Mono
font-size = 14
font-family = BlexMono Nerd Font Mono

# ========================================
# テーマ設定
# ========================================

# ダーク/ライトモードで自動切り替え
theme = light:Catppuccin Latte,dark:Catppuccin Mocha
#theme = Catppuccin Mocha

# ========================================
# ウィンドウ設定
# ========================================

# 起動時のウィンドウサイズ
window-height = 40
window-width = 160

# パディング（読みやすさ向上）
window-padding-x = 12
window-padding-y = 12
window-padding-balance = true

# ウィンドウ状態を保存
window-save-state = always

# macOS: タイトルバースタイル
macos-titlebar-style = tabs

# add settings
window-inherit-working-directory = true
window-save-state = always

# ========================================
# パフォーマンス設定
# ========================================

# スクロールバック行数（大量出力に対応）
scrollback-limit = 10000

# マウス関連
mouse-hide-while-typing = true
mouse-scroll-multiplier = 2

# ========================================
# シェル統合
# ========================================

# シェル統合を有効化
shell-integration = detect
shell-integration-features = cursor,sudo,title

# ========================================
# 便利なキーバインド
# ========================================

# 設定リロード
keybind = cmd+shift+comma=reload_config

# スプリット操作
keybind = cmd+d=new_split:right
keybind = cmd+shift+d=new_split:down
keybind = cmd+w=close_surface

# スプリット間移動（Vim風）
keybind = ctrl+cmd+h=goto_split:left
keybind = ctrl+cmd+j=goto_split:bottom
keybind = ctrl+cmd+k=goto_split:top
keybind = ctrl+cmd+l=goto_split:right

# プロンプト間ジャンプ（Claude Codeの出力を素早く確認）
keybind = cmd+up=jump_to_prompt:-1
keybind = cmd+down=jump_to_prompt:1

# コピペ対応
keybind = super+v=paste_from_clipboard
```
