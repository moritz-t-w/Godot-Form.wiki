## ~~Asset Library~~
~~[Asset Library Page](https://godotengine.org/asset-library/asset/9752)~~ <br>
~~You can install this Plugin from the Godot Asset Library by searching "Godot Form" in the Asset Library tab in the Godot Editor.~~
## Git
There is a separate Repository for the non Asset Library version, where the code is not inside of `addons/form` to make it easier to work with, especially with git.
### Submodule
> Requires git version 1.5.2 or higher.
If you want to use this plugin inside of a git repo, you can add it as a git submodule like so:
```bash
git submodule add https://github.com/moritz-t-w/Godot-Form.git addons/form
```
This way it won't get added to your remote, only a reference to it.
To update the plugin, you can run this:
```bash
git submodule update --remote
```
To clone the repo along with the submodule, you can add the `--recurse-submodules` flag to the `git clone` command.
### Clone
You can also clone this repo into your project's `addons` folder like so:
```bash
git clone https://github.com/moritz-t-w/Godot-Form.git addons/form
```
> If your project is already a git repo you should use [Git Submodule](#git-submodule) or [Git Subtree](#git-subtree) instead.
### Subtree
> Requires git version 1.7.11 or higher.
As an alternative to [Git Submodule](#git-submodule) you can also use `git-subtree` instead. Note that `git-subtree`, replicates the commits from the subtree into your repository. `git-subtree` is particularily useful if you want to contribute to this project.
```bash
git subtree add --prefix addons/form https://github.com/moritz-t-w/Godot-Form.git
```
## Manual (not recommended)
You can also download the [latest release](https://github.com/moritz-t-w/Godot-Form/releases/latest) and extract it into your project's `addons` folder. This is not recommended, because it won't be updated automatically. <br>
Alternatively you can [download](https://github.com/moritz-t-w/Godot-Form-AL/releases/download/latest/addons.zip) the compressed `addons` folder from the [latest release](https://github.com/moritz-t-w/Godot-Form-AL/releases/latest) of this repository and unzip it into your project's root folder.