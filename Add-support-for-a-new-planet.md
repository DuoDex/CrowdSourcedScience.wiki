This is actually simpler than adding an experiment to CSS in terms of workload. Before you begin be sure to have a text editor with a good search and replace function handy, as this will make the process **MUCH** easier. Once your editor is ready you may add your planet to CSS using these steps:

* Duplicate (copy and paste) one of the existing planet folders and rename it to the planet you wish to add.  
**NOTE**: When choosing the existing planet to copy from choose the one most like the planet you wish to add. For example, whether or not your planet has an atmosphere, or is a gas giant without biomes, will change the experiments and situations that are available.

* Edit the files in your copied folder to contain the following between the curly braces after `%RESULTS`, replacing 'Yourplanet' with your planets name:
```
//YourplanetSrfLanded = Your science report text here.
//YourplanetFlyingLow = Your science report text here.
//YourplanetFlyingHigh = Your science report text here.
//YourplanetInSpaceLow = Your science report text here.
//YourplanetInSpaceHigh = Your science report text here.
```
**NOTE**: If your planet has an ocean biome also add `//YourplanetSrfSplashed = Your science report text here.` here.

* Edit the files you saved to reflect the name of your planet.  
e.g.: `YourplanetSrfLanded -> EelooSrfLanded`

* Commit your edits, push them to your fork on Github, and send a pull request [here](https://github.com/DuoDex/CrowdSourcedScience/pulls).

**Thanks for contributing!**  
After all, Crowd Sourced Science wouldn't exist without the crowd.