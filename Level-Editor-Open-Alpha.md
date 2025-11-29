The level editor is gaining shape as we speak. At this point in development, the base features are there, and we need feedback about how the editor feels to use. That's why we need you guys to play around in the editor and let us know what you think. This guide will show you how to get set up so that you can start experimenting with the editor.

NOTE: This is only a testing round for feedback! No production levels ought to be built with the current state of the editor! You can of course build mock-up levels and share stuff with others.

To get started, you need to have:
1. A Github account
2. The [Github Desktop](https://desktop.github.com/download/) app installed
3. [Godot Installed](Godot-Guide#installation)

If you meet all the above requirements, it's time to get started.

## 1. Clone the repository

Cloning is the process of downloading a github project to your own device. If you want to use the editor, you'll need to download the game project files. To do this, you need to open the Github Desktop app. When you have it opened, press the "Current Repository" tab in the top left on the screen:

<img width="302" height="187" alt="image" src="https://github.com/user-attachments/assets/5389d70f-6549-406d-b97a-db5254c61baa" />

This will open up a list. Next to the "Filter" text box, you'll see the "Add" button. Press it and select "Clone Repository":

<img width="242" height="231" alt="image" src="https://github.com/user-attachments/assets/edad6a06-429b-40c8-839d-31fdf06aafc3" />

In this window, press "URL". Then, copy-paste the link to this repository (`https://github.com/cruel-unusual-media/shotgun-hands`) in this text box:

<img width="490" height="146" alt="image" src="https://github.com/user-attachments/assets/d04e7e8f-a58d-4c9a-af7d-d345656f8b92" />

Select a place that you want to store the project on your computer in the text box below. It does not matter where that is, as long as Godot can access it. Keep in mind that it'll automatically add `shotgun-hands` behind the paths you select. You should have something like this:

<img width="498" height="162" alt="image" src="https://github.com/user-attachments/assets/836c9882-5de6-442d-b95e-cda601832d98" />

When you are ready, press "Clone".

## 2. Fetch the right branch

A branch is a sort of "parallel project" which hasn't been incorporated into the main files. Since the editor will not be a part of the final game, the editor gets its separate branch. To retrieve the files from this branch, we need to "pull" that branch.

You'll now find yourself in a menu like this:

<img width="1180" height="675" alt="image" src="https://github.com/user-attachments/assets/08dbf925-a887-482a-a581-f33aef33a3a7" />

Go to the top bar and press the tab that says "Current branch":

<img width="418" height="265" alt="image" src="https://github.com/user-attachments/assets/82cdb423-5202-4251-8c99-cb11008f729b" />

Here, select `origin/level-editor`:

<img width="423" height="657" alt="image" src="https://github.com/user-attachments/assets/d00eca3c-622b-44a0-ae1a-4605e8400748" />

Once you have done that, your game files will automatically update. Now we can open the project with Godot.

## 3. Opening the project in Godot

This is the last step. First, open Godot. You'll get booted into this screen:

<img width="1137" height="819" alt="image" src="https://github.com/user-attachments/assets/6bc96ad1-ccd5-4a88-b241-5d9aea6cb186" />

But for you it will be empty (if you just installed Godot). To open the project files for the editor, press "Import" on the top bar:

<img width="543" height="238" alt="image" src="https://github.com/user-attachments/assets/734b3f34-6e08-4b93-8a36-19d3e5f67063" />

Now, navigate to where you told Github to put the game project files. Open the `shotgun-hands` folder and open the `project.godot` file. This will open the project in Godot.
Now you'll find yourself in a screen like this:

<img width="1020" height="500" alt="image" src="https://github.com/user-attachments/assets/d9c40216-d24f-4cc3-bd29-6481f7ca46dc" />

In the top bar of your screen, press `SGH Level Editor`: 

<img width="1338" height="209" alt="image" src="https://github.com/user-attachments/assets/9497c900-aa1e-4d28-893b-c09fa96bc5c4" />

Congratulations! You have successfully opened the level editor. From here, you can play around yourself, or follow the [Level Editor Guide](Level-Editor).



# Giving Feedback

If you find anything that bothers you, or you think should be changed (or you see any red messages in the output panel!!!!), you can contact `@mathiaseetkoekjes` on discord. Make it clear what the issue is and try to provide screenshots. Any feedback you have is greatly appreciated! 

Be careful to only submit relevant feedback, though. Current relevant feedback points are mainly about UI and UX; how the editor feels to use, how clear it is, and how it looks. Things like "I cannot add enemies" are not relevant. Those features will come later. Please check the Known issues and errors section before submitting feedback.

Thank you very much for taking the time to try out the editor. If you have any questions/issues, let me know on Discord (`@mathiaseetkoekjes`)

# Known issues and errors

There are a few bugs present that we already know the existence of. If you find these, don't report them:

Bugs:

 * Tile painting gets offset
   * This happens when your mouse enters the lower left, upper right, or upper left quarters relative to the room origin (The red-green hatch thing). Stay in the lower right quarter.


Error messages:
 * `core/variant/variant_parser.cpp:2187 - Max recursion reached`
    * This error is harmless, and it may appear when saving your level. With increasing level complexity, the amount of times this error is printed also increases drastically. I have no idea what causes it. Just ignore it.

 * `Node not found: "" (relative to "bla bla bla...").`
   * This error is also harmless, it may appear when you don't have a room selected. When you create a room or (re)select one, this message should stop being printed.