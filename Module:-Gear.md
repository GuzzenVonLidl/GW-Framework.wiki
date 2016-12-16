### Changing faction
![](http://i1348.photobucket.com/albums/p734/masteofkills/GW%20Wiki/optionMenut_zpsnh5fjjug.gif)

### Creating your own faction
Alright, this needs to be done in multiple steps  

#### Define new faction in options menu  
![](http://i1348.photobucket.com/albums/p734/masteofkills/GW%20Wiki/gear_preInit_zpsfsh2dy5o.png)  
Location Modules\Gear\preInit.sqf
* Line 33 defines the _CASE_ to use
* Line 45 is the display name in options menu

![](http://i1348.photobucket.com/albums/p734/masteofkills/GW%20Wiki/gear_factions_zpshb7vpivb.png)  
Location Modules\Gear\Scripts\factions.sqf
* Create a new case named exactly like the one above
* Create a new file in the _Modules\Gear\Scripts\Classes_ folder, name it however you want  
NOTE: if the file does not exist game will not only fail to load it but will force exit the game

![](http://i1348.photobucket.com/albums/p734/masteofkills/GW%20Wiki/gear_classes_zpsgxst8itg.png)  
Location Modules\Gear\Scripts\Classes\nameOfYourFaction.sqf
* Replace the classnames with what you want and load in game to see the results
  
### Using custom unit loadout for a faction
You should avoid editing Default.sqf as much as possible because every faction is using this, this includes AI units.  
To fix this you need to create a copy of Default.sqf and edit the faction that will be using your custom loadout file.  
![](http://i1348.photobucket.com/albums/p734/masteofkills/GW%20Wiki/gear_loadout_zpsyqkeolbg.png)  
Location Modules\Gear\functions\fnc_handler.sqf
* Make sure the name of the case matches your _loadoutFile in your classname file  
NOTE: if the file does not exist game will not only fail to load it but will force exit the game
* Now create the file and copy the content from the _Modules\Gear\Scripts\default.sqf_ file