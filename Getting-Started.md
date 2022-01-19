### Install
**Before you download this plugin**, you should first make sure to have installed storybrew. Head over to https://github.com/Damnae/storybrew/wiki to get started!

If you have never used After Effects before, then please watch this video which will give you information about the basics: https://www.youtube.com/watch?v=hb2bbfiNBXA

1. Download the latest version of AeToOsb here: https://github.com/T0chi/AeToOsb/releases.

2. (Optional, also see 3.) After the download has finished, drag the contents of the .zip file into `C:\Program Files\Adobe\Adobe After Effects <replace with version>\Support Files\Scripts`, or wherever your After Effects install is located. This way you can access the script from inside After Effects without also being prompted to find the launcher.

3. I haven't implemented the settings file to be saved in Documents or AppData folder yet, so for now you will need to do this manually if you put it inside the After Effects' Scripts folder (otherwise you can save the plugin anywhere else outside of Program Files, and run it in After Effects under `File > Scripts > Run Script file...` and find the _AeToOsbLauncher_).

> Find the _AeToOsb_ folder:

![AeToOsb folder](https://i.imgur.com/cqFKL9J.png)

> Right click it and then go to `Properties > Security`, under the first scrollable box there should be an _Edit_ button. Click on it and then in the bottom scrollable box enable _Full Control_. Make sure to do this for all Groups (select a new group from the box above). Click _Apply_ at the bottom right, then _OK_ and just close the Properties window.

> Again, this is so the plugin is able to overwrite the settings file. No need to do this if you put the script outside of Program Files.

4. Open After Effects and make sure _Allow Scripts to Write Files and Access Network_ is enabled in After Effects preferences. To enable this setting, you should go to `Edit > Preferences > Scripting & Preferences > Allow Scripts to Write Files and Access Network`.

5. Now to run the plugin, you should go to `File > Scripts` and select _AeToOsbLauncher.jsx_.

### Composition setup
Composition size should be exactly `1922` x `1080`. If you have already created one and need to resize it, then use 'Scale Composition.jsx' script located in `File > Scripts > Scale Composition.jsx` to resize it's content as well, and make sure to double check the composition settings `(Ctrl + K)` or `Composition > Composition Settings...`.

### Layers

![AeToOsb folder](https://i.imgur.com/fjqB0QY.png)

You need to put [markers](https://www.youtube.com/watch?v=elSOljmO87I) on some of the layers, so in both storybrew and .osb it will recognize which origin and layer each of the composition layer has. To add a marker you can use the `Numpad *` or add one manually while selecting a layer under `Layer > Markers > Add Marker`. After adding the first marker, you should either double click it after your cursor changes while hovering over it and then type in one of the following Origins or Layers below. The other way is to right click the marker after your cursor changes while hovering over it, and then click on Settings to edit it.

**You only need to put markers on these layers:** Text layers, Image layers, Sequences (more might be added).

> **Origins:** TopLeft, TopCentre, TopRight, CentreLeft, Centre, CentreRight, BottomLeft, BottomCentre, BottomRight.

> **Layers:** Background, Fail, Pass, Foreground, Overlay, Sound.

> **LoopTypes:** LoopOnce, LoopForever.

### Exporting
1. Open storybrew and create a new project.

2. Now, go to After Effects and open the plugin. Since this might be your first time using it, I advise you to go through all the settings and teak them to your likings. Remember to fill in the scriptslibrary folder and output paths. The scriptslibrary folder can be found in your storybrew project folder.

3. Click on _Export compositions_, wait till it's finished and then open storybrew.

4. Go to `Settings > Referenced Assemblies > Add assembly file` and then find and select the _Newtonsoft.Json.dll_ file. It should be located inside the scriptslibrary folder, alongside two new files; _AeToOsbParser.cs_ and _AeToOsbSettings.cs_.

5. Now go back to the Effects tab in storybrew and click on _Add effect_. An effect named AeToOsb should be at the top of the list, select it and apply it. (Optional) you can also apply the _DeleteBackground_ script which will hide the main background in your storyboard in osu!.

6. You will get an error on the AeToOsb effect, but don't worry. All you need to do is click on the gear icon to the right side of the effect name, and a Configurable tab should be opened up. To remove the error, you should replace the first field which is the path to the settings.json file. If you put your sript inside `C:\Program Files\Adobe\Adobe After Effects <replace with version>\Support Files\Scripts` then find the AeToOsb folder and the settings.json file should be located there. Copy the full path and paste it into the field in storybrew (also include _settings.json_ at the end of the path).

7. The next step is to organize the newly generated layers, which you can find inside the Layers tab.

***

If there's any issues with the plugin or storybrew script then please create an issue at https://github.com/T0chi/AeToOsb/issues, or find me on Discord `-Tochi#7863`.