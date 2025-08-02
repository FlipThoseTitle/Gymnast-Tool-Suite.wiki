# Nekki's Implementation
Nekki has developed a unique approach to character modeling and animation, specifically tailored for their games like Vector and Shadow Fight 2. Instead of using common industry formats like .obj, .fbx, or skeleton-based rigs (armature bones), their system is built around a custom framework consisting of XML and binary files. This page explains the core concepts you need to understand in order to work with these files.

## Animation
To properly modify or create animations for Nekki games, we need to understand how Vector and Shadow Fight 2 utilizes its animation and how different they are from other games.
### Node System
Nekki uses a node-based animation system, where each node represents a single point in 3D space, essentially functioning as a vertex. These nodes correspond to body joints or a body part `(Ex. NShoulder_1, NStomach)` and are animated directly, without any skeleton. Instead of animating joints through a rig or armature, the animation system updates node positions frame by frame.

<img width="255" height="339" alt="image" src="https://github.com/user-attachments/assets/9a0c4137-4faa-42cd-9b78-33cc42347702" />

<img width="636" height="371" alt="image" src="https://github.com/user-attachments/assets/b986490e-9319-49c9-9ed2-0b658327cc54" />

<img width="636" height="329" alt="image" src="https://github.com/user-attachments/assets/3ba88960-a278-4d5b-a4e9-545e96de4a89" />

### Moves XML
Moves XML is a configuration file that controls how the character animation works in the game. This allows modders to create custom animation and set up other configuration.

### [Vector's Moves_New Documentation](https://docs.google.com/document/d/1ToSHlSKvf6xPlluZWWeMSdP6jfOug04L4grtO318YgI/edit?usp=sharing)

### Frame Rate and Interpolation
Animations stored in `.bin` file is fixed at a 20 FPS The animation is then interpolated to 60 FPS in-game. This means the animation must be animated at 20 FPS for the speed to be correct. Additionally, the moves file usually contains the attribute config called "MidFrames" that allows you to correct the animation playback. MidFrames defines the number of interpolation (or buffer) frames inserted between each keyframe of the animation from the .bin file.
The animations in the .bin file are usually animated at 20 FPS. Setting `MidFrames="2"` means that it will insert 2 interpolation frames between each original frame, making the animation appear smooth and play at its intended speed; roughly 60 FPS.
* For 20 FPS Bin; Use `MidFrames=”2”`
* For 30 FPS Bin; Use `MidFrames=”1”`
* For 60 FPS Bin, Use `MidFrames=”0”`

<img width="280" height="209" alt="image" src="https://github.com/user-attachments/assets/a5ca04c8-3173-4453-a6ed-c6d49d54d248" />





