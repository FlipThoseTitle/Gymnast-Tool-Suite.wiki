# Importing Animation
In order to import the animation, we're going to be using the **Animation Tool** for this one. Make sure you've already downloaded the `.blend` scene for the rig.

The rig has 3 variation:
- Armature IK
- Armature
- No Armature

## Import Animation
1. Select the skeleton xml for the dependencies path. `(0. xml For Vector, skeleton.xml for SF2)`
<img width="342" height="100" alt="image" src="https://github.com/user-attachments/assets/1b621bb1-d97a-4d69-95a8-1edea39a1f5a" />

2. Press Import Animation, select the .bin animation that you wish to import to the rig.
<img width="338" height="171" alt="image" src="https://github.com/user-attachments/assets/49db07a6-8b71-4cb9-ba27-9df1ab1d5f54" />

**Note:**
- For No Armature Rig, you can import the animation right away without configuring anything.
- For Armature and Armature IK Rig, follow the import settings below:
<img width="358" height="186" alt="image" src="https://github.com/user-attachments/assets/148d29ee-95cf-4ba7-b129-8c83c948dc92" />

## Export Animation
1. After you've finished animating your character. Make sure the skeleton xml is selected for the dependencies path
2. Press Export Animation, name your file and save.
<img width="336" height="91" alt="image" src="https://github.com/user-attachments/assets/0af61170-b610-4530-942e-140df6600c5f" />

## Model Animation
There are cases where the `.bin` file animation is also animated along with a certain model, such as bike or composite weapon. Here's how to import them:
1. Select the skeleton xml for the dependencies path. `(0. xml For Vector, skeleton.xml for SF2)`
2. Select the model xml for the model path. `(Ex. bike.xml, weapon_super_composite_sword.xml)`
<img width="339" height="177" alt="image" src="https://github.com/user-attachments/assets/de03d495-e0d3-4b52-8402-9a4fa02a75bd" />

3. Press Import Animation, select the .bin animation that you wish to import to the rig.

**Important: the Model may need a set-up, which you can find the guide for here:**