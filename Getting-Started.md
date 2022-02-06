## Install
**Before you download this plugin**, you should first make sure to have installed storybrew.

Head over to https://github.com/Damnae/storybrew/wiki to get started!

If you have never used After Effects before, then please watch this video which will give you information about the basics: https://www.youtube.com/watch?v=hb2bbfiNBXA

1. **Download the latest version of AeToOsb here: https://github.com/T0chi/AeToOsb/releases.**

2. After the download has finished run the installer. To install it manually; drag the `AeToOsbLauncher.jsx` from the the .zip file into `C:\Program Files\Adobe\Adobe After Effects <replace with version>\Support Files\Scripts` then drag the `AeToOsb` folder from the .zip file into `C:\Users\%USERPROFILE%\Documents\AeToOsb` create a new folder called AeToOsb if necessary.

3. Open After Effects and make sure _Allow Scripts to Write Files and Access Network_ is enabled in After Effects preferences. To enable this setting, you should go to `Edit > Preferences > Scripting & Preferences > Allow Scripts to Write Files and Access Network`.

4. Now to run the plugin, you should go to `File > Scripts` and select _AeToOsbLauncher.jsx_.

## Composition setup
Composition size should be exactly `1922` x `1080`. If you have already created one and need to resize it, then use 'Scale Composition.jsx' script located in `File > Scripts > Scale Composition.jsx` to resize it's content as well, and make sure to double check the composition settings `(Ctrl + K)` or `Composition > Composition Settings...`.

## Layers & Markers

![AeToOsb folder](https://i.imgur.com/fjqB0QY.png)

You need to put [markers](https://www.youtube.com/watch?v=elSOljmO87I) on some of the layers, so in both storybrew and .osb it will recognize which origin and layer each of the composition layer has. To add a marker you can use the `Numpad *` or add one manually while selecting a layer under `Layer > Markers > Add Marker`. After adding the first marker, you should either double click it after your cursor changes while hovering over it and then type in one of the following Origins or Layers below. The other way is to right click the marker after your cursor changes while hovering over it, and then click on Settings to edit it.

### **You only need to put certain markers on these layers:**
Text layers, Image layers, Sequences, Shape layers (more might be added).

> **Origins (optional):** TopLeft, TopCentre, TopRight, CentreLeft, Centre, CentreRight, BottomLeft, BottomCentre, BottomRight.
> * **Abbr.:** TL, TC, TR, CL, C, CR, BL, BC, BR.

> **Layers:** Background, Fail, Pass, Foreground, Overlay, Sound.
> * **Abbr.:** BG, F, P, FG, O, S.

> **LoopTypes (sequences only):** LoopOnce, LoopForever.
> * **Abbr.:** LO, LF, 1, 0 (1 is equal to LoopOnce, 0 is equal to LoopForever).

Marker abbreviations were added in [v0.8.3-beta](https://github.com/T0chi/AeToOsb/releases/tag/v0.8.3-beta).

## Blending Mode
Select any blending mode on a layer to apply Additive.

## Expressions
Convert and expression to keyframes (baking) to be able to export them.

* An expression is applied to a property if the color of the values are red.
* Hold down the `Alt` key while left/right clicking on a Stopwatch icon to enable expressions on a property:

![Apply Expression](https://i.imgur.com/vkuY7AG.gif)

* To disable an expression, repeat the same process as above.
* Expressions and keyframes on a TextLayer's Source Text will not be exported.
* To use Convert Expression to Keyframes, right click on a property that has an expression then go to `Keyframe Assistant > Convert Expressions to Keyframes`:

![Convert Expressions to Keyframes](https://i.imgur.com/3GUdX7P.gif)

* To remove unnecessary keyframes, use the [Smoother effect](https://helpx.adobe.com/after-effects/using/assorted-animation-tools.html#smooth_motion_and_velocity_by_removing_extra_keyframes) `Keyframe Assistant > Convert Expressions to Keyframes` or the Smooth expression ([Smooth Expression Tutorial](https://www.youtube.com/watch?v=HkkSL2gupRw)):

![Convert Expressions to Keyframes](https://i.imgur.com/3GUdX7P.gif)

## Effects
Not supported yet.

## Exporting
1. Open storybrew and create a new project.

2. Now, go to After Effects and open the plugin. Since this might be your first time using it, I advise you to go through all the settings and teak them to your likings. Remember to fill in the scriptslibrary folder and output paths. The scriptslibrary folder can be found in your storybrew project folder.

3. Click on _Export compositions_, wait till it's finished and then open storybrew.

4. Go to `Settings > Referenced Assemblies > Add assembly file` and then find and select the _Newtonsoft.Json.dll_ file. It should be located inside the scriptslibrary folder, alongside two new files; _AeToOsbParser.cs_ and _AeToOsbSettings.cs_.

5. Now go back to the Effects tab in storybrew and click on _Add effect_. An effect named AeToOsb should be at the top of the list, select it and apply it.

6. The next step is to organize the newly generated layers, which you can find inside the Layers tab.

***

If there's any issues with the plugin or storybrew script then please create an issue at https://github.com/T0chi/AeToOsb/issues, or find me on Discord `-Tochi#7863`.