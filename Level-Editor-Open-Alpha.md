The level editor is gaining shape as we speak. At this point in development, the base features are there, and we need feedback about how the editor feels to use. That's why we need you guys to play around in the editor and let us know what you think. This guide will show you how to get set up so that you can start experimenting with the editor.

NOTE: This is only a testing round for feedback! No production levels ought to be built with the current state of the editor! You can of course build mock-up levels and share stuff with others.

To get started, you need to have:
1. A Github account
2. The [Github Desktop](https://desktop.github.com/download/) app installed
3. [Godot Installed](Godot-Guide#installation)

If you meet all the above requirements, it's time to get started.

## 1. Clone the repository

Cloning is the process of downloading a github project to your own device. If you want to use the editor, you'll need to download the files that belong to the editor. To do this, you need to open the Github Desktop app. When you have this opened, press on the "Current Repository" tab in the top left on the screen:

<img width="302" height="187" alt="image" src="https://github.com/user-attachments/assets/5389d70f-6549-406d-b97a-db5254c61baa" />

This will open up a list. Next to the "Filter" text box, you'll see the "add" button. Press it and select "Clone Repository":

<img width="242" height="231" alt="image" src="https://github.com/user-attachments/assets/edad6a06-429b-40c8-839d-31fdf06aafc3" />

In this window, press "URL". Then, copy-paste the link to this repository (`https://github.com/cruel-unusual-media/shotgun-hands`) in this text box:

<img width="490" height="146" alt="image" src="https://github.com/user-attachments/assets/d04e7e8f-a58d-4c9a-af7d-d345656f8b92" />

Select a place that you want to store the project on your computer in the text box below. It does not matter where that is, as long as Godot can access it. Keep in mind that it'll automatically add `shotgun-hands` behind the path you selected. You should have something like this:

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