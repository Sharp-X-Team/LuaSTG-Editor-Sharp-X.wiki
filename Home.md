# Welcome to the LuaSTG Editor Sharp X wiki!
![Splash image](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGEditorSharp/SplashScreen.png)

***
## Here's a list of changes and additions of nodes compared to the base Sharp Editor!
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/code.png) General tab
***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGEditorSharp.Core/images/16x16/advancedrepeat.png) Advanced tab
***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/variable.png) Data tab
***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/stage.png) Stage tab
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
![Chargeball node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/chargeball.png) **Chargeball node** _(ExPlus exclusive by default)_

Creates a boss chargeball effect (similar as to those debuting in DDC).

`Arguments: Position (x, y), Keep time (number), Contract time (number), Radius (number), Ways (number), Angle (number), Color (RGB), Rotation velocity (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870060150646505502/LuaSTGEditorSharp_IQxe1b5LAk.png)

![Advanced Sentence node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/advancedsentence.png) **Advanced Sentence node** 

A more advanced version of the sentence node.

`Arguments: Image (img), Image position (string), Text (string), Time (number), Scale (number, number), Balloon type (number), Master Char (number), Image X Offset (Px) (number), Image Y Offset (Py) (number), Balloon X Offset (Tx) (number), Balloon Y Offset (Ty), Remain for (x) sentences (tn) (number), Stay (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871440929356124210/LuaSTGEditorSharp_l6sArjOLk0.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/bulletdefine.png) Bullet tab
***

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/laserdefine.png) Laser tab
***

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/objectdefine.png) Object tab
***
![Unit Preserve node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/unitpreserve.png) **Unit Preserve node** 

Preserves an unit even if said unit is set to be killed/deleted (or impede a collision event).

`Arguments: Unit (target/string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870064591210700850/LuaSTGEditorSharp_wmwyCnEaXb.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/properties.png) Control tab
***
![Set Unit Property node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/properties.png) **Set Unit Property node** 

Sets a specific property of an unit.

`Arguments: Unit (target/string), Property (string), Value (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871444303325593600/LuaSTGEditorSharp_yLtl9KENir.png)

![Set Object Rotation node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectrotation.png) **Set Object Rotation node** 

Sets an object's angle.

`Arguments: Unit (target/string), Angle (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871444833791778926/LuaSTGEditorSharp_kXzSmjotHt.png)

![Set Object Autorotation node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectautorotation.png) **Set Object Autorotation node** 

Sets an object's autorotation status (navi).

`Arguments: Unit (target/string), Autorotation (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871445351947730964/LuaSTGEditorSharp_QCVK2Bn7J7.png)

![Set Object Size node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectsize.png) **Set Object Size node** 

Sets an object's image scale.

`Arguments: Unit (target/string), Scale (number, number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871445827296583690/LuaSTGEditorSharp_edBdz51BKs.png)

![Set Object Hitbox Size node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objecthitbox.png) **Set Object Hitbox Size node** 

Sets an object's hitbox values.

`Arguments: Unit (target/string), Size (number, number), Rectangular (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871446320899063808/LuaSTGEditorSharp_JyKAlPNQXF.png)

![Set Object Collision Detection node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectcollision.png) **Set Object Collision Detection node** 

Sets an object's collision detection.

`Arguments: Unit (target/string), Enabled (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871446797346828288/LuaSTGEditorSharp_AtPo5ovhus.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/loadimage.png) Graphics tab
***
![Load Texture node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/loadtexture.png) **Load Texture node** 

Loads a texture from a given path.

`Arguments: Path (path), Resource name (string), Mipmap (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870067342074331236/LuaSTGEditorSharp_dzAjNYSEYw.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/loadbgm.png) Audio tab
***
![Set Pace node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/setpace.png) **Set pace node** _(ExPlus exclusive by default)_

Sets the music pace.

`Arguments: Start time (seconds/number), pace time (seconds/number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870068848773201920/LuaSTGEditorSharp_mJzSoAnHVf.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/render4v.png) Render tab
***

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/patch.png) Project tab
***
## New functionality features
### Custom editor output file naming

You can now choose what name you want to give to your editor output. You can change this in Settings > Compiler.

`Arguments: Name (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870069659918012498/unknown.png)

### Warning when using unsupported nodes

For example, if you are using a node that will only work with ExPlus' THlib while using the -x plugin/DLL, the editor will warn you before letting you place that node. You can change this in Settings > General.

`Arguments: Enable (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871439490491760650/unknown.png)