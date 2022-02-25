I could use some more help improving the user experience, so if you are interested in this project:
* then here's a few things that could help you get started.

# Good To Know
* After Effects scripts only supports .JSX or .JSXBIN. (JSXBIN is binary of JSX).
* After Effects as of currently (Feb 2022) uses the painfully old JavaScript engine ES3 which goes back to the 90s.
* You may need polyfills or external libs to make certain methods, functions or syntaxes work.
* This script does NOT work through the ExtendScript Toolkit (ESTK) or when it's inside the ScriptUI Panels folder.

### Important
* Make sure all the documents paths inside of AeToOsbLauncher.jsx, AeToOsb.jsx, easings.jsx and AeToOsb.cs are exactly: `~/Documents/AeToOsb/<file-name-&-extension>` (keep file names & ext. as is, so don't change them to '<file-name-&-extension>'). The documents paths will be renamed to a custom path through the installer.

### Main Files
* AeToOsb Launcher: [AeToOsbLauncher.jsx](https://github.com/T0chi/AeToOsb/blob/main/AeToOsbLauncher.jsx).
* Main AE script: [AeToOsb.jsx](https://github.com/T0chi/AeToOsb/blob/main/AeToOsb/AeToOsb.jsx).
* Effect used in storybrew: [AeToOsb.cs](https://github.com/T0chi/AeToOsb/blob/main/AeToOsb/AeToOsb.cs).
* Settings: [settings.jsx](https://github.com/T0chi/AeToOsb/blob/main/AeToOsb/settings.jsx).

Check the [Todo list](https://github.com/T0chi/AeToOsb/wiki#todo-list) to see what ideally needs to be implemented. Suggestions are welcome.

# Updates & Changes
* Clone this repo to submit your changes or pull incoming changes. For more information check [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).
* If you find any bugs then remember to create an issue at the [Issues](https://github.com/T0chi/AeToOsb/issues) page, so we can keep track of previous bugs.
* I will apply your changes for the next update if they have been approved.

# Resources
These are resources specifically for scripting in After Effects.
* API: [AE Scripting Guide](https://ae-scripting.docsforadobe.dev).
* Scripting Tutorials: [AE Scripting Tutorials](https://www.youtube.com/c/NTProductions/videos).
* Attribute Values: [AE Attribute Values](https://github.com/aenhancers/Types-for-Adobe/blob/master/AfterEffects/18.0/index.d.ts).
* ExtendScript Tools Guide: [AE Javascript Tools Guide](https://extendscript.docsforadobe.dev/index.html).
* Expression Reference: [AE Expression Reference](https://ae-expressions.docsforadobe.dev/index.html).
* Adobe Development Utils for VS Code: [Adobe Development Utils](https://marketplace.visualstudio.com/items?itemName=AlexMunteanu.adobe-dev-utils).

### Debugging
* You can use the [ExtendScript Debugger](https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug) VS Code extension to debug the script, although it only works on older versions of After Effects and may be buggy.