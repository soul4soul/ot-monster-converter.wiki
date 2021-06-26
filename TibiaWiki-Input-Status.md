OT Monster Converter is ability to parse the following fields from TibiaWiki Monsters. The quality of this information is limited to the quality of the information on TibiaWiki.

- [x] Name
- [x] Description
- [x] File name
- [x] Experience
- [x] HP
- [ ] Look type information and corpse (N/A information not available on TibiaWiki)
- [x] armor/shielding
- [x] runsat
- [x] summon cost
- [x] convince cost
- [x] illusionable
- [x] pushable
- [x] push objects/push monsters
- [x] sense invis
- [x] paraimmue
- [x] Avoid fire, energy, poison
- [x] Hidden Name (May be flaky due to limited information provided by tibiawiki)
- [x] elemental damages physical, earth, fire, death, energy, holy, ice, bleed/hp, drown
- [x] Loot (works but all items only use item name as a string)
- [x] IsBoss flag
- [x] Sounds
- [ ] Blood type (N/A TibiaWiki doesn't provide this information. Using the primarytype, creature, class, and bestiary an educated guess could be made) [Adding a blood type parameter would be a good project to take on and add to TibiaWiki.  What's nice is that the wiki already talks about the different blood types on this page https://tibia.fandom.com/wiki/Physical_Damage]

- [ ] summons (See [[TibiaWiki-all-possible-summon-statements-to-parse]] for more information about what needs to be done to support this)
- [ ] melee (Works for basic melee attacks without conditions)
- [x] attack stance/range (always default to a range of 4)
- [ ] abilities (limited support for distance (spears etc..) attacks, haste, and healing. Other attacks and defenses are not processed)  (Keep an on eye the usage of [Template:Ability_List](https://tibia.fandom.com/wiki/Template:Ability_List), [Template:Scene](https://tibia.fandom.com/wiki/Template:Scene), and [Template:Ability](https://tibia.fandom.com/wiki/User:Lord_Galarzaa/Template:Ability) as standardize replacements for creature abilities)