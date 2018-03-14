# Villagers
<div id=text>
To create a villager type <b>/vg create <i>villager_name</i></b>.<br>
To remove a villager, a priest or a trader type <b>/vg remove <i>villager_name</i></b>.<br>
Villagers can give quests to players. To assign one or more quests to a villager type <b>/vg quest <i>quest_name</i></b>.<br>
</div>
<h2><a name="guard">Guards</a></h2>
<div id=text> 
Guards kill monsters if they come to close. To create a guard type <b>/guard <i>guard_name</i></b>.<br>
You can equip the guard by typing <b>/guard equip</b>. The guard will copy your equipment (item in hand and armor).<br>
</div>
<h2><a name="priest">Priests</a></h2>
<div id=text> 
Priest can change a player's class. If you name your priest <i>Warrior</i> by typing <br>
<b>/priest create <i>Warrior</i></b>,<br>
your players will be able to switch their class to <i>Warrior</i> by talking to the priest.<br>
</div>
<h2><a name="trader">Traders</a></h2>
<div id=text> 
Traders can sell or barter items with players in two ways:<br>
1. With a custom "sale" menu (easiest):
Stand close to a trader villager and type <b>/trader edit</b><br>
A menu pops up and you can drag & drop items inside.<br>
To edit their price,
press <b>SHIFT</b> and click an item.<br>
Now you can enter the price of the item in the chat.<br>
Do not forget to save your edits.<br><br>
2.The traditional way:<br>
<b>Sell</b>:
<ol>
<li>Take the item you want to sell in your hand.</li>
<li>Type <b>/trader add <i>price</i></b></li>
</ol>
<br>
<b>Barter</b>:
<ol>
<li>Put the item you want to sell in the third slot.</li>
<li>Put the item you want to have in exchange in the first slot.</li>
<li>If you want more, put it in the second slot.<br></li>
<li>Type only <b>/trader add</b>.</li>
</ol>
<br>
<img src="http://caliog.org/includes/pics/trader1.png"></img><br><br>
<img src="http://caliog.org/includes/pics/trader2.png"></img><br><br>
 </div>
    <a name="conversations"><h1>Conversations</h1></a>
    <div id=text>
      There are four variables you have to fill for each message:<br>
      <ul>
      <li> via command: /trader talk <b>ID</b> "<b>MESSAGE</b>"  <b>TYPE</b> <b>TARGET</b></li>
      <li> via file: '<b>ID</b>':  '<b>MESSAGE</b>#<b>TYPE</b>#<b>TARGET</b>'</li>
      </ul>
      Where <b>MESSAGE</b> is the actual message, which will be sent to players.<br>
      <b>TYPE</b> can be <i>TEXT, QUESTION</i> or <i>END</i>.<br>
      A <i>QUESTION</i> has to be answered to continue the conversation.<br>
      Left click means <b>Yes!</b> and right click means <b>No!</b><br>
      <i>END</i>&nbsp;&nbsp;just clarifies that the conversation is over after this message.<br>
      <b>TARGET</b> is the id of the message which should be sent, if the answer to a question is no!<br>
      If your <b>TYPE</b> is not <i>QUESTION</i> you don't need a <b>TARGET</b>.<br>
      <br>
      E.g. these lines in a quest file:<br>
      
    messages:
      '0': 'Hello my Name is Peter#TEXT'
      '1': 'Do you need some help?#QUESTION#4'
      '2': 'OK, go to the website to find out ...#TEXT'
      '3': 'OK, everything clear?#QUESTION#2'
      '4': 'OK, see you!#END'
<br><br>
      or as command for a Villager: (quotation marks are important)<br>

      /vg talk 0 "Hello my Name is Peter" TEXT
      /vg talk 1 "Do you need some help?" QUESTION 4
      /vg talk 2 "OK, go to the website to find out..." TEXT
      /vg talk 3 "OK, everything clear?" QUESTION 2
      /vg talk 4 "OK, see you!" END
      
Would cause this:<br>  
      </div>
      <img src="http://caliog.org/includes/pics/graphic.png"></img>
      <br><br>