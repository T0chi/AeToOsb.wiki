**Abbreviations:** ATO or AEOSB, whichever is easiest to write.

Most of the general functionality should be working now.

List of features can be found [here](https://github.com/T0chi/AeToOsb#features).

# Compatibility
It may only work from one of these versions.

### After Effects CC 2015.1 (13.6.0)
> **Scripting methods added**
> * Added: _Layer.id_ **<--- this one **was** being used in earlier versions of this plugin (beta)**

### After Effects CC 2017.1 (April 2017, version 14.2)
_.osu bookmark import functionality will not work before this version. Added in [v1.0.7](https://github.com/T0chi/AeToOsb/releases/tag/v1.0.7)._
> **Scripting Access to Composition Markers**
> * Added: _CompItem.markerProperty_

### After Effects 2022 (October 2021, version 22.0)
* AeToOsb has only been tested in this version.

# Interface
## AeToOsb Launcher

This is the first window which you will see. It's basically a launcher, and it's for when you want to close the main window to save space on your screen.

![AeToOsb Launcher](https://i.imgur.com/OqdVHsV.png)

## Home tab

The Home tab is for when you are ready to export a composition, or something like that :-). Use it for whatever you want!

> **Render and import:** use this to export any composition which has unsupported layers **(Disabled layers are ignored)**. They will be exported as .png GIF frames. You can also run this with currently selected compositions in the project panel.

![Home tab](https://i.imgur.com/1Z8da05.png)

## Utilities tab
### General tab
![General tab](https://i.imgur.com/Zx1kmx5.png)

> **Layer Group Helper:** Type in a group name and click "Apply" to group selected layers into one layer in storybrew. Click "Apply" again to delete existing group markers.

![Layer Group Helper](https://i.imgur.com/VFH6YiT.png)

> **Origin Helper:** Click on any origins to assign origin info onto selected layers. Click on any origins again to delete existing origin markers.

![Origin Helper](https://i.imgur.com/xVlxtIh.png)

> **Layering Helper:** Chose a layer type, and click on "Apply" to assign layering info onto selected layers. Click "Apply" again to delete existing layering markers.

![Layering Helper](https://i.imgur.com/I9hssvR.png)

### Text & Keyframe tab
> **Text Helper:** is a utility which helps you split a Text layer into individual letters, words or lines. This is useful for when creating more advanced lyrics stuff.

> **Keyframe Helper:** bakes a property and adds a keyframe every [custom interval] milliseconds. (a property is an object which affects a layer, like Scale, Position, Opacity etc). Baking basically means adding a keyframe every single frame, but in this case you can slightly reduce the amount of keyframes when the option "Optimize keyframes based on motion" is checked, in another case you can use the built-in effect "Smoother" to remove unnecessary keyframes after baking. "Smoother" can be found in the After Effects application under `Window > Smoother`.

![Text & Keyframe tab](https://i.imgur.com/pSVjZtR.png)

### Loop tab
> **Loop Helper:** Click on "Start" or "End" to fill in the current frame into the input fields, choose a loop type, and click "Apply" to assign loop info onto seleced layers. Click "Apply" again to delete existing loop markers.

> You can type in the frames manually if you want to, find the current frame right below the Timecode/Frames units inside your composition (to the far left).

> **IMPORTANT:** (Optional) If your layer is a manually imported sequence, then remember to also add a loop marker onto it (start and end frame will be ignored).

![Loop Helper](https://i.imgur.com/WttDpdQ.png)

## Settings tab

The settings tab is for tweaking a few stuff to your likings. Some of the settings is disabled because I haven't implemented the functionality yet.

> **Scriptslibrary folder:** paste your storybrew project's scriptslibrary folder here.

> **Output path:** paste a path for the output of the exported composition data (.json file). Ideally the path should be in the same storybrew project folder.

![Settings tab](https://i.imgur.com/HbpAiWu.png)

## Status tab

This is only used when running the "Render and import" task, located in the Home tab.

![Status tab](https://i.imgur.com/kGn2JdI.png)

# Todo List
* Sync certain changes from AeToOsb.cs to AE exported comps & layers.
* Make a few effects compatible for export like; gradient, audio spectrum, drop shadow, image filters etc
* Full Shape bezier paths functionality
* Make 3D layers exportable
* Marker that flags a layer/composition as (hitobject-overlay-effect)
* Possibly support masking, [gaussian blur, drop shadow & outer glow](https://docs.microsoft.com/en-us/dotnet/api/system.windows.media.drawinggroup.bitmapeffect?view=windowsdesktop-6.0) effects using [PresentationCore.dll](https://docs.microsoft.com/en-us/dotnet/api/system.windows.media.effects?view=windowsdesktop-6.0)

If you want to help and contribute to this project, then go to [Contribute](https://github.com/T0chi/AeToOsb/wiki/Contribute) to see what you need to know before starting.
* You may need to know a bit about how After Effects works, before diving into this.