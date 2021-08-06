## Creating custom machine models
1. Extract or create needed assets(Models, animations, prefabs, etc)
2. Fix extracted prefab so that there is no missing scripts and all meshes and materials are there
3. If you intent to use prefab ingame you also need to properly setup all needed description scripts(Like BuildConditionConfig, SlotConfig, etc). Game uses these scripts to figure out what is what and where. If you are unsure how to set them up, try using [RuntimeUnityEditor](https://github.com/ManlyMarco/RuntimeUnityEditor) and [LDBTool](https://dsp.thunderstore.io/package/xiaoye97/LDBTool/)'s utility to explore Proto definitions.
4. Make sure that animation clip works, by dragging fixed prefab into preview window(It should animate it)
5. Open baker (Window->DSP Tools->Verta Animation Baker) and select prefabs root, enter name and hit bake. You will get MeshDataAsset and .verta file. Both are needed to make this work
6. Make sure you correctly define names and references to two created files in LODModelDesc script
7. Create new Aseet Bundle and add all needed assets to it(You cannot add .verta file, becuse it won't let you). Then build Asset Bundle (Window->DSP Tools->Build AssetBundle)
8. If you need to reference your code in unity and not using ThunderKit to compile plugin DLL, you can import your compiled DLL as you did with Assembly-CSharp.
9. Write code and import everything in. You can see examples of how to do that in this repo

Project view:
