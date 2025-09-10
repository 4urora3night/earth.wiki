Welcome to the Project Earth's wiki!

# Earth
- toml configuration

# Toml Configuration
Basic example
```toml
[pacman]
# fill with package names
install = ['git' ,'cava']
[flatpak]
# fill with package IDs
install = ['app.zen_browser.zen']
[git]
# fill with urls to repo 
clone = ['https://github.com/WeirdTreeThing/chromebook-linux-audio.git']
# and specify which location to download to
location = ['./cache/git']
[wget]
# fill with url to a file
file = ['https://raw.githubusercontent.com/4urora3night/dotfiles/refs/heads/main/pac.toml']
# and specify which location to download to
location = ['./cache/wget']
```