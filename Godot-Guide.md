# Installation

If you want to get started with helping us build levels, add art, or even code, you will need to install Godot. There is not much special about this process, so if you already know how to do so, you can skip this guide.

Godot is the game engine we use to build Shotgun Hands. It is open source, lightweight and free forever. This means no hidden costs for us, and quick startup times of both the engine and the game itself. The steps to installing Godot are as follows:

1. Download Godot from [this page](https://godotengine.org/download/archive/4.5.1-stable). Press the "Standard" button next to your operating system.
2. Open the file you just downloaded. There is no installation wizard, it'll just throw you right into the engine. Godot is self-contained, which means you can't really install it, not from this executable file at least. It'll just run immediately upon opening the executable.

Opening the executable should throw you into the project manager. If that is the case, you have successfully "installed" Godot! That's it!

***

If you already have Github set up, you can clone the repository and open it in Godot. If not, and you just want to take a look in Godot, create a new project. The settings you pick do not matter.

***

# Using Godot

Opening a project will land you in this interface:

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/357a0143-1902-42cb-b811-09e32e52e97a" />

This is the main Godot interface. From here you will be doing most of your work. Let's go through the important parts.

1. The Scene Tree
<img width="279" height="503" alt="image" src="https://github.com/user-attachments/assets/b39f535f-335a-4816-97aa-7ef6b3571f83" />

This is where the nodes in the current scene are displayed. Nodes are objects that can be hierarchically organized. This results in parent-child-relations. A "child" is a node that belongs to another node, and the "parent" is the node that owns the "child". In the following example, the upper node is the parent and the lower node is the child. Their relation is visualized by their height in the scene tree and the line with a sharp corner connecting the two:

<img width="279" height="503" alt="image" src="https://github.com/user-attachments/assets/df9e8477-07f9-486e-be71-7520c51b842f" />

There are tons of different kinds of nodes. You probably won't be having to add nodes to the scene manually, the level editor will take care of that.

A "scene" is just a collection of nodes which can be saved to a file. Separate levels are separate scenes.