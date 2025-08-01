# Overview
Before we get into the tool themselves. We need to extract the assets from the game first. The main file that is used for this addon is:
- .bin Animation
- .xml Model File

Depending on the game, where you find the assets is different. The asset for Vector (Steam Version) can be found in the game directory. The assets for Shadow Fight 2 can also be found in either the .apk or the game directory. You can also download the provided basic assets:
- [Download Vector Assets](https://drive.google.com/file/d/1hZf1BaeQIOWeuKH4skAb1tPe_L38fG0V/view?usp=drive_link)
- [Download Shadow Fight 2 Assets](https://drive.google.com/file/d/1jZDNW6Ph6IOkBLoTV5yEWbNvtp8v8YBp/view?usp=drive_link)

These are the basic assets provided, which may not include every XML from the game file. If you wish to extract the game file yourself, please refer to the next section.

# DZ Files
Most of the Nekki's game that still uses the Marmalade SDK will be using .dz file to contain most of the game assets. The dzip command-line archiving tool allows you to create compressed Derbh archives (DZ files). These archives are similar to ZIP files, but can use LZMA or proprietary dzip compression to achieve a higher compression ratio. They also support additional features such a splitting files between multiple archives.

The DZ files are used in the Marmalade version of Vector and Shadow Fight 2, we can use the dzip command-line to do these basic things:
-Compress files into .dz
-Decompress .dz

[Download DZ Files](https://drive.google.com/drive/folders/1GqB6TnPzISOev-bhVDBXdcCvExK1VwJi?usp=drive_link)

## Compressing .dz
1. Put the content to be compressed into the input folder. Ex:
<img width="910" height="454" alt="image" src="https://github.com/user-attachments/assets/94e0b998-bff5-43f4-a60f-1aa83bb169db" />

2. Run quickstart.bat to compress the content into .dz
3. The compressed file should show up in the output folder as "rename_this.dz"
4. Rename it to be the same as the .dz you are trying to modify.

## Uncompressing .dz
1. Put .dz into the output folder
2. Type "cmd" into the top directory bar of your explorer. _(Note: Please type "cmd" where the dzip.exe is located)_ Ex.:
<img width="910" height="256" alt="image" src="https://github.com/user-attachments/assets/35ba8d35-517c-4d14-b0f1-ef1fbb6a2ea8" />

3. Once the command prompt shows up, enter: `dzip.exe -d output\your_file_name.dz`
4. The extracted folder should show up in the output folder, Ex:
<img width="589" height="134" alt="image" src="https://github.com/user-attachments/assets/293b1325-73f3-44b1-952f-f4efdabf2037" />

**Note:**
- When trying to add custom assets, make sure to also include the already existing asset from the .dz you're trying to modify.