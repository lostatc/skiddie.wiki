Each game comes with multiple difficulty settings out of the box. These settings change the parameters of the game to affect the gameplay, making it easier or harder. If these difficulty settings are too easy or too hard, it is possible to change how they affect the game or even to create new custom difficulties.

The difficulty presets for each game are stored in a JSON file:
* Windows: `%APPDATA%\skiddie\difficulty.json`
* Linux/macOS: `$XDG_CONFIG_HOME/skiddie/difficulty.json` or `$HOME/.config/skiddie/difficulty.json`

Each game in this file has a set of parameters that affect its difficulty. Each difficulty setting defines a set of values for these parameters. The file contains descriptions of what each of these parameters do, including how they affect the difficulty.

This file is automatically updated with new any games and difficulties that are added to the project. Existing difficulty settings, both the included ones and custom ones, are not overwritten. If you want to restore a difficulty to its default settings, just remove it from the file. It will be updated the next time the program is launched.