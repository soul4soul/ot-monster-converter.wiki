Summons can be parsed out of TibiaWiki information from the abilities section. Listed are several abilities sections of creatures which have summons. In OT Monster Converter the abilities are first converted to lower case. Then split by commas and parsed one at a time.

```
[[melee]] (0-500), [[fire damage|great fireball]] on target (area of effect: [http://img1.wikia.nocookie.net/__cb20080107125550/tibia/en/images/c/c8/hell%27s_core1.gif]) (150-250), [[great energy beam]] ([[life drain]]: 300-480), [[energy damage|energy strike]] (only from close. (210-300), [[mana drain]] (30-120), [[self-healing]] (80-250), [[haste]], [[fire field]], [[paralysis|distance paralyze]], [[summon]]s up to 1 [[fire elemental]].

[[melee]] (0-80) [[poisoned|poison]]s you for 0-8 [[hp]]/turn, [[death hit]] (10-120), [[stalagmite]] (20-120), [[self healing]] (fast, 50-80), [[summon]]s up to 2 [[ghoul]]s or [[ghost]]s or [[mummy|mummies]].

[[melee]] (0-75), [[sudden death]] (0-120), [[mana drain]] (2-170), [[self-healing]], [[envenom]] (10 [[hp]]/turn), [[summon]]s up to 2 [[ghoul]]s.

[[melee]] (0-5), [[fireball]] (0-45), [[heavy magic missile]] (0-45), [[stalagmite]] (0-45), [[death missile (spell)|death missile]] (0-50), [[life drain|distance life drain]] (0-45), [[mana drain|distance mana drain]] (0-35), [[summon]] 0-6 [[skeleton]]s.

[[melee]] (0-100?), [[summon]]s up to 2 [[vampire]]s, [[sudden death]] (0-170), [[fireball]] (0-125), [[stalagmite]] (65-125), [[heavy magic missile]] (93-170), [[mana drain]] (0-155), [[self-healing]], [[haste]].

[[melee]] (0-50), [[life drain|distance life drain]] (0-85), [[mana drain]] (0-40?), [[paralysis]], [[fireball]] (0-80), [[heavy magic missile]] (0-60), [[stalagmite]] (0-70), [[death missile (spell)|death missile]] (0-90), [[summon]]s 0 to 6 [[gazer]]s or [[crypt shambler]]s.

[[melee]]  (0-100; [[poisoned|poisons]] you up to 4 [[hitpoints]]/turn), [[life drain|divine life drain]] (70-185; only from close), [[self-healing]] (fast), [[summon]]s 0-2 [[crypt shambler]]s or [[ghost]]s, [[invisibility]] (for around 3 seconds), [[paralysis]], [[drunkenness]].

[[melee]] (0-100) (poisons you 2 [[hp]]/turn), [[life drain|distance life drain]] (60-120), [[summon creature|summon skeleton]], [[drunkenness|weak drunkenness]], [[self-healing]] (50 hp).

[[melee]] (0-90) (poisons you 2 [[hp]]/turn), [[life drain|distance life drain]] (70-150), [[summon creature|summons]] 0-2 [[ghoul]]s, [[invisible]] for a short time, [[drunkenness]], [[self-healing]] (around 50 hp).

[[melee]](0-65) (poisons you 1 [[hp]]/10 turn), [[life drain|distance life drain]] (20-80), [[summon creature|summons chicken]], [[self healing]] (20-40).
```

Normalizing TibiaWiki summon abilities into the following format makes life easier
```
[[summons]]s up to # [[monster(|plural)?]](, # [[monster(|plural)?]])?
```

These links ideally should list all the creatures which have summons. That is not the case as some creatures for example, the `Faceless Bane`, don't link to the summons page. To get all results but with many false hits is to search `site:https://tibia.fandom.com/wiki/ "Summons"` in your favorite search engine.
```
https://tibia.fandom.com/wiki/Special:WhatLinksHere/Summons?limit=500
https://tibia.fandom.com/wiki/Special:WhatLinksHere/Summon_Creature?limit=500
```