* **Minecraft (1.18.2):**

The Wither Storm will disappear with only its tractor beams rendering in chunks that aren't yet loaded on the clientside. This is mainly noticed on slower computers

* **Optifine causes some weird issues with the mod (however nothing game breaking), such as:**

The Wither Storm may disappear with only its tractor beams showing for a moment when transitioning from the distant renderer to the default Minecraft entity rendering system. The Wither Storm may disappear when looking at the top half of it. The Wither Storm, without Optifine, would not have this issue but Optifine changes stuff which causes this. You may experience a crash when using shaders when trying to render block clusters. Turning "Block Cluster Colouring" to OFF in the mods client config menu should fix this crash, or you can just disable block cluster rendering entirely. When testing some shaders I've notice the tractor beams aren't as prominent as they would be without them and may be almost entirely invisible. Just something to note when using shaders. The Wither Storm will unload in spawn chunks if "Smooth World" under "Performance" under "Video Settings" is enabled. Make sure to disable this feature!

* **Vivecraft:**

The distant rendered Wither Storm won't be oriented correctly when playing in VR 
 
* **Distant Horizons:**

The distant Wither Storm may be rendered on top of the extra terrain rendered by Distant Horizons  

* **Magnesium Extras:**

Max Entity Distance when enabled will cause the Wither Storm to disappear when beyond certain distances  

* **Lootr (ONLY 1.16.5):**

“Tick in Containers” needs to be disabled in the server config under the “Formidibomb” section for the chests to generate. A proper fix will be investigated in the future.

* **Dynamic Surroundings Resurrected & Immersive FX:**

The sound loops used will stop playing when behind blocks. Disable "Enable Sound Occlusion Calculations" in "sndctrl-client.toml" to fix this issue. Disable "Enable Stereo to Mono Conversion" in "sndctrl-client.toml" to fix the tractor beam loops from playing spacially (directional sound)

* **Lithium Forks (Radium, Canary) 1.18.2+:**

Massive TPS drops occur when using these mods with CWSM. Disable "Inject Custom AI Behavior" (NOTE: disables mobs running away from the WS) in the common config following a world reload, or paste "mixin.ai.nearby_entity_tracking=false" in the "radium.properties" or "canary.properties" file located in your "config" folder to fix this issue.  

_**If you experience any other compatibility issues (besides the ones listed here), please make a bug report!**_