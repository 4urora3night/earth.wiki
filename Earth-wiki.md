Welcome to the Project Earth's wiki!
**Index**
- [Toml Configuration](url)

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
**Tables**

- [pacman]
- [flatpak]
- [git]
- [wget]

These can be in any order aswell.

**Lists**

- [pacman] \
  -> install (_package name_) 
- [flatpak] \
  -> install (_app ID only_)
- [git] \
  -> clone (_repository url_) \
  -> location (_the path to folder to store the repo. Folders automatically created_)
- [wget] \
  -> file (_file url_) \
  -> location (_the path to folder to store the downloads. Folders automatically created_)








