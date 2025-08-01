# Animation Tool
Animation tool give you the ability to be able to import .bin animation, edit it and then export it to as bin file. There are many settings and option to go through, which will be covered on this page.

<img width="333" height="653" alt="image" src="https://github.com/user-attachments/assets/f23722fa-4e28-4b29-bc27-8ecdffae1edc" />

## Path
This is the path directing to the XML file, which is separated into two types:
- Dependencies XML - skeleton of the model (Ex. skeleton.xml or 0.xml)
- Model XML - the model itselves, such as hunter.xml, barrier_3.xml, and weapon_baton.xml

#### Dependencies (OPTIONAL)
Dependencies XML is an XML containing node that the Model XML will be referencing from. For example; body.xml contains the capsule that is referencing the nodes/edges/figures from the Dependencies XML.

#### Model XML
Model XML is a model XML, self-explanatory. This path will be used for all of the main operators. If you wish to load model such as ladder into the blend scene, you can select the directory to the XML file of the weapon, then Convert XML to OBJ.




