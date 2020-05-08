By default creatures listed as deprecated on TibiaWiki are not parsed using OT Monster Converter. A creature must appear on the list at [List of Creatures (Ordered)](https://tibia.fandom.com/wiki/List_of_Creatures_(Ordered)) in order to be parsed. This page is a guide to update OT Monster Converter to parse all creatures including those which are deprecated.

1. Make an account on TibiaWiki
1. Copy the source from `https://tibia.fandom.com/wiki/List_of_Creatures_(Ordered)?action=edit`
1. Navigate to your personal profile page `https://tibia.fandom.com/wiki/User:<your-username-here>`
1. Edit your profile, select the sources tab
1. Paste the source into your profile sources tab
1. Remove the all lines which match `| notcategory=Deprecated`. There should be 3 or 4 lines in total.
1. Publish the changes
1. In the file `MonsterFileProcessor.cs` in function `GetWikiMonsters` change the url to `https://tibia.fandom.com/wiki/User:<your-username-here>`
1. Recompile OT Monster Converter

The majority of creatures not included by default are anniversary creatures. For a full list of creatures not parsed by default see [Deprecated Creatures](https://tibia.fandom.com/wiki/Deprecated_Creatures)