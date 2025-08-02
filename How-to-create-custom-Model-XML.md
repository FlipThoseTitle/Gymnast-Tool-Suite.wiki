# Creating Model
In this page, we're going over on how to create basic custom model, import the model and edit it, then export it out.

## Rig
In order to create a model, we're going to be using the Model Tool. Make sure you've already downloaded the .blend scene for the rig.

The rig has 3 variation:

- Armature IK
- Armature
- No Armature

You can use any given rig, but we're going to be using `SF2Rig_NoArmature.blend` for this example:

<img width="191" height="315" alt="image" src="https://github.com/user-attachments/assets/a7495248-e5a2-4d01-bb8f-9d43d056107f" />

## Importing Model
There are two different type of importing, which we will be going over:
- Standalone Model - `Ex. ladder_8, stool_3`
- Attached Model - `Ex. weapon_sword, helm_cap`

### Standalone Model
1. Select the model xml for the model path. `(Ex. ladder_8.xml, stool_3.xml)`. I will be using `bike.xml` as an example.
<img width="332" height="92" alt="image" src="https://github.com/user-attachments/assets/e9ee3301-fa1a-4411-b58e-f096a2dd4004" />

2. After you've selected the XML, press Convert XML to OBJ to import the model over to blender scene.
<img width="219" height="206" alt="image" src="https://github.com/user-attachments/assets/e5f2f5b1-0173-4224-b132-a3991b07904f" />
<img width="330" height="164" alt="image" src="https://github.com/user-attachments/assets/234aa73f-f256-4164-8796-cc1860762257" />

3. Let's edit the handle bar to be wider:
<img width="274" height="304" alt="image" src="https://github.com/user-attachments/assets/b06de967-8869-4b43-8ffd-7f71a1eed53e" />

4. When you're ready to export, head over to the export settings. [You can read up on what each options represent here](https://github.com/FlipThoseTitle/Gymnast-Tool-Suite/wiki/Model-Tool#export-settings). This is the most basic configuration:
<img width="331" height="295" alt="image" src="https://github.com/user-attachments/assets/85de4c2d-733c-421c-8ad5-7a8bd5ba388f" />

5. But if your type is a `Model`, it needs a pivot node. This is important, otherwise the game will crash upon trying to load the model. Enable Use Pivot, which will give us a new Pivot Vertex Group options. You can make a vertex group for the vertex that you want to be a pivot point

_**(Note: VERTEX GROUP MUST ONLY CONTAIN ONE VERTEX)**_

6. This is the final configuration for the export settings, this is ready to be exported out.
<img width="325" height="285" alt="image" src="https://github.com/user-attachments/assets/ee6c2134-c609-4781-8863-ec13bd897fb6" />
<img width="698" height="71" alt="image" src="https://github.com/user-attachments/assets/f79e4a81-f877-4994-ab81-abf513a9be3a" />

### Attached Model
We're going to be making a model that will be a usable gear. Things such as helmet, body gear or a weapon. In this example, I will be going over on how to edit a Head Gear or a Weapon.

#### Head Gear
1. Select the skeleton xml for the dependencies path. `(0. xml For Vector, skeleton.xml for SF2)`
<img width="331" height="85" alt="image" src="https://github.com/user-attachments/assets/1425f86b-9e52-4ae3-9c96-6abfc57fb766" />

2. Select the model xml for the model path. I will be using `helm_gabled.xml` as an example:
<img width="333" height="87" alt="image" src="https://github.com/user-attachments/assets/e0d8bd18-de0b-4273-b61e-d54d6a0bc4d9" />

3. After you've selected the XML, press Convert XML to OBJ to import the model over to blender scene.
<img width="571" height="444" alt="image" src="https://github.com/user-attachments/assets/0836ee0d-9299-450f-b9e6-c5da40f7a6c6" />

4. We're going to make some changes to the tip of the helmet:
<img width="226" height="257" alt="image" src="https://github.com/user-attachments/assets/149ea12e-6c9f-44aa-81c7-5b0c32f6fc40" />

5. Set-up the export settings, this is our final configuration which is ready to be exported out:
<img width="324" height="203" alt="image" src="https://github.com/user-attachments/assets/f74f2b2f-b381-4fcd-ab5a-e24209f49a8c" />

#### Weapon
1. Select the skeleton xml for the dependencies path. `(0. xml For Vector, skeleton.xml for SF2)`
<img width="331" height="85" alt="image" src="https://github.com/user-attachments/assets/1425f86b-9e52-4ae3-9c96-6abfc57fb766" />

2. Select the model xml for the model path. I will be using `weapon_machete.xml` as an example:
<img width="334" height="82" alt="image" src="https://github.com/user-attachments/assets/f1107466-8730-4e33-8241-0d18cb89d521" />

3. After you've selected the XML, press Convert XML to OBJ to import the model over to blender scene.
<img width="656" height="591" alt="image" src="https://github.com/user-attachments/assets/4e3b9fef-c4ea-4797-9b23-5ecc7a975a8a" />

4. As you can see, the weapon is merged into two shapes, we can edit it right away. But when we're trying to attach the machete to the Weapon Nodes, we need to separate it. There's two way of doing this:
  - Manual - Go into Edit Mode > Select one side of the weapon > Right click, Separate Selection:
<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/1493efe2-1d32-4825-b055-a5af490d0dc7" />

  - By Vertex Group - Import Settings allow you to automatically create the Vertex Group based on the ChildNode of the MacroNode:
<img width="550" height="322" alt="image" src="https://github.com/user-attachments/assets/5484acd8-b189-4142-889f-4db1490d3e61" />
<img width="357" height="278" alt="image" src="https://github.com/user-attachments/assets/f76f3bc6-07dc-4da8-a4c2-cf1d5980a3e3" />

5. For this example, I will be separating both of the weapon into separate part.
6. When we're ready to export, head over to the export settings and change the type to `Weapon`. This is the configuration:
<img width="330" height="260" alt="image" src="https://github.com/user-attachments/assets/ff477f85-bda9-4b4a-9c40-d3d521b4e19d" />

**Note: For Shadow Fight 2, any node with suffix like _2 means that it's the right side. This is the opposite for Vector**

7. Now what's a weapon if it cannnot attack? That's why we needed to also add an Attack Edges.
<img width="330" height="114" alt="image" src="https://github.com/user-attachments/assets/bb5737ce-b2ae-4931-9bae-06fd050ed3ea" />

8. We need to add edge to the weapon, there are two ways to do this:
  - **Import Edges** - We can import the edges of the weapon itselves, which contains the AttackEdge for us:
<img width="224" height="364" alt="image" src="https://github.com/user-attachments/assets/9c61a51b-884f-4a36-8cd3-e69ffce290e7" />
<img width="568" height="158" alt="image" src="https://github.com/user-attachments/assets/fa960835-3f0a-4e7b-b17c-8faf65e3e308" />

 We can select the middle edge, and then separate it into a different mesh, and use that as our weapon edge:

<img width="173" height="260" alt="image" src="https://github.com/user-attachments/assets/57766d91-82a6-4e45-99d5-77282b614501" />
<img width="534" height="358" alt="image" src="https://github.com/user-attachments/assets/8a9ae42c-359e-42c1-acc0-a173ae4d5f64" />

  - **Manual** - We can add our own mesh, by going into Add > Mesh > Single Vert > Add Single Vert
<img width="602" height="301" alt="image" src="https://github.com/user-attachments/assets/89ba6d69-0e85-45d7-be65-c77779b53fee" />

You can then edit this to make it the same hitboxes as the weapon:

<img width="155" height="200" alt="image" src="https://github.com/user-attachments/assets/1dad27ac-63ed-4c7d-b275-b2c40fd6cc5d" />

9. It is now ready to be exported out.