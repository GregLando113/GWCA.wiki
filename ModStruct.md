### Below Information supplied by miracle444

# Structure
The following sketch shows the 3 ways i could find of how the game processes the mod structure (bits):
```
|32|31|30|29|28|27|26|25|24|23|22|21|20| 19 | 18 |17|16|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2|   1  |
|-----|-----------------------------|--|----|----|--------------------------|--------------------|------|
| last|         identifier          |nl|show|           arg1                |           arg2            |
|-----|-----------------------------|--|----|----|--------------------------|--------------------|------|
| last|         identifier          |nl|show|                           arg3                            |
|-----|-----------------------------|--|----|----|--------------------------|--------------------|------|
| last|         identifier          |nl|show|arg4|                     arg5                      | arg6 |
|-----|-----------------------------|--|----|----|--------------------------|--------------------|------|
```
last: set for the last element of the mod list (only client internal, being the entry 0xC0000000 i found people labeling "garbage" in this thread :P)
nl: whether the mod is displayed on a new line
show: whether the mod is shown

identifier: the following is a list of all identifiers- and parameter-relations i could find quickly. arg1 translates to {1}, arg2 to {2} and so on...

# Known Identifiers

```
6: Requires Level {1}
7: [String {3}] // prefix
513: Armor -{2} (while attacking)
514: Armor -{2} (while casting)
515: Attack speed -[100-{1}]%
516: casting time -[100-{1}]%
517: Critical hit -{2}%
518: Damage -{2}%
519: Received physical damage -{2} (Chance: {1}%)
520: Received physical damage -{2} (while Enchanted)
521: Received physical damage -{2} (while Hexed)
522: Received physical damage -{2} (while in a Stance)
523: Energy -{2}
524: Energy regeneration -{2}
525: Health -{2}
526: Health regeneration -{2}
527: Armor +{1}
528: Armor +{2}
529: Armor +{2} (vs. [DamageType {1}])
530: Armor +{2} (vs. elemental damage)
531: Armor +{2} (vs. elemental damage)
532: Armor +{2} (vs. [CreatureType {1}])
533: Armor +{2} (vs. physical damage)
534: Armor +{2} (vs. physical damage)
535: Armor +{2} (while attacking)
536: Armor +{2} (while casting)
537: Armor +{2} (while Enchanted)
538: Armor +{2} (while Health is above {1}%)
539: Armor +{2} (while Health is below {1}%)
540: Armor +{2} (while Hexed)
541: Attack speed +{1}%
542: [Attribute {1}] +{2} (Non-stacking)
543: [Attribute {1}] +{2} (Stacking)
544: Halves casting time of spells (Chance: {1}%)
545: Halves casting time of [Attribute {2}] spells (Chance: {1}%)
546: Dmg +{1}
547: Damage +{2}%
548: Dmg +{1}%
549: Damage +{2}% (vs. Hexed foes)
550: Damage +{2}% (while Enchanted)
551: Damage +{2}% (while Health is above {1}%)
552: Damage +{2}% (while Health is below {1}%)
553: Damage +{2}% (while Hexed)
554: Damage +{2}% (while in a Stance)
555: Enchantments last {2}% longer
556: Energy +{1}
557: Energy +{2}
558: Energy recovery +{1}
559: Energy +{2} (while Enchanted)
560: Energy +{2} (while Health is above {1}%)
561: Energy +{2} (while Health is below {1}%)
562: Energy +{2} (while Hexed)
563: Health +{1}
564: Health +{1}
565: Regeneration +{1}
566: Health +{1} (while Enchanted)
567: Health +{1} (while Hexed)
568: Health +{1} (while in a Stance)
569: Halves skill recharge of [Attribute {2}] spells (Chance: {1}%)
570: Halves recharge of spells (Chance: {1}%)
571: Double adrenaline gain (Chance: {2}%)
572: Armor: {1}
573: Armor: {2}-{1} (depends on level)
574: Armor penetration +{2}%
575: Armor penetration +{2}% (Chance: {1}%)
577: [Attribute {1}] +1 ({2}% chance while using skills)
578: Fast Casting +0 (while using [Skill {3}])
580: Holds {1} items
581: Uses remaining: {3}
582: Lengthens [Skill {3}] duration on foes by 33% (Stacking)
583: Reduces [Skill {3}] duration on you by 20% (Stacking)
584: Dmg: {2}-{1}
585: Damage +[100-{1}]% // only shown for {1} > 100
587: [DamageType {1}] // prefix for weapondamage
589: [Dye {1}] // as suffix
593: Energy gain on hit: {2}
594: Life Draining: {1}
595: {4} ? "Inscription: [String {5}]" // only works with some strings : ({6} ? "<item name> of [String {5}]" : "[String {5}] <item name>")
596: Miss chance: {2}%
600: [Description of [Skill {3}]]
601: (none)
602: Fast skill recharge (Chance: {2}%)
603: Attaches to: [ItemType {1}]
606: [ItemHint [{1}+3]] // see ItemHints.txt
607: Improved sale value
608: Highly salvageable
610: Infused
611: [ItemHint [{1}]] // see ItemHints.txt
613: Energy +{1}
615: [ItemHint [{1}+2]] // see ItemHints.txt {param}={2}
619: Received physical damage +{1}
620: Energy +[3*{2}]/+[2*{2}]/+{2} (on chest/leg/other armor)
621: Health +[3*{1}]/+[2*{1}]/+{1} (on chest/leg/other armor)
622: Armor +{1} (while you control 1/3/5 or more minions)
623: Armor +{1} (while you control 1/2/3 or more Spirits)
624: Armor +{1} (Requires {2} Air/Earth/Fire/Water Magic)
625: Armor +{1} (while affected by 1/2/3/4 or more [SkillType {2}])
626: Armor +{1} (while recharging 1/3/5 or more skills)
627: Armor +{1} (while Health is below 80/60/40/20%)
628: Armor +{1} (for each equipped Signet)
629: [DamageType {2}] you receive increased by 3*{1}/2*{1}/{1} (on chest/leg/other armor)
631: Reduces [ConditionType {2}]/[ConditionType {1}] duration on you by 20% (Non-stacking)
632: [ConsumableHint {3}] // see ConsumableHint.txt
633: (Requires {1} [AttributeType {2})
634: Dmg: {1}-{2} // with modifier 633
635: Armor: {2} // with modifier 633
636: Energy {2} // with modifier 633
637: Health {2} // with modifier 633
638: [Description of [Skill {3}]]
639: Received physical damage -{1}
640: Halves casting time on spells of item's attribute (Chance: {1}%)
641: Armor {2} // with modifier 633
642: Halves skill recharge on spells of item's attribute (Chance: {1}%)
643: Item's attribute +1 (Chance: {1}%)
644: Item's atribute +{2} (Stacking)
645: Reduces [ConditionType {2}] duration on you by 20% (Stacking)
646: [DamageType {2}] you receive increased by 3*{1}/2*{1}/{1} (on chest/leg/other armor)
649: Health +{3}
```

# Known Strings
```
29: Icy
130: Ebon
131: Shocking
132: Fiery
133: Icy
134: Ebon
135: Shocking
136: Fiery
137: Icy
138: Ebon
139: Shocking
140: Fiery
141: Icy
142: Ebon
143: Shocking
144: Fiery
145: Defensive
146: Barbed
147: Barbed
148: Crippling
149: Crippling
150: Cruel
151: Cruel
152: Cruel
153: Furious
154: Furious
155: Furious
156: Insightful
157: Hale
158: Poisonous
159: Poisonous
160: Poisonous
161: Heavy
162: Heavy
163: Zealous
164: Zealous
165: Zealous
166: Zealous
167: Vampiric
168: Vampiric
169: Vampiric
170: Vampiric
171: Sundering
172: Sundering
173: Sundering
174: Sundering
197: Defense
198: Defense
199: Warding
200: Warding
201: Warding
202: Warding
203: Warding
204: Defense
205: Shelter
206: Shelter
207: Shelter
208: Shelter
209: Shelter
210: Defense
211: Defense
217: Fortitude
218: Fortitude
219: Fortitude
220: Fortitude
221: Fortitude
222: Enchanting
223: Enchanting
224: Enchanting
225: Enchanting
226: Enchanting
232: Axe Mastery
233: Marksmanship
234: Hammer Mastery
235: Swordsmanship
302: Icy
303: Ebon
304: Fiery
305: Shocking
306: Zealous
307: Vampiric
308: Sundering
309: Barbed
310: Crippling
311: Cruel
312: Poisonous
313: Silencing
314: Furious
321: Defense
322: Warding
323: Shelter
324: Enchanting
325: Fortitude
326: Dagger Mastery
327: Barbed
328: Crippling
329: Silencing
337: Valor
338: Endurance
339: Mastery
340: Devotion
341: Valor
342: Endurance
347: Sentinel's
348: "I have the power!"
349: Aptitude
350: "Let the Memory Live Again"
351: Memory
352: Quickening
353: Fortitude
354: Devotion
355: "Too Much Information"
356: "Guided by Fate"
357: "Strength and Honor"
358: "Vengenance is Mine"
359: "Don't Fear the Reaper"
360: "Dance with Death"
361: "Brawn over Brains"
362: "To the Pain!"
363: Icy
364: Ebon
365: Fiery
366: Shocking
367: Zealous
```

# Known game hints
```
1: Gives your Hero an additional skill point
2: Ice cubes: {param}
3: Double-click to increase the size of a bag from 5 to 10 slots.
4: Double-click to identify another item in your inventory.
5: Double-click to salvage upgrade components and crafting materials (rare or common) from an item.
6: Double-click to salvage common crafting materials from an item.
7: Double-click to turn a "Warm One" into a "Cold One".
8: The Marketplace List has been deprecated. Please travel to Xunlai Market and look for the market button in the party panel. Thank you for testing this feature!
9: Double-click to salvage upgrade components or crafting materials from an item. While using this kit to salvage out upgrade components, the item you are salvaging from willl not break.
11: Shortbow
12: Longbow
13: Flatbow
14: Recurve Bow
15: Hornbow
18: {param} // fails with modifiers not accepting a parameter
19: -{param} // fails with modifiers not accepting a parameter
22: {param} // fails with modifiers not accepting a parameter
25: Appearance
26: Body
27: Campaign
28: Skills
29: Appearance
30: Heaven's Arch (CokePLAY)
31: Ithas Bow (Electronics Boutique)
33: PvP Unlock Coupon
34: Your account is not currently authorized to play Guild Wars. If you wish to continue playing, please click the 'Enter Store' button above and purchase the appropriate Guild Wars campaign.
```

# Known Consumable Hints
### credits to JC123 for compiling a large part of the list

```
0: Double-click to gain 1000 Balthazar faction.
1: Double-click to drink. Excessive alcohol consumption will result in intoxication.
2: Double-click for an armor bonus. This item cannot be used in PvP.
3: Double-click for a Health bonus. This item cannot be used in PvP.
4: Double-click for a Health regeneration bonus. This item cannot be used in PvP.
5: Double-click to open.
6: Double-click to remove all Death Penalty. This item cannot be used in PvP.
7: Double-click to create a snowman.
8: Double-click to use while in town. Eating sweets may give you a Sugar Rush.
9: Double-click to gain a 10%% morale boost. This morale boost does not cause skills to instantly recharge. This item cannot be used in PvP.
10: Double-click to embody the spirit of Halloween. This item cannot be used in PvP.
11: Double-click to embody the spirit of Wintersday. This item cannot be used in PvP.
12: Double-click to give your party a 5%% morale boost. This morale boost does not cause skills to instantly recharge. This item cannot be used in PvP.
13: Double-click to remove 15%% of your Death Penalty. This item cannot be used in PvP.
14: Double-click to use while in an explorable area.
15: Double-click to use while in a town or explorable area.
16: Double-click to learn any elite Assassin skill that is already unlocked on your account while in a town or outpost.
17: Double-click to learn any elite Mesmer skill that is already unlocked on your account while in a town or outpost.
18: Double-click to learn any elite Necromancer skill that is already unlocked on your account while in a town or outpost.
19: Double-click to learn any elite Elementalist skill that is already unlocked on your account while in a town or outpost.
20: Double-click to learn any elite Monk skill that is already unlocked on your account while in a town or outpost.
21: Double-click to learn any elite Warrior skill that is already unlocked on your account while in a town or outpost.
22: Double-click to learn any elite Ranger skill that is already unlocked on your account while in a town or outpost.
23: Double-click to learn any elite Dervish skill that is already unlocked on your account while in a town or outpost.
24: Double-click to learn any elite Ritualist skill that is already unlocked on your account while in a town or outpost.
25: Double-click to learn any elite Paragon skill that is already unlocked on your account while in a town or outpost.
26: Double-click to learn any non-elite Assassin skill that is already unlocked on your account while in a town or outpost.
27: Double-click to learn any non-elite Mesmer skill that is already unlocked on your account while in a town or outpost.
28: Double-click to learn any non-elite Necromancer skill that is already unlocked on your account while in a town or outpost.
29: Double-click to learn any non-elite Elementalist skill that is already unlocked on your account while in a town or outpost.
30: Double-click to learn any non-elite Monk skill that is already unlocked on your account while in a town or outpost.
31: Double-click to learn any non-elite Warrior skill that is already unlocked on your account while in a town or outpost.
32: Double-click to learn any non-elite Ranger skill that is already unlocked on your account while in a town or outpost.
33: Double-click to learn any non-elite Dervish skill that is already unlocked on your account while in a town or outpost.
34: Double-click to learn any non-elite Ritualist skill that is already unlocked on your account while in a town or outpost.
35: Double-click to learn any non-elite Paragon skill that is already unlocked on your account while in a town or outpost.
36: Double-click to use while in town.
37: Double-click to gain 3000 Balthazar faction.
38: Double-click to remove a random amount of DP (5%%-15%%) from your entire party. If 15%% DP is removed, you gain 4 points towards the Lucky title track. This item cannot be used in PvP.
39: Double-click to transform yourself into a Beetle. This item can only be used in a town or outpost.
40: Double-click to transform yourself into a Beetle. This item has unlimited uses, and can only be used in a town or outpost.
41: Double-click to raise all of your attributes by 1 for 5 minutes. This item cannot be used in PvP.
42: Happy 1st birthday!
43: Happy 2nd birthday!
44: Happy 3rd birthday!
45: Double-click to teleport your party to Urgoz’s Warren. This item can only be used in House zu Heltzer and Embark Beach.
46: Double-click to teleport your party to the Underworld. This item can only be used in Temple of the Ages, Zin Ku Corridor, Chantry of Secrets, or Embark Beach.
47: Double-click to teleport your party to the Deep. This item can only be used in Cavalon and Embark Beach.
48: Double-click to teleport your party to the Fissure of Woe. This item can only be used in Temple of the Ages, Zin Ku Corridor, Chantry of Secrets, or Embark Beach.
49: Double-click to grant yourself +100 maximum health, +10 maximum energy, and 25%% increased movement speed for 10 minutes. This item cannot be used in PvP.
50: Koris Deeprunner may be interested in this.
51: A ratty tome filled with strange symbols. Perhaps Master Arcanist Zepp could decipher its secrets.
52: Double-click to reveal important locations in the current dungeon level.
53: Double-click Alkar’s Concoction to do 100 damage to nearby Destroyers.
54: Sorry for throwing the fight, but duty called! XOXO The Great Zehtuka
55: The Marketplace List has been deprecated. Please travel to Xunlai Market and look for the market button in the party panel. Thank you for testing this feature!
56: Double-click to grant your party members 20%% faster movement and attack speeds, and to reduce their skill activation and recharge times by 20%% for the next 30 minutes. This item cannot be used in PvP.
57: Double-click to grant your party members immunity to 50%% of critical hits, +10 armor, +1 Health regeneration, and damage reduction of 5 for the next 30 minutes. This item cannot be used in PvP.
58: Double-click to grant your party members +100 maximum Health, +10 maximum Energy, and +1 to all of their attributes for 30 minutes. This item cannot be used in PvP.
59: Double-click to remove all death penalty from your party. Your entire party then receives a 10%% morale boost. This item cannot be used in PvP.
60: Double-click to remove 15%% of your death penalty. This item cannot be used in PvP.
61: Double-click to resurrect all dead party members within earshot at 25%% Health and zero Energy. Party members resurrected in this manner are restored to life at your location. This item cannot be used in PvP.
62: Double-click to gain a skill point.
63: Double-click to salvage upgrade components or crafting materials from an item. While using this kit to salvage out upgrade components, the item you are salvaging from will not break.
64: AMFSSKJJID QRS REWFD REA FDESASDS RESASDD UYTEVE RSS DSDSOODS DSDAS GUM GUM ASHFSAIVB DSDSAAGUMSD SADASDE SADSE SDSDD DD DSAETH
65: NGUELLY CHUQRS REWFD REA FDESASDS RESASDD SADASD ASD JNYTH RDH JUNKLE HTHS SHGSH TRG SGGSHR T FUG UDUFDU UDYUFW
66: GWAHN MUALEH NILKNARF SNAEB SKASOO ERIMGAUQ DSD SDSADA ABIHCIM TSFD GD SA TOM SA EWQ RERWER ASDT DS TDSD
67: Used to unlock a single monument inside the Hall of Monuments.
68: Double-click to read. Keep this book with you to record your deeds as you complete dungeons.
69: Double-click to read. Keep this book with you to record your deeds as you complete dungeons in Hard Mode.
70: Double-click to read. Keep this book with you to record your deeds as you complete primary quests.
71: Double-click to read. Keep this book with you to record your deeds as you complete primary quests in Hard Mode.
72: Double-click to decipher secret messages.
73: Double-click to open.
74: Double-click to read.
75: Fragile. (Cannot be dropped or traded.)
76: Double-click to give your party a 10%% morale boost. This morale boost does not cause skills to instantly recharge. This item cannot be used in PvP.
77: Double-click to raise all of your attributes by 1 for 10 minutes. This item cannot be used in PvP.
78: Double-click to grant yourself +100 maximum health and +10 maximum energy for 10 minutes. This item cannot be used in PvP.
79: This story has been authorized by the historian Durmand. Take it to Akemi the scribe to choose your reward.
80: This story has been authorized by the historian Durmand. Take it to the Archivist of Whispers to choose your reward.
81: This story has been authorized by the historian Durmand. Take it to Tuomas the scribe to choose your reward.
82: This story has been authorized by the historian Durmand. Take it to Diane the scribe to choose your reward.
83: Double-click to increase your attack speed by 25%%, and to reduce your skill activation time by 15%% for the next 10 minutes. This item cannot be used in PvP.
84: Double-click to embody the spirit of Halloween. This item has unlimited uses, and cannot be used in PvP.
85: Double-click to embody the spirit of Wintersday. This item has unlimited uses, and cannot be used in PvP.
86: Used to open the Zaishen Chest on the Isle of the Nameless.
87: Take this to Arkor Leadfoot in Boreal Station to receive a weapon of your choosing.
88: ..
89: Double-click to activate a 10 minute fireworks display. This item can only be used in a guild hall.
90: Year of the Pig
91: Year of the Rat
92: Year of the Ox
93: Year of the Tiger
94: Year of the Rabbit
95: Year of the Dragon
96: Year of the Snake
97: Year of the Horse
98: Year of the Sheep
99: Year of the Monkey
100: Year of the Rooster
101: Year of the Dog
102: Double-click to activate a 3 minute fireworks display. This item can only be used in towns, outposts, and guild halls.
103: ..
104: <c=#FFFF00>"With you always, he is."
105: <c=#FFFF00>"It’s good to be The Frog."
106: Thanks for everything Gaile!
107: Double-click to transform yourself into an Abyssal. This item can only be used in a town or outpost.
108: Double-click to transform yourself into an Abyssal. This item has unlimited uses, and can only be used in a town or outpost.
109: Double-click to transform yourself into an Asura. This item can only be used in a town or outpost.
110: Double-click to transform yourself into an Asura. This item has unlimited uses, and can only be used in a town or outpost.
111: Double-click to transform yourself into an Awakened Head. This item can only be used in a town or outpost.
112: Double-click to transform yourself into an Awakened Head. This item has unlimited uses, and can only be used in a town or outpost.
113: Double-click to transform yourself into a Spider. This item can only be used in a town or outpost.
114: Double-click to transform yourself into a Spider. This item has unlimited uses, and can only be used in a town or outpost.
115: Double-click to transform yourself into a Charr. This item can only be used in a town or outpost.
116: Double-click to transform yourself into a Charr. This item has unlimited uses, and can only be used in a town or outpost.
117: Double-click to transform yourself into a Golem. This item can only be used in a town or outpost.
118: Double-click to transform yourself into a Golem. This item has unlimited uses, and can only be used in a town or outpost.
119: Double-click to transform yourself into a Hellhound. This item can only be used in a town or outpost.
120: Double-click to transform yourself into a Hellhound. This item has unlimited uses, and can only be used in a town or outpost.
121: Double-click to transform yourself into a Norn. This item can only be used in a town or outpost.
122: Double-click to transform yourself into a Norn. This item has unlimited uses, and can only be used in a town or outpost.
123: Double-click to transform yourself into an Ooze. This item can only be used in a town or outpost.
124: Double-click to transform yourself into an Ooze. This item has unlimited uses, and can only be used in a town or outpost.
125: Double-click to transform yourself into a Rift Warden. This item can only be used in a town or outpost.
126: Double-click to transform yourself into a Rift Warden. This item has unlimited uses, and can only be used in a town or outpost.
127: ..
128: ..
129: Double-click to transform yourself into a Yeti. This item can only be used in a town or outpost.
130: Double-click to transform yourself into a Yeti. This item has unlimited uses, and can only be used in a town or outpost.
131: Double-click to transform yourself into a Snowman. This item can only be used in a town or outpost.
132: Double-click to transform yourself into a Snowman. This item has unlimited uses, and can only be used in a town or outpost.
133: Double-click to read. To run the golem tutorial simulation and receive your mission from Zinn, click the Enter Mission button inside the book. M.O.X. must be in your party and you must be inside an outpost to run the tutorial. If you lose your Golem User Manual, you can acquire a new one from Zinn in his secret underground Lair.
134: Double-click to transform yourself into a Sinister Golem. This item can only be used in a town or outpost.
135: Double-click to transform yourself into a Sinister Golem. This item has unlimited uses, and can only be used in a town or outpost.
136: Double-click to summon a Fire Imp ally of your level that lasts for 60 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item has unlimited uses, cannot be used by level 20 characters, and can only be used in explorable areas.
137: Double-click to summon a Golem ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
138: Double-click to read. Keep this book with you to record your deeds as you complete missions.
139: Double-click to read. Keep this book with you to record your deeds as you complete missions in Hard Mode.
140: Double-click to summon a Devourer ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
141: Double-click to summon a Gaki ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
142: Double-click to summon a Juggernaut ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
143: Double-click to summon a Kveldulf ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
144: Double-click to summon an Oni ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
145: Double-click to summon an Ooze ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
146: Double-click to summon a Raptor ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
147: Double-click to summon a Siege Turtle ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
148: Double-click to transform yourself into a Grentch. This item can only be used in a town or outpost.
149: Double-click to transform yourself into a Grentch. This item has unlimited uses, and can only be used in a town or outpost.
150: Roasted to a golden brown, these look tasty!
151: A beverage that redefines “spiked” eggnog.
152: An ornate, delicate, handcrafted snowflake.
153: Double-click to summon a Grentch ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
154: Double-click to summon a Snowman ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
155: <c=#FFFFFF>"Powered from the inside by one of Zinn’s magical micro golems." -Nicholas
156: <c=#FFFFFF>"The real Yakkington is 6 foot 8, and weighs about a ton." -Nicholas
157: Double-click to transform yourself into a Mursaat. This item can only be used in a town or outpost.
158: Double-click to transform yourself into a Mursaat. This item has unlimited uses, and can only be used in a town or outpost.
159: Double-click to transform yourself into a random form. This item can only be used in a town or outpost.
160: Double-click to transform yourself into a Rabbit. This item can only be used in a town or outpost.
161: Double-click to transform yourself into a Rabbit. This item has unlimited uses, and can only be used in a town or outpost.
162: Double-click to transform yourself into a random form. This item cannot be used in PvP.
163: Double-click to drink. Excessive alcohol consumption will result in intoxication.
164: <c=#FFFFFF>"I trust that you will be able to get to the bottom of this." -Nicholas
165: Double-click to activate a 10 minute fireworks display. This item has unlimited uses, and can only be used in a guild hall.
166: <c=#FFFFFF>"Remember, it’s the thought that counts." -Nicholas Double-click to open.
167: <c=#FFFFFF>"These are a few of my favorite things." -Nicholas Double-click to open.
168: Double-click to summon a Dream Rider ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
169: Double-click to use while in town. Eating sweets may give you a Sugar Rush.
170: Double-click to increase your movement and attack speeds by 25%%, and to reduce your skill activation times by 20%% for the next 20 minutes. This item cannot be used in PvP.
171: Double-click to increase your movement and attack speeds by 15%%, and to reduce your skill activation times by 15%% for the next 10 minutes. This item cannot be used in PvP.
172: Double-click to increase your movement and attack speeds by 33%%, and to reduce your skill activation times by 25%% for the next 30 minutes. This item cannot be used in PvP.
173: <c=#FFFFFF>"Next to my walking stick, this is my second most favorite staff." -Nicholas
174: <c=#FFFFFF>"Tread lightly, and carry a big walking stick." -Nicholas
175: Double-click to summon a Merchant ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
176: Double-click to summon a random ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
177: Double-click to summon a random ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
178: <c=#FFFFFF>"Yakkington had to win a tug of war battle with an Ice Imp for this little treasure!" -Nicholas
179: <c=#FFFFFF>"Necromancer Munne sometimes gives these to me in trade." -Nicholas
180: <c=#FFFFFF>"It’s made with bits of real Deldrimor Steel, so you know it’s good." -Nicholas
181: <c=#FFFFFF>"Emryd of the Zaishen Menagerie may know more about this." -Nicholas
182: Stores both armor and weapons that have been customized to this character, and also any armor or weapons that have yet to be customized.
183: <c=#FFFFFF>"Descended from the infamous rabbit of Ashford." -Nicholas
184: Happy 4th birthday!
185: Happy 5th birthday!
186: Speak with Zehnchu in the Great Temple of Balthazar to learn more about what Copper Zaishen Coins are used for.
187: Speak with Zehnchu in the Great Temple of Balthazar to learn more about what Gold Zaishen Coins are used for.
188: Speak with Zehnchu in the Great Temple of Balthazar to learn more about what Silver Zaishen Coins are used for.
189: Double-click to attempt to capture target Skeleton of Dhuum.
190: The Everlasting Mobstopper is warm and glowing from containing the energy of a Skeleton of Dhuum.
191: Double-click to transform yourself into Pudash. This item has unlimited uses, and cannot be used in PvP.
192: Double-click to transform yourself into Dahlia. This item has unlimited uses, and cannot be used in PvP.
193: Double-click to transform yourself into Disenmaedel. This item has unlimited uses, and cannot be used in PvP.
194: Double-click to transform yourself into Errol Hyl. This item has unlimited uses, and cannot be used in PvP.
195: Double-click to transform yourself into Lulu Xan. This item has unlimited uses, and cannot be used in PvP.
196: Double-click to transform yourself into Tannaros. This item has unlimited uses, and cannot be used in PvP.
197: Double-click to transform yourself into Cassie Santi. This item has unlimited uses, and cannot be used in PvP.
198: Double-click to transform yourself into Redemptor Frohs. This item has unlimited uses, and cannot be used in PvP.
199: Double-click to transform yourself into Julyia. This item has unlimited uses, and cannot be used in PvP.
200: Double-click to transform yourself into Bellicus. This item has unlimited uses, and cannot be used in PvP.
201: Double-click to transform yourself into Dirk Shadowrise. This item has unlimited uses, and cannot be used in PvP.
202: Double-click to transform yourself into Vincent Evan. This item has unlimited uses, and cannot be used in PvP.
203: Double-click to transform yourself into Luzy Fiera. This item has unlimited uses, and cannot be used in PvP.
204: Double-click to transform yourself into Motoko Kai. This item has unlimited uses, and cannot be used in PvP.
205: Double-click to transform yourself into Hinata. This item has unlimited uses, and cannot be used in PvP.
206: Double-click to transform yourself into Kah Xan. This item has unlimited uses, and cannot be used in PvP.
207: Double-click to transform yourself into Narcissia. This item has unlimited uses, and cannot be used in PvP.
208: Double-click to transform yourself into Zen Siert. This item has unlimited uses, and cannot be used in PvP.
209: Double-click to transform yourself into Blenkeh. This item has unlimited uses, and cannot be used in PvP.
210: Double-click to transform yourself into Aurora Allesandra. This item has unlimited uses, and cannot be used in PvP.
211: Double-click to transform yourself into Teena the Raptor. This item has unlimited uses, and cannot be used in PvP.
212: Double-click to transform yourself into Lora Lanaya. This item has unlimited uses, and cannot be used in PvP.
213: Double-click to transform yourself into Adepte. This item has unlimited uses, and cannot be used in PvP.
214: Double-click to transform yourself into Haldibarn Earendul. This item has unlimited uses, and cannot be used in PvP.
215: Double-click to transform yourself into Daky. This item has unlimited uses, and cannot be used in PvP.
216: Double-click to transform yourself into Syn Spellstrike. This item has unlimited uses, and cannot be used in PvP.
217: Double-click to transform yourself into Divinus Tutela. This item has unlimited uses, and cannot be used in PvP.
218: Double-click to transform yourself into Blahks. This item has unlimited uses, and cannot be used in PvP.
219: Double-click to transform yourself into Erick. This item has unlimited uses, and cannot be used in PvP.
220: Double-click to transform yourself into Ghavin. This item has unlimited uses, and cannot be used in PvP.
221: Double-click to transform yourself into Hobba Inaste. This item has unlimited uses, and cannot be used in PvP.
222: Double-click to transform yourself into Bacchi Coi. This item has unlimited uses, and cannot be used in PvP.
223: Double-click to transform yourself into Suzu. This item has unlimited uses, and cannot be used in PvP.
224: Double-click to transform yourself into Rollo Lowlo. This item has unlimited uses, and cannot be used in PvP.
225: Double-click to transform yourself into Fuu Rin. This item has unlimited uses, and cannot be used in PvP.
226: Double-click to transform yourself into Nuno. This item has unlimited uses, and cannot be used in PvP.
227: Double-click to transform yourself into Alsacien. This item has unlimited uses, and cannot be used in PvP.
228: Double-click to transform yourself into Uto Wrotki. This item has unlimited uses, and cannot be used in PvP.
229: Double-click to transform yourself into Khai Kemnebi. This item has unlimited uses, and cannot be used in PvP.
230: Double-click to transform yourself into Cole. This item has unlimited uses, and cannot be used in PvP.
231: Double-click to transform yourself into a random Reindeer. This item has unlimited uses, and can only be used in a town or outpost.
232: Double-click to summon a random Celestial ally of your level that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas.
233: <c=#FFFFFF>Hand crafted by Necromancer Munne.
234: <c=#FFFFFF>Lieutenant Thackeray traded this for the perfect touch. Double-click to open.
235: <c=#FFFFFF>A token reward from Lieutenant Thackeray for giving it a good shot. Double-click to open.
236: Instructions from Confessor Isaiah. These commands will never be executed now, but the document may reveal useful information to the right person.
237: <c=#FFFFFF>Trade to the Shining Blade for other items or double-click to use: Gain +5 armor and +1 Health regeneration for 5 minutes.
238: <c=#FFFFFF>A medal given by the Shining Blade to recognize your heroics. It’s uncommon, so it must be valuable, right? <c=@SkillDull>This item cannot be traded or sold.
239: <c=#FFFFFF>A gift from the Krytan royal coffers. Double-click to open.
240: Double-click to remove 15%% of your Death Penalty. This item cannot be used in PvP.
241: Double-click to drink. Excessive alcohol consumption will result in intoxication.
242: Double-click to use while in town. Eating sweets may give you a Sugar Rush.
243: Double-click to summon 3 Shining Blade allies of your level that last for 30 minutes or until slain in combat. The War Horn and summoning stones can only be activated once every 10 minutes per character, and only one group of allies summoned from these items can be present in an instance at a time. This item can only be used in explorable areas.
244: A special blend created to support Breast Cancer Awareness Month. This item is not sellable or tradable.
245: Happy 6th birthday!
246: Happy 7th birthday!
247: Happy 8th birthday!
248: Happy 9th birthday!
249: Double-click to transform yourself into Koss. This item has unlimited uses.
250: Double-click to transform yourself into Dunkoro. This item has unlimited uses.
251: Double-click to transform yourself into Melonni. This item has unlimited uses.
252: Double-click to transform yourself into Acolyte Jin. This item has unlimited uses.
253: Double-click to transform yourself into Acolyte Sousuke. This item has unlimited uses.
254: Double-click to transform yourself into Tahlkora. This item has unlimited uses.
255: Double-click to transform yourself into Zhed Shadowhoof. This item has unlimited uses.
256: Double-click to transform yourself into Margrid the Sly. This item has unlimited uses.
257: Double-click to transform yourself into the Master of Whispers. This item has unlimited uses.
258: Double-click to transform yourself into Goren. This item has unlimited uses.
259: Double-click to transform yourself into Norgu. This item has unlimited uses.
260: Double-click to transform yourself into Morgahn. This item has unlimited uses.
261: Double-click to transform yourself into Razah. This item has unlimited uses.
262: Double-click to transform yourself into Olias. This item has unlimited uses.
263: Double-click to transform yourself into Zenmai. This item has unlimited uses.
264: Double-click to transform yourself into Ogden Stonehealer. This item has unlimited uses.
265: Double-click to transform yourself into Vekk. This item has unlimited uses.
266: Double-click to transform yourself into Gwen. This item has unlimited uses.
267: Double-click to transform yourself into Xandra. This item has unlimited uses.
268: Double-click to transform yourself into Kahmu. This item has unlimited uses.
269: Double-click to transform yourself into Jora. This item has unlimited uses.
270: Double-click to transform yourself into Pyre Fierceshot. This item has unlimited uses.
271: Double-click to transform yourself into Anton. This item has unlimited uses.
272: Double-click to transform yourself into Hayda. This item has unlimited uses.
273: Double-click to transform yourself into Livia. This item has unlimited uses.
274: Double-click to transform yourself into Keiran Thackeray. This item has unlimited uses.
275: Double-click to transform yourself into Miku. This item has unlimited uses.
276: Double-click to transform yourself into M.O.X. This item has unlimited uses.
277: Double-click to transform yourself into Shiro. This item has unlimited uses.
278: ..
279: Double-click to transform yourself into Prince Rurik. This item has unlimited uses.
280: Double-click to transform yourself into a Margonite. This item has unlimited uses.
281: Double-click to transform yourself into a Destroyer. This item has unlimited uses.
282: Double-click to transform yourself into Queen Salma. This item has unlimited uses.
283: ..
284: Double-click to transform yourself into Mad King Thorn. This item has unlimited uses.
285: Double-click to transform yourself into Kuunavang. This item has unlimited uses.
286: ..
287: ..
288: Double-click to transform yourself into the Guild Lord. This item has unlimited uses.
289: ..
290: ..
291: Double-click to transform yourself into a Knight. This item has unlimited uses.
292: ..
293: ..
294: Double-click to transform yourself into the Avatar of Balthazar. This item has unlimited uses.
295: Double-click to transform yourself into a Priest of Balthazar. This item has unlimited uses.
296: Double-click to transform yourself into the Ghostly Hero. This item has unlimited uses.
297: Double-click to transform yourself into a Champion of Balthazar. This item has unlimited uses.
298: ..
299: Double-click to transform yourself into the Ghostly Priest. This item has unlimited uses.
300: Double-click to transform yourself into a Flame Sentinel. This item has unlimited uses.
301: Awarded for GvG achievements. Double-click to open.
302: Awarded for achievements in Heroes’ Ascent. Double-click to open.
303: Awarded for achievements in Random Arena. Double-click to open.
304: Awarded for achievements in Codex Arena. Double-click to open.
305: Double-click to use while in town. Eating sweets may give you a Sugar Rush. <c=#FFFFFF>You must eat it.
306: Double-click to drink. Excessive alcohol consumption will result in intoxication. <c=#FFFFFF>May or may not contain actual tea.
307: Double-click to use while in town. <c=#FFFFFF>Get the party started!
308: <c=#FFFFFF>A voucher used by the Imperial Guard to obtain weapons and equipment from official suppliers. Exactly what is being requisitioned is hard to make out, but it must be valuable, right? <c=@SkillDull>This item cannot be traded or sold.
309: Double-click to remove 15%% of all party member’s Death Penalty. This item cannot be used in PvP.
310: Double-click to remove all Death Penalty from all party members. This item cannot be used in PvP.
311: Double-click to use while in town. Eating sweets may give you a Sugar Rush.
312: Double-click to summon 3 Tengu allies of your level that last for 30 minutes or until slain in combat. This flare and other summoning objects can only be activated once every 10 minutes per character, and only one group of summoned allies from these items can be present in an instance at a time. This item can only be used in explorable areas.
313: Double-click to summon 3 Imperial Guard allies of your level that last for 30 minutes or until slain in combat. This reinforcement order and other summoning objects can only be activated once every 10 minutes per character, and only one group of summoned allies from these items can be present in an instance at a time. This item can only be used in explorable areas.
314: Double-click to gain a 10%% morale boost. This item cannot be used in PvP.
315: <c=#FFFFFF>Grants the bearer permission to keep pandas at their Imperially certified or Zaishen-administrated menagerie. -Imperial Zoological Warden
316: Contains various items confiscated by the Imperial Guard. Double-click to open.
317: ...
318: Exchange for your choice of Dragon Festival mask.
319: Contains a random selection of festival items. (Bag cannot be worn as a hat.)
320: Exchange for your choice of Halloween accessory.
321: Contains a batch of spine-chilling tonics. (Bag cannot be worn as a hat.)
322: Exchange for your choice of Wintersday accessory. (Token cannot be traded or sold.)
323: Contains a random selection of festive items. (Bag cannot be worn as a hat.)
324: Exchange for your choice of celestial miniature. (Token cannot be traded or sold.)
325: Contains a random selection of festive items. (Bag cannot be deployed as a miniature.)
326: A token found during the Wayfarer's Reverie. Trade it to collectors in town for a reward!
327: A memento of your journey to some of Tyria's famous locations. Fylinn, Sworn To Winds in Embark Beach may be interested to see it. This item cannot be traded or sold.
328: A memento of your journey to some of Cantha's famous locations. Fylinn, Sworn To Winds in Embark Beach may be interested to see it. This item cannot be traded or sold.
329: A memento of your journey to some of Elona's famous locations. Fylinn, Sworn To Winds in Embark Beach may be interested to see it. This item cannot be traded or sold.
330: A memento of your journey to some of Northern Shiverpeaks' famous locations. Fylinn, Sworn To Winds in Embark Beach may be interested to see it. This item cannot be traded or sold.
331: A gift from Fylinn, Sworn to Winds. Double-click to open. This item cannot be traded or sold.
332: Double-click to transform yourself into a random eerie form. This extra festive item can only be used in a town or outpost.
333: Double-click to transform yourself into a Minutely Mad King. This item cannot be used in PvP.
334: Happy birthday, hero! (This voucher good for a present from the Xunlai Gift-Giver in Lion's Arch, Shing Jea Monestary, Kamadan, pre-Searing Ascalon City, or the Great Temple of Balthazar.)
335: Countains a random miniature from the First Birthday series. (Double-click to open.)
336: Countains a random miniature from the Second Birthday series. (Double-click to open.)
337: Countains a random miniature from the Third Birthday series. (Double-click to open.)
338: Countains a random miniature from the Fourth Birthday series. (Double-click to open.)
339: Countains a random miniature from the Fifth Birthday series. (Double-click to open.)
340: Countains a random miniature from the Sixth Birthday series. (Double-click to open.)
341: Countains a random miniature from the Seventh Birthday series. (Double-click to open.)
342: Double-click to transform yourself into a Charr Legionnaire. This item has unlimited uses and can only be used in a town or outpost.
343: Double-click to summon an ally from the mists that lasts for 30 minutes or until slain in combat. Summoning stones can only be activated once every 10 minutes per character, and only one summoned ally from a summoning stone can be present in an instance at a time. This item can only be used in explorable areas. This item costs 1 Skill Point to activate.
344: "You've made an error by facing me. I shall excise you with the swiftest cuts." - Xunlai Archivist Argentum```