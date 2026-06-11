If you want to contribute to the project, you'll need to use Github. That's the site you're reading this on right now. Simply put, Github is a platform that allows us to store and manage our project in the cloud, which allows remote collaboration from anywhere on the world. That may sound complicated, but for most contributors that just comes down to downloading and uploading files.

NOTE: To contribute, it is required that you have a Github Account, that you have the [Github Desktop](https://desktop.github.com/download/) app installed (or know how to use git on the command line), and that you have Godot installed on your machine. ([Godot Installation Guide](Godot-Installation-Guide))

## Basic Git Operations
Git is the system that runs all file transfers underneath Github. It was developed by the same person who created Linux. There are a few actions that you will have to perform to obtain a copy of the project on your own device: 

### Pulling and Fetching

Pulling and fetching have to do with downloading files. Fetching is the action of obtaining info about what files are there to download, and pulling is truly downloading those available files. Before you pull, you fetch. When you decide to start working on something, always fetch and pull first, to make sure that your changes aren't in conflict with changes that are present on the cloud but you haven't pulled in yet. Luckily, if you use the Github Desktop app, you won't need to remember in what order to do things. Usually the logical next step is the only available option to press.

### Committing and Pushing

Committing and pushing have to do with uploading files. There is an important distinction between the two; committing uploads nothing to the project, while pushing does. Commits are basically groups of changes to files that you have labeled and saved. For example, if you made a new level, you'd commit all your changes with a title like "Added level x". What this does is that all your changes get grouped and saved. They have been classified as committed and will not exist as changes anymore to the Git system anymore. When you make other changes, those will pop up, and you can commit those new changes as well. When you are done with your work, you upload all your commits to the project by pushing. Pushing uploads all the commits you made to the project since your last push at once.