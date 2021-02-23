# Yes, InSlimVML v0.2.0+ is compatibile with _most_ BepInEx Mods
* _Only_ install the files from that mod's **BepInEx** folder: 
DO NOT install the winhttp.dll as InSlim's installed winhttp.dll is what is handling the compatibility between the two as well as the inslimvml.ini config.

* If you are having trouble with a specific mod loading try to add that mod's recommended valheim_data files to the Valheim folder.

* InSlimVML's injection is first checking for the BepInEx folder structure then passing BepInEx all necessary info that it relied on for Doorstop. After that point, BepInEx handles its own plugin loading and InSlimVML handles its own mod loading.

