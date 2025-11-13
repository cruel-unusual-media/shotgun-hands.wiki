Globals are scripts or scenes that are automatically loaded in the background and keep running forever. You can see which scripts are loaded like this in `Project Settings > Globals`. Global scripts can be called upon from anywhere in the project.

Globals are very useful for keeping track of data and centrally managing numerous processes in the game. Our game makes use of the following globals:

* GameLogger
* DefaultPaths
* GlobalEnums
* SceneManager
* PersistentUI (Scene)