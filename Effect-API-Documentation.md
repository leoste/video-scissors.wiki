## Introduction
To create a new custom effect, clone the repository somewhere and open the solution in Visual Studio. Create a new C# project for your effect and add `video-scissors` as a reference. To make the effect recognizable by Video Scissors you must follow the following steps:
1. Add the EffectInfo attribute
2. Implement the IEffect interface in your main class
After doing these steps the plugin should be able to be loaded into Video Scissors.

## Methods
Events are methods implemented from various interfaces
#### void OnLoad()
This event gets called whenever a plugin fully loads
#### Frame ProcessFrame(Frame originalFrame)
This is called whenever a frame the effect is attached to gets processed. This is used to modify the visual appearance of frames, therefore add effects.
1. **originalFrame**: This is the frame object that gets modified. Use this to get its bitmap and apply changes to it.
#### void OnUnload()
This event gets called whenever an effect gets unloaded (e.g. when the program shuts down or when you uninstall an effect)
## Classes
#### Frame
This class represents every frame object present on the timeline.
## Attributes
#### EffectInfo(string id, string name, int[] version)
This attribute is used to identify your plugin.
1. **id**: The ID of your effect. It is usually your effect's name written in camel case (e.g. `my_effect`)
2. **name**: This is the name of your plugin. This can be whatever you want.
3. **version**: This is the version of your plugin. It is an integer array with a length of 3. It represents the `MAJOR`, `MINOR` and `PATCH` version values of your plugin.
## Interfaces
#### IEffect
Base effect interface. Implements the following methods: `OnLoad()`, `OnUnload()`, `ProcessFrame()`
