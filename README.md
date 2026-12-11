# developer-machine-setup
Repository for storing local developer configurations, scripts and settings.

## Instructions for installing VS Code Configurations

### Install Settings.json using GUI
1. Open VS Code
2. CMD + Shift + P
3. Enter "Preferences: Open User Settings (JSON)"
4. Paste settings.json in window

### Install Keybindings.json using GUI
1. Open VS Code
2. CMD + Shift + P
3. Enter "Preferences: Open Keyboard Shortcuts (JSON)"
4. Paste keybindings.json in window

### Install Settings.json using File System
1. Open "~/Library/Application Support/Code/User/settings.json"
2. Copy settings.json to file

### Install Keybindings.json using File System
1. Open "~/Library/Application Support/Code/User/keybindings.json"
2. Copy keybindings.json to file

---


## Instructions to Take a Snapshot of Installed VS Code Extensions
New extensions should be saved inside the `extensions.txt` file for tracking.

1. Install extensions however you want (GUI, CLI, marketplace)
2. Run command: `code --list-extensions > extensions.txt`
3. Run commands: `git add extensions.txt && git commit -m "add <extension-name>" && git push`


## Instructions for installing Git Aliases

New aliases should be added to both `git/aliases.sh` and `git/aliases.ps1` so all platforms stay in sync.

### Install on macOS / Linux / Git Bash
1. Open `~/.bashrc` or `~/.zshrc`
2. Add this line: `source /path/to/developer-machine-setup/git/aliases.sh`
3. Restart your terminal or run `source ~/.bashrc` (or `~/.zshrc`)

### Install on Windows (PowerShell)
1. Open your PowerShell profile: `notepad $PROFILE`
2. Add the line: `. "C:\path\to\developer-machine-setup\git\aliases.ps1"`
3. Restart PowerShell or run `. $PROFILE`

---


## How to Contribute

Checkout main and add your suggested changes to a feature branch. Open a pull request and tag the `@kevindowdy`.

Make sure to validate all changes are working and update the CHANGELOG. (the format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).)



## Applications to install manual
Install VS Code from https://code.visualstudio.com/thank-you?dv=darwinarm64&build=stable
Install Flutter from https://docs.flutter.dev/install/manual
Install Chrome from https://www.google.com/chrome/
Install Xcode from https://apps.apple.com/us/app/xcode/id497799835?mt=12Xcode then open the app
Install Docker from https://docs.docker.com/desktop/setup/install/mac-install/ then open the app
Install Claude Code

## Applications to install auto

```
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo >> /Users/kd/.zprofile                                                                
    echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/kd/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv zsh)"
brew install gh
brew install --cask dbeaver-community
brew install go
brew install --cask obs
brew install uv
uv python install 3.15 --default
uv python update-shell
brew install ffmpeg
brew install awscli

# add the flutter sdk to the local folder
sudo unzip ~/Downloads/flutter_macos_arm64_*-stable.zip -d /usr/local/ 

# Set Flutter SDK ownership
sudo chown -R "$(whoami)" /usr/local/flutter

# Configure development tools in PATH
PROFILE="$HOME/.zprofile"

add_path() {
    local entry="export PATH=\"$1:\$PATH\""

    if ! grep -Fxq "$entry" "$PROFILE"; then
        echo "$entry" >> "$PROFILE"
    fi
}

touch "$PROFILE"

add_path "/usr/local/go/bin"
add_path "/usr/local/flutter/bin"
add_path "/usr/local/bin"

### Setup local Git
git config --global user.name "Kevin Dowdy"
git config --global user.email "kdowdy@kommunityworks.com"

echo "Development environment configured successfully."

```
