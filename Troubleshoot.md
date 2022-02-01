## Unsupported Layers
* Composition
* Adjustment
* Light
* Solid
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
* Sequence
* Shape

**To be supported:**
> * Camera
> * 3D transforms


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

### Unexpected error during Updating
![Newtonsoft.Json.dll error](https://i.imgur.com/7It9sTF.png)

Unsolved for now, I think this is a VS Code error. (Thank u Seros for getting this error!! :D)