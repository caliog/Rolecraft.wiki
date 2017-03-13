Classes play an important role in Rolecraft.  
Each class can be equipped with different spells and a different specialization of the four stats/skills:
* Strength
* Dexterity
* Vitallity
* Intelligence

**Strength** increases the defense and the damage of a player, while **Dexterity** only imrpoves defense and certain spells.  
**Vitallity** improves the health of the player and **Intelligence** is needed to cast powerful spells.

To edit/create a class open *plugins/Rolecraft/Classes/classes.yml*. There you will be able to specify the start-stats of your class. To give a class access to a spell, you will have to define a combination of **x** and **o**'s, which stand for **left-** and **right-**click.  
E.g. `xox: SwordSpell` means the player has to perform a **left-right-left**-click to cast the spell.  

#### Example Class:
    Warrior:
      chat-color: '&3'
      int: 0
      vit: 5
      dex: 5
      str: 10
      spells:
        xxx: Speed
        xoo: ArmorSpell
        xox: SwordSpell

The `chat-color` key, defines the color of the **Warrior** prefix in the inGame chat.