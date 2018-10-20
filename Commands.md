<ul>
<li><a href="#general">General Commands</a></li>
<li><a href="#group">Group Commands</a></li>
<li><a href="#guard">Guard Commands</a></li>
<li><a href="#path">Path Commands</a></li>
<li><a href="#msz">MobSpawnZone Commands</a></li>
<li><a href="#mob">Mob Commands</a></li>
<li><a href="#vg">Villager Commands</a></li>
<li><a href="#trader">Trader Commands</a></li>
<li><a href="#priest">Priest Commands</a></li>
<li><a href="#pet">Pet Commands</a></li>
</ul>

<p id=text>
E.g. /item &#60;name&#62; [level|amount] [tradeable]<br>
means that name is required! level <i>or</i> amount is optional and tradeable is optional true or false.<br>
</p>
<table align=center>
<tr><th><a name="general">General Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/rolecraft</td><td>none</td><td>Shows the plugin version!</td></tr>
<tr id="row"><td>/rolecraft help</td><td>none</td><td>Displays a list of commands that the player is permitted to use!</td></tr>
<tr id="row"><td>/rolecraft reload</td><td>rc.reload</td><td>Reload config and messages file!</td></tr>
<tr id="row"><td>/rolecraft mic</td><td>rc.mic</td><td>Try to install the Mobs & Items Creator!</td></tr>
<tr id="row"><td>/rolecraft backup</td><td>rc.backup</td><td>Create a backup in plugins/rolecraft/Data/Backups!</td></tr>
<tr id="row"><td>/rolecraft class <class-name> [player]</td><td>rc.class</td><td>Change a player's class.</td></tr>
<tr id="row"><td>/rolecraft mobs [page]</td><td>rc.mobs</td><td>List all of your mobs.</td></tr>
<tr id="row"><td>/rolecraft weapons [page]</td><td>rc.weapons</td><td>List all of your weapons.</td></tr>
<tr id="row"><td>/rolecraft armor [page]</td><td>rc.armor</td><td>List all of your armor.</td></tr>
<tr id="row"><td>/level set &#60;player&#62; &#60;level&#62;</td><td>rc.level.set</td><td>Changes the level of a player.</td></tr>
<tr id="row"><td>/level reset &#60;player&#62;</td><td>rc.level.reset</td><td>Sets experience, level and all skills to zero.</td></tr>
<tr id="row"><td>/item &#60;name&#62; [level|amount] [tradeable]</td><td>rc.level.reset</td><td>Gives you the custom item with given level if possible.</td></tr>

<tr><th><a name="group">Group Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/group create</td><td>rc.group.create</td><td>Creates a group.</td></tr>
<tr id="row"><td>/group invite &#60;player&#62;</td><td>rc.group.invite</td><td>Invites this player to your existing group.</td></tr>
<tr id="row"><td>/group join</td><td>rc.group.join</td><td>After you were invited to a group you can join with this command. </td></tr>
<tr id="row"><td>/group leave</td><td>none</td><td>You will leave the group.</td></tr>
<tr id="row"><td>/group leave &#60;player&#62;</td><td>none</td><td>Throws the player out of the group. Only possible if you created the group.</td></tr>

<tr><th><a name="guard">Guard Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/guard create &#60;name&#62;</td><td>rc.guard.create</td><td>Create a guard at your current position.</td></tr>
<tr id="row"><td>/guard remove</td><td>rc.guard.remove</td><td>Remove the closest guard.</td></tr>
<tr id="row"><td>/guard attack &#60attack..&#62;</td><td>rc.guard.attack</td><td>Changes the guard's attacking behaviour.You can set attack to monsters,animals,players,all,none or any combination of these. E.g. /guard attack monsters animals </td></tr>
<tr id="row"><td>/guard path &#60;pathname&#62;</td><td>rc.guard.path</td><td>Assign a path to the closest guard.Type '/guard path remove' to remove it again.</td></tr>
<tr id="row"><td>/guard equip</td><td>rc.guard.equip</td><td>The guard copies your armor and the weapon you bear.<td></tr>

<tr><th><a name="path">Path Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/path create &#60;name&#62; &#60;initdelay&#62; [cpdelay]</td><td>rc.path.create</td><td>Create a path. The guard will wait <i>initdelay</i> seconds until he starts walking the path and the guard will wait <i>cpdelay</i> seconds at each checkpoint before he continues.</td></tr>
<tr id="row"><td>/path set &#60;name&#62; &#60;checkpoint&#62;</td><td>rc.path.set</td><td>Defines a checkpoint at your current positions. <i>checkpoint</i> has to be a number between 1 and 100.</td></tr>

<tr><th><a name="msz">MobSpawnZone (msz) Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/msz create &#60;mob&#62; &#60;radius&#60; &#60;amount&#62;</td><td>rc.msz.create</td><td>Create a mob-spawn-zone at your current position. The msz will spawn <i>amount</i> mobs in the given radius.</td></tr>
<tr id="row"><td>/msz remove</td><td>rc.msz.remove</td><td>Removes the local MSZ. Use /msz info before.</td></tr>
<tr id="row"><td>/msz info</td><td>rc.msz.info</td><td>Shows information about the local MSZ.</td></tr>
<tr id="row"><td>/msz reset</td><td>rc.msz.reset</td><td>Kills all mobs in all spawn-zones.</td></tr>
<tr id="row"><td>/msz next</td><td>rc.msz.next</td><td>Teleports you to the next spawn-zone.</td></tr>

<tr><th><a name="mob">Mob Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/mob edit [name]</td><td>rc.mob.edit</td><td>Creates or edits a mob.</td></tr>
<tr id="row"><td>/mob list</td><td>rc.mob.list</td><td>A list of all your mobs.</td></tr>

<tr><th><a name="vg">Villager Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/vg create &#60;name&#62;</td><td>rc.villager.create</td><td>Create a villager at your position.</td></tr>
<tr id="row"><td>/vg remove </td><td>rc.villager.remove</td><td>Removes the closest villager.</td></tr>
<tr id="row"><td>/vg talk &#60;id&#62; &#60;message&#62; &#60;TEXT|QUESTION|END&#62; &#60;target&#62;</td><td>rc.villager.talk</td><td><a href="Villagers#Conversations">Read about conversations!</a></td></tr>
<tr id="row"><td>/vg deltalk &#60;id&#62;</td><td>rc.villager.talk</td><td>Delete a specific message!</td></tr>
<tr id="row"><td>/vg quest &#60;name&#62;</td><td>rc.villager.quest</td><td>Add a quest to the villager's quests.</td></tr>
<tr id="row"><td>/vg delquest &#60;name&#62;</td><td>rc.villager.quest</td><td>Remove a quest from the villager's quests.</td></tr>
<tr id="row"><td>/vg toggle </td><td>rc.villager.toggle</td><td>Toggle the villager's skin.</td></tr>
<tr id="row"><td>/vg path &#60;name&#62;</td><td>rc.villager.path</td><td>Assign path to the villager. Type '/vg path remove'</code> to remove it again.</td></tr>

<tr><th><a name="trader">Trader Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/trader create &#60;name&#62;</td><td>rc.trader.create</td><td>Create a trader at your position.</td></tr>
<tr id="row"><td>/trader edit</td><td>rc.trader.edit</td><td>Edit trader's shop in a menu.</td></tr>
<tr id="row"><td>/trader add [price]</td><td>rc.trader.recipe</td><td>Add a sell recipe to the trader. See <a href="Villagers#trader">trader tutorial</a> for more information.</td></tr>
<tr id="row"><td>/trader del</td><td>rc.trader.recipe</td><td>Deletes a recipe.</td></tr>

<tr><th><a name="priest">Priest Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/priest create &#60;class&#62;</td><td>rc.priest.create</td><td>Create a priest at your position who offers to change a players class.</td></tr>

<tr><th><a name="pet">Pet Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/pet create &#60;mob&#62; &#60;name&#62;</td><td>rc.pet.create</td><td>Create an egg which can spawn a pet.</td></tr>

<tr><th><a name="quest">Quest Commands</a></th><th>Permission</th><th>Description</th></tr>
<tr id="row"><td>/quest edit &#60;name&#62; [required_quest]</td><td>rc.quest.edit</td><td>Open quest-edit-menu to create and edit quests.</td></tr>
<tr id="row"><td>/quest book</td><td>rc.quest.book</td><td>Get the Book of Quests.</td></tr>
</table>

### User Permissions
* rc.group.*
* rc.quest.book