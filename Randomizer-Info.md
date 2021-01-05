Just some general things to know.

### Nebur
If you talk to Nebur at the beginning of the game she has an item for you, currently she will disappear if you enter the ruins which causes the item to be miss-able, so at the moment please talk to her to avoid softlocks until a fix for her leaving is implemented.

### Hiner's Shop 
This shop opens after Fobos opens the gate behind the child statue.

### Mulbruk's Item
Due to the nature of how receiving this item in the base game works this has been changed so that she gives you the item after you have defeated 4 Guardians.

### Giltoriyo's Item
Due to the nature of how receiving this item in the base game works this has been changed so that the funeral event is triggered after you have defeated 6 Guardians. He will still also give you the item that Alsedana would have given you if you never collected it.

### Fobos' Second Item
In the base game Fobos would take a Crystal Skull from you and after some time give you Skull, in the randomizer if you have a Crystal Skull he will just give you the item immediately.

### Freya's Item
She will give her item whether you speak to her in Endless Corridor or in Annwfn after she moves there.

### Brokkr and Eitri
To trigger the dialogue so Frey's Ship folds up and the block is spawned in Gate of the Dead you need to scan the tablet in Kujata's Ankh room..

### Whip/Shield Upgrades
If you get a later upgrade before finding an earlier version then the earlier versions will not appear, this means a chest that would have contained it will be open, a mural will say you have obtained it already and shop will just say sold out.

### Claydoll Suit
If something requires entering lava just having the Claydoll Suit is enough to enter that lava, the suit is also a substitute for Anchor if anything requires it, the Beam attack can be in logic for breaking stuff if needed  and finally  it can be expect to use it in some combat situations.

### Bronze Mirror
Bronze Mirror isn't needed for any logic, to tell where a gate goes you can use the in-game seconds counter. 
- Ajisukitakahikone's room needs to be anywhere from 1 to 15 at a Hraesvelgr gate.
- Takamagahara Shrine needs to be anywhere from 1 to 15 at an unmarked gate.
- Village of Departure  needs to be anywhere from 16 to 30 at an unmarked gate.
- Icefire Treetop  needs to be anywhere from 31 to 45 at an unmarked gate.
- Divine Fortress  needs to be anywhere from 46 to 60(0) at an unmarked gate.

### Research Paper Locations/Requirements
- Annwfn above Grail Tablet - always accessible
- Icefire Treetop right of the middle gate - always accessible
- Immortal Battlefield top left near Bifrost drop - always accessible
- Immortal Battlefield top right near Dad cutscene - always accessible
- Immortal Battlefield Left near fake Ankh Jewel - always accessible
- Immortal Battlefield Pit of Time - always accessible
- Immortal Battlefield Tent 1 - always accessible
- Immortal Battlefield Tent 2 - requires 7 Guardians
- Immortal Battlefield Tent 3 - has started Ragnarok(killed Heimdall)
- Dark Star Lord's Mausoleum near Feather Chest- always accessible

### Research Papers at Murals
- If a mural has Research Papers and you have found some already the scan will just say it has already been collected.

### Sub-Weapon Usage
Sub-Weapons will only be in logic to be used if you can purchase the ammo for them.

### Ankh Jewel Usage
There is logic in place so that you can theoretically use an Ankh Jewel whenever, though there maybe some edge cases that can cause a softlock if this occurs please create an issue [here](https://github.com/Coookie93/LaMulana2Randomizer/issues).

### Dais in Immortal Battlefield
There is a dais at the bottom that opens the way to where the Dinosaur Figure usually is, logically this require Anchor or Claydoll Suit to prevent softlocking.

### Can I enter this field or go there?
If you are playing with randomized Holy Grail and currently don't have the Holy Grail some transitions between fields or movement within a fields can be considered to be one-way without certain items, so be cautious in these occurrences, Annwfn to Immortal Battlefield via the drop, moving past the main entrance to area in Icefire Treetop, entering the Corridor of Blood, dropping down from the top part of Dark Star Lords Mausoleum. For these situations there is logic in place so that you are never expected to go there unless you can get back.