## Install
**Before you download this plugin**, you should first make sure to have installed storybrew.

Head over to https://github.com/Damnae/storybrew/wiki to get started!

If you have never used After Effects before, then please watch this video which will give you information about the basics:

https://www.youtube.com/watch?v=hb2bbfiNBXA

1. **Download the latest version (recommmended with installer): https://github.com/T0chi/AeToOsb/releases.**

2. After the download has finished run the installer.

3. Open After Effects and make sure _Allow Scripts to Write Files and Access Network_ is enabled in After Effects preferences. To enable this setting, you should go to:
* `Edit > Preferences > Scripting & Preferences > Allow Scripts to Write Files and Access Network`.

4. Now to run the plugin, you should go to `File > Scripts` and select _AeToOsbLauncher.jsx_. If it cannot be found, then restart After Effects to refresh the listing.

## Composition setup
Composition size should be exactly `1922` x `1080`. If you have already created one and need to resize it, then use 'Scale Composition.jsx' script located in `File > Scripts > Scale Composition.jsx` to resize it's content as well, and make sure to double check the composition settings `(Ctrl + K)` or `Composition > Composition Settings...`.

## Layers & Markers

![AeToOsb folder](https://i.imgur.com/fjqB0QY.png)

You need to put [markers](https://www.youtube.com/watch?v=elSOljmO87I) on some of the layers, so in both storybrew and .osb it will recognize which origin and layer each of the composition layer has.

I made it easy for you to put markers on layers with some utilities;
* in AeToOsb go to the utilities tab to find the helpers, documentation can be found [here](https://github.com/T0chi/AeToOsb/wiki#utilities-tab).

### **You only need to put certain markers on these layers:**
Text layers, Image layers, Sequences and Shape layers.

> **Origins (optional):** TopLeft, TopCentre, TopRight, CentreLeft, Centre, CentreRight, BottomLeft, BottomCentre, BottomRight.
> * **Abbr.:** TL, TC, TR, CL, C, CR, BL, BC, BR.
> * If no origin markers are found, value will always be Centre.

> **Layers:** Background, Fail, Pass, Foreground, Overlay, Sound.
> * **Abbr.:** BG, F, P, FG, O, S.
> * If no layering markers are found, value will always be Background.

> **LoopTypes (always on sequences):** LoopOnce, LoopForever.
> * **Abbr.:** LO, LF, 1, 0 (1 is equal to LoopOnce, 0 is equal to LoopForever).
> * If no loop type markers are found, value will always be LoopOnce.

Marker utilities were added in [v1.0.6](https://github.com/T0chi/AeToOsb/releases/tag/v1.0.6).

Marker abbreviations were added in [v0.8.3-beta](https://github.com/T0chi/AeToOsb/releases/tag/v0.8.3-beta).

## Application Path
In some actions AeToOsb may need the location for the After Effects program (when exporting big projects).
* Find `afterEffectApplicationPath` inside the `settings.json` located in your Documents folder
* Add the application path like `"C:\\Program Files\\Adobe\\Adobe After Effects <ae-version>\\Support Files\\AfterFX.exe"`
* Make sure the slashes are exactly like `\\`.

## Keyframes
Hold keyframes cannot be detected on:
* Position if the dimensions are not separated.
* Other properties with spatial values.

## Import osu! bookmarks
Added in [v1.0.7](https://github.com/T0chi/AeToOsb/releases/tag/v1.0.7).

![Import bookmarks](https://i.imgur.com/BFesIj1.png)

![Import bookmarks](https://i.imgur.com/KvFXsjg.gif)

* Click on the 'Import bookmarks' button again to delete added bookmarks.

## Blending Mode
Select any blending mode on a layer to apply Additive.

## Expressions
Convert an expression to keyframes (baking) to be able to export them.

* An expression is applied to a property if the color of the values are red.
* Hold down the `Alt` key while left/right clicking on the Stopwatch icon to enable expressions on a property:

![Apply Expression](https://i.imgur.com/vkuY7AG.gif)

* To disable an expression, repeat the same process as above.
* Expressions and keyframes on a TextLayer's Source Text property will not be exported.
* To use Convert Expression to Keyframes, right click on a property that has an expression then go to `Keyframe Assistant > Convert Expressions to Keyframes`:

![Convert Expression to Keyframes](https://i.imgur.com/3GUdX7P.gif)

* To remove unnecessary keyframes, use the [Smoother effect](https://helpx.adobe.com/after-effects/using/assorted-animation-tools.html#smooth_motion_and_velocity_by_removing_extra_keyframes) `Window > Smoother` or the [Smooth expression](https://www.youtube.com/watch?v=HkkSL2gupRw):

*I usually use these settings:*

![Smoother](https://i.imgur.com/7bBhPja.png)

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