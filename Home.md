### AeToOsb
**Abbreviations:** ATO, ATOSB or AEOSB, whichever is easiest to write.

A lot of stuff still needs to be implemented, but most of the general functionality should already work.

### Disclaimer
It may only work from one of these versions:
* After Effects CC 2015.1 (version 13.6.0)
* After Effects 2022 (October 2021, version 22.0)

***

### Previews
**AeToOsb Launcher**

This is the first window which you will see. It's basically a launcher, and it's for when you want to close the main window to save space on your screen.

![AeToOsb Launcher](https://i.imgur.com/Dj05W5r.png)


**Home tab**

The Home tab is for when you are ready to export a composition, or something like that :-). Use it for whatever you want!

> **Render and import:** use this to export any composition which has unsupported layers **(Disabled layers are ignored)**. They will be exported as .png GIF frames. You can also run this with currently selected compositions in the project panel.

![Home tab](https://i.imgur.com/j57pRKD.png)


**Utilities tab**

More utilities will probably be added in the future (if I'm not too lazy lol), but you can use these two for now.

> **Text Helper:** is a utility which helps you split a Text layer into individual letters, words or lines. This is useful for when creating more advanced lyrics stuff.

> **Keyframe Helper:** bakes a property and adds a keyframe every [custom interval] milliseconds. (a property is an object which affects a layer, like Scale, Position, Opacity etc). Baking basically means adding a keyframe every single frame, but in this case you can slightly reduce the amount of keyframes when the option "Optimize keyframes based on motion" is checked, in another case you can use the built-in effect "Smoother" to remove unnecessary keyframes after baking. "Smoother" can be found in the After Effects application under `Window > Smoother`.

![Utilities tab](https://i.imgur.com/oRX2Rvg.png)


**Settings tab**

The settings tab is for tweaking a few stuff to your likings. Some of the settings is disabled because I haven't implemented the functionality yet.

> **Scriptslibrary folder:** paste your storybrew project's scriptslibrary folder here.

> **Output path:** paste a path for the output of the exported composition data (.json file). Ideally the path should be in the same storybrew project folder.

![Settings tab](https://i.imgur.com/UMBwqVF.png)


**Status tab**

This is only used when running the "Render and import" task, located in the Home tab.

![Status tab](https://i.imgur.com/TOzQoqn.png)


***

### Todo List
* Reuse same sprites if identical (shape layers & solids)
* Convert Solid to sprites like Shapes layers.
* Improve separated Text and parented layers export speed and performance by applying expressions on properties > convert them to keyframes
* Support abbreviations for markers (best for layers with short duration)
* Make origin markers optional and fall back to centre if none detected
* Convert .ai svg shapes to AE shapes
* Possibly support masking, [gaussian blur, drop shadow & outer glow](https://docs.microsoft.com/en-us/dotnet/api/system.windows.media.drawinggroup.bitmapeffect?view=windowsdesktop-6.0) effects using [PresentationCore.dll](https://docs.microsoft.com/en-us/dotnet/api/system.windows.media.effects?view=windowsdesktop-6.0)
* Store all commands in a dictionary/list with 3 pairs (easing, time, value) and make it possible to change these values for any sprite's commands before generating them as .osb in storybrew
* Convert keyframe easings from After Effects to compatible easings in storybrew/.osb
* Loop helper, to apply loop info on layers so layer will be converted to a LoopGroups when exported
* Make scale and rotation work on parented layers
* Independently keyframe the scale and opacity on Text letters on export
* Make a few effects compatible for export like; fill color, gradient, audio spectrum, drop shadow, image filters etc
* Make 3D layers exportable
