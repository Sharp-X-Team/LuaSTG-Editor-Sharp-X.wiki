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

(changed the Sampling parameter to the Thunder (bool) parameter in the define bent laser node's on init())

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

`Arguments: Unit (target/string), Collision (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871446797346828288/LuaSTGEditorSharp_AtPo5ovhus.png)

![Set Object Border Autodeletion node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectbound.png) **Set Object Border Autodeletion node** 

Sets an object's bound.

`Arguments: Unit (target/string), Bound (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871447804445343795/LuaSTGEditorSharp_mj2wYsgQgu.png)

![Set Object Border Shuttle node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectshuttle.png) **Set Object Border Shuttle node** 

Sets an object's shuttle behavior (makes it teleport to the other side of the screen once it crosses the border).

`Arguments: Shuttle times (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871448328511049758/LuaSTGEditorSharp_yQocA2mCUg.png)

![Set Object Border Rebounce node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectrebounce.png) **Set Object Border Rebounce node** 

Sets an object's rebounce behavior (makes it bounce off the screen edges).

`Arguments: Rebounce times (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871450519795826708/LuaSTGEditorSharp_JIr3Qt1o0G.png)

![Set Object XY Velocity](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectxyvel.png) **Set Object XY Velocity node** 

Sets an object's X and Y velocity.

`Arguments: Unit (target/string), Speed (number, number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871448996131004446/LuaSTGEditorSharp_FIEyXUqhZO.png)

![Set Object XY Acceleration](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectavel.png) **Set Object XY Acceleration node** 

Sets an object's X and Y acceleration.

`Arguments: Unit (target/string), Speed (number, number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871449261294899230/LuaSTGEditorSharp_W5Njpskjgk.png)

![Set Object Omiga](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectomiga.png) **Set Object Omiga node** 

Sets an object's omiga.

`Arguments: Unit (target/string), Speed (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871449592263213066/LuaSTGEditorSharp_YQrIJ8TTkQ.png)

![Set Object Group](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectgroup.png) **Set Object Group node** 

Sets an object's group.

`Arguments: Unit (target/string), Group (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871450000452903022/LuaSTGEditorSharp_7TbAkwrvhH.png)

![Set Object Layer](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectlayer.png) **Set Object Layer node** 

Sets an object's layer.

`Arguments: Unit (target/string), Layer (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871450227213742170/LuaSTGEditorSharp_wgUWvfZBrW.png)

![Set Object Visibility](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/objectvisibility.png) **Set Object Visibility node** 

Sets an object's hide status.

`Arguments: Unit (target/string), Hide (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871450843445075978/LuaSTGEditorSharp_Gn734VXXSx.png)

***
### ![](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/16x16/loadimage.png) Graphics tab
***
![Load Texture node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/loadtexture.png) **Load Texture node** 

Loads a texture from a given path.

`Arguments: Path (path), Resource name (string), Mipmap (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/870067342074331236/LuaSTGEditorSharp_dzAjNYSEYw.png)

![Load Font node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/loadfont.png) **Load Font node** 

Loads a font from a given path. _(Requires a font image with the same name as the one required inside the .fnt)_ _(It is not affected by the Archive node, it'll automatically create a "font/" folder inside the mod file)_

`Arguments: Path (path), Resource name (string), Mipmap (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871451454748123156/LuaSTGEditorSharp_Y3XhwecyaC.png)

![Load Font Image node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/loadfontimage.png) **Load Font Image node** 

Loads a font image from a given path. _(It is not affected by the Archive node, it'll automatically create a "font/" folder inside the mod file)_

`Arguments: Path (path), Resource name (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871452444389937213/LuaSTGEditorSharp_yMt2Ko0qxV.png)

![Load TTF node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/loadttf.png) **Load TTF node** 

Loads a TTF/OTF/etc file from a given path. _(It is not affected by the Archive node, it'll automatically create a "font/" folder inside the mod file)_

`Arguments: Path (path), Resource name (string), Width/Height (number, number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871453037435191326/LuaSTGEditorSharp_JpLeFLrnzS.png)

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

![Set View Mode node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/setviewmode.png) **Set View Mode node**

Sets the view mode (ui/world/3d).

`Arguments: View mode (string)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871454653529858118/LuaSTGEditorSharp_kSkl5hmhAP.png)

![Render Text node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/rendertext.png) **Render Text node**

Renders text (using .fnt).

`Arguments: Font name (string), Text (string), Position (x, y), Scale (number), Align (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871455406097055754/LuaSTGEditorSharp_aj27Nm86iG.png)

![Render TTF node](https://raw.githubusercontent.com/zinoLath/LuaSTG-Editor-Sharp-X/main/LuaSTGNode.Legacy/images/renderttf.png) **Render TTF node**

Renders TTF text.

`Arguments: Font name (string), Text (string), Left (number), Right (number), Bottom (number), Top (number), Format (???), Color (ARGB), Scale (number)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871455941336375306/LuaSTGEditorSharp_IwdXri2IvI.png)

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

`Arguments: Ignore (bool)`

![Usage example](https://cdn.discordapp.com/attachments/828242818291335209/871439490491760650/unknown.png)

### New help window (work in progress)

![Help window about tab](https://cdn.discordapp.com/attachments/828242818291335209/871459457501102110/LuaSTGEditorSharp_Uvjs3joJy8.png)
![Help window general tab, folder tab](https://cdn.discordapp.com/attachments/828242818291335209/871459850838749214/LuaSTGEditorSharp_isnigiEIhO.png)

### Expanded bullet type menu

![Bullet type menu](https://cdn.discordapp.com/attachments/828242818291335209/871460431175245904/LuaSTGEditorSharp_HybcSelMPQ.png)

### New input menus

* Align input

![Align input menu](https://cdn.discordapp.com/attachments/828242818291335209/871460774160269352/LuaSTGEditorSharp_qedC5M1OfQ.png)

* Balloon type input

![Balloon type input menu](https://cdn.discordapp.com/attachments/828242818291335209/871461141581287454/LuaSTGEditorSharp_1MXnCRgMNU.png)

* Font type input

![Font type input menu](https://cdn.discordapp.com/attachments/828242818291335209/871461588262076416/LuaSTGEditorSharp_tNjg8MW1CW.png)

* TTF type input

![TTF type input menu](https://cdn.discordapp.com/attachments/828242818291335209/871462140618342410/LuaSTGEditorSharp_eeeJvBxgSj.png)
