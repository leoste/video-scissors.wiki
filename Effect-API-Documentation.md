## Introduction
To create a new custom effect, clone the repository somehwere and open the solution in Visual Studio. Create a new C# project for your effect and reference video-scissors. To make the effect recognizable by Video Scissors you must follow the following steps:
1. Add the EffectInfo attribute
2. Implement the IEffect interface in your main class
After doing these steps the plugin should be able to be loaded into Video Scissors.

## Events
### OnLoad()
This event gets called whenever the plugin gets fully loaded
## Classes
## Attributes
