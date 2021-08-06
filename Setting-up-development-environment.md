## How to setup unity dev environment to create custom assets
This guide assumes you know BepInEx and have a working project for it. If you don't first do [this](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html).
1. Create unity project and add [ThunderKit](https://github.com/PassivePicasso/ThunderKit) to your project. Follow its setup guide, then continue this one. Using Thunderkit is not mandatory, but it creates more stable environment.
2. After installing thunderkit ensure that you are able to add scripts from Assembly-CSharp. For example `UIButton` script
3. If you need to add your scripts in unity, just add your built assembly to unity project with all of its dependecies.
4. Also don't forget to add [unity folder](https://github.com/kremnev8/DSP-Mods/tree/master/Unity) to your project. It contains useful tools and utilities.
