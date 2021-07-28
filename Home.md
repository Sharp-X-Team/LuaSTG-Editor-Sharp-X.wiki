# Welcome to the LuaSTG Editor Sharp X wiki!
![Splash image](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGEditorSharp/SplashScreen.png)

***
## Here's a list of changes and additions compared to the base Sharp Editor!
### General tab
***
### Advanced tab
***
### Data tab
***
### Stage tab
***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/task.png) Task tab
***
![Signal node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/signal.png) **Signal node** _(ExPlus exclusive by default)_

Sets a key value to whatever value or state you desire.

`Arguments: Signal name (string), Signal value (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870053197371277382/LuaSTGEditorSharp_Gc3iFd2F7R.png)
---------------------------
![Wait for Signal node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/taskwaitfor.png) **Wait for Signal node** _(ExPlus exclusive by default)_

Waits for a key value (signal) to be a specific value to then proceed the operations following/below it. _(Requires a task ancestor)_

`Arguments: Signal name (string), Signal value (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870054735447744522/LuaSTGEditorSharp_JprIx58DSu.png)
---------------------------
![Set FPS node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/setfps.png) **Set FPS node** 

Sets the game's framerate to a specific value.

`Arguments: Frames (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870055853531742258/LuaSTGEditorSharp_azBD6Z2nlj.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/enemysimple.png) Enemy tab
***
![Enemy charge node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/pactrometer.png) **Enemy charge node** 

Creates an enemy charge effect.

`Arguments: Position (x, y), Radius (number), Color (RGB), Time (number), Mode (number), Mute (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870058978149802034/LuaSTGEditorSharp_VFCTJdHHcV.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/bossdefine.png) Boss tab
***
![Chargeball node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/chargeball.png) **Chargeball node** 

Creates a boss chargeball effect (similar as to those debuting in DDC).

`Arguments: Position (x, y), Keep time (number), Contract time (number), Radius (number), Ways (number), Angle (number), Color (RGB), Rotation velocity (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870060150646505502/LuaSTGEditorSharp_IQxe1b5LAk.png)