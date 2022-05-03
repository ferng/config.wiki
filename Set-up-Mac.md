# LaunchPad
## Shortcut
System Preferences | Keyboard | Shortcuts
* Disable "Turn Dock Hiding"
* Enable "Show Launchpad" with CMD+OPTION+D

# Dock
## Hide dock
System Preferences | Doc & Menu Bar
* Disable "Automatically Hide & Show"
* Set display delay to 24hrs
```bash
defaults write com.apple.dock autohide-delay -float 86400 && pkill Dock
```