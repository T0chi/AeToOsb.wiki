## File Doesn't Exists!
If you get an error where it says something like this in After Effects, then it's most likely because your Documents folder isn't in C drive.
* You will need to change the file paths manually inside the AeToOsbLauncher.jsx and AeToOsb.jsx scripts, also in the AeToOsb.cs storybrew effect.
* Might also be why the AeToOsb folder isn't inside your Documents folder... (if it isn't then download the .zip version and drag it into that folder)

Will try to make it possible to change the location to your Documents folder in the next release.

## Unsupported Layers
* Composition
* Adjustment
* Light
* 3D transforms (temporarily)
* Placeholder
* Video
* 3D file
* Vector file

These types of layers will only remain unsupported as long as they're enabled (visible).

#### Supported Layers:
* Image
* Text
* Audio
* Null
* Solid
* Sequence
* Shape

**To be supported:**
> * Camera
> * 3D transforms

## Text Layers
**Source Text**

* Keyframes and expressions on Source Text are not supported (for now?...)

**Animators**

* Not supported (yet?)

**Letter Spacing (Tracking)**

* Tracking is only accounted for when the 'Export text per letter' option is enabled. But only for the first Tracking value (if keyframed)

## Parented Layers
### Nested parents
You might run into exporting issues when the parent of a parented layer is also parented by another layer.

`Child Layer > Parent Layer > Main Parent Layer`

## Composition
### Nested compositions
To avoid getting the "unsuported layers" error; you will need to disable the compositions within your main composition (click on the eye icon)

![Eye icon](https://i.imgur.com/n0zlxw4.png)

and then select the nested compositions in the project panel, including the main composition (the panel to the left with all your files & items) and now you can export them all at once.

![Project panel](https://i.imgur.com/QO29VYN.png)

**Remember to check if the nested compositions has the correct Start Timecode in Composition Settings (it determines when it should start on the Timeline of the main composition)**.

![Composition settings](https://i.imgur.com/WSAcuyn.png)

## Storybrew
### A generic error occurred in GDI+
![Generic error](https://i.imgur.com/mweEuxf.png)

Try to re-load Storybrew by re-saving any effects (`Ctrl + S` inside an effect).

If this doesn't help, then please contact [-Tochi](https://osu.ppy.sh/users/3664366).

### Could not find a part of the path... (Newtonsoft.Json.dll related)
![Newtonsoft.Json.dll error](https://i.imgur.com/7It9sTF.png)

If ur Documents folder isn't in C drive then I think u might get this error.