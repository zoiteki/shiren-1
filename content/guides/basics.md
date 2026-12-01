---
title: "Basics"
metaTitle: "Basics - Shiren 1 Wiki"
metaDescription: "Basic Guides & Information for Shiren the Wanderer"
---

## Controls

![Super Famicom Controller](../images/other/sfc_controller.png)

- D-Pad: Movement
- A: Attack
- B: Run, Trade Places with NPC
- Y: Turn w/o moving, (sorts inventory while in menu)
- X: Menu
- L: Fire equipped Arrows
- R: Force diagonal movement
- Select: Show Map

## UI

![Shiren the Wanderer Screenshot](../images/screenshots/stats.png)

- F: The Floor you are on
- Lv: Shiren's Level
- HP: Hit Points
- G: Gitan: currency
- Tools: Shiren's Inventory
- Map: Toggles the Map Overlay
- Floor: Shows the item or trap underneath Shiren
- Quit: Suspend the Game (on next load it will bring you back to the exact spot)
- Top Floor: The furthest you've gotten on this save file
- Satiation: Satiation is hunger/fullness. If your Satiation reaches 0% you stop regenerating HP and
  start taking damage per turn
- Sword Str.: The power of Shiren's Sword
- Strength: Shiren's Current / Max Strength
- Shield Str.: The power of Shiren's Shield
- EXP: Experience Points

Shiren's Level, Current Strength, and Sword Strength determines his damage, and his Shield Strength
determines the damage he receives from Monsters.

## [Items](../items/)

Shiren does not have any innate abilities, he can move, attack, and use [items](../items/). Other than
equipment, all items have limited usage - Shiren is a game about managing your items!

Items may be found in the dungeon - laying on the ground, dropped from monsters, and from Shops.

### [Staves](../items/staves/)

When swung, a staff fires a projectile in a straight line. When it hits a monster it produces an effect
corresponding to the wand. The projectile always hits, and its range is infinite as long as there is
no wall or character.

Staves have limited charges. A staff with zero charges produces no effect when swung. When thrown, if
the staff strikes a target, it produces an effect as if it were swung and the staff breaks. This can
be done regardless how many charges are currently on the staff.

### [Herb / Seeds](../items/herbs/)

When Shiren consumes an item, it affects Shiren; when thrown at a monster, it affects the monster.
The effects can vary from positive HP and Strength restoration to negative status-altering
causing confusion, berserk or level-down. One exception is the Revival Herb, which is not consumed
but is used automatically when you die while one is in your inventory.

Additionally, all consumed herbs & seeds restore 5% satiation, which is quite a lot.

### [Scrolls](../items/scrolls/)

When read, these consumable items produce a magic effect and disappear. Many produce an area-of-effect
such as room-wide damage, or confusion. Some are disadvantageous, and these are more frequent in Fei's
Final Problem.

There are two types of scrolls - general scrolls that take immediate effect when read, and targeted
item scrolls that allow you to cast it onto a chosen item such as Identify Scroll or Bigpot Scroll.

Exceptions to scrolls are [Blank Scrolls](../guides/blank-scroll-guide.md) - which first must be scribed,
Genocide Scroll when is thrown at a target and not read, and Haven Scroll which is placed onto the ground.

This version of the game does not have Wet Scrolls.

### [Pot](../items/pots/)

Pots are containers that hold other items (pots cannot contain other pots). A pot can hold multiple
items, up to it's capacity. With the exception of the Holding Pot - once an item is placed into the
pot it cannot be easily retrieved.

You can retrieve items from non-Holding Pots by throwing them, which will break them and spill their
contents across the ground, or using a Withdraw Scroll, which will keep the pot intact while still spilling
its contents onto the ground. An Unbreakable Pot and its contents will disappear when thrown.

An exception to Pots are "Push Pots" and the Hiding Pot. Instead of putting an item into these types
of pots, instead an effect will occur when Shiren uses it. Push Pots can be identified by the command
being labeled "Push", while a Hiding Pot's effect occurs when you attempt to place an item inside of
it.

### Equipment

Straightforward: [Swords](../items/weapons) increase Attack. [Shields](../items/shields) increase Defense.
[Bracers](../items/bracers) give a passive effect. [Arrows](../items/arrows) can be equipped, then fired
with the L button or from the menu regardless if they have been equipped. You can only have one of each
equipped.

#### Weapon & Shield Modifiers

Weapons and Shields can be upgraded and degraded. Modifiers can exist on equipment when you pick it
up or find it in a shop. The probability of finding modifiers on equipment are as followed:

- ±0 = 11/16 (68.75%)
- +1 = 2/16 (12.5%)
- +2 = 1/16 (6.25%)
- +3 = 1/16 (6.25%)
- -1 = 1/16 (6.25%)

One-eye Killer & Drain Buster will not drop with modifiers ever. Thus they are always safe to equip
because they will never be cursed.

## [Monsters](../system/monsters/)

Inside dungeons exist Monsters which are aggressive towards Shiren. Each monster has it's own stats,
abilities, and behaviors. Some monsters will are asleep, and others have irrational movement patterns.
Some monsters only use physical attacks while others have special abilities. These special abilities
can range from annoying (stealing Shiren's Gitan) to extremely dangerous (Casting Spells to put Shiren
to Sleep, inflicting Hypnosis)

### Monster Weakness

One property of for monsters is their Type, which can determine what weapons and other attacks are
effective against them. A monster may have one or more type, or none at all.

<table class="monsterWeaknessTable">
  <tr>
    <th>Type</th>
    <th>Monsters</th>
    <th>Effective Weapon</th>
  </tr>
  <tr>
    <td>Ghost</td>
    <td>
      <a href="../system/monsters/#pumkorepkin">Pumpkorepkin</a>,
      <a href="../system/monsters/#minion-of-death">Minion of Death</a>,
      <a href="../system/monsters/#ether-devil">Ether Devil</a>,
      <a href="../system/monsters/#wood-armor">Wood Armor</a>,
      <a href="../system/monsters/#monster-radish">Monster Radish</a>,
      <a href="../system/monsters/#ghost-musha">Ghost Musha</a>
    </td>
    <td>Exorcist Sickle</td>
  </tr>
  <tr>
    <td>Drain</td>
    <td>
      <a href="../system/monsters/wriggling-honey">Wriggling Honey</a>,
      <a href="../system/monsters/spinning-polygon">Spinning Polygon</a>,
      <a href="../system/monsters/absorber-larva">Absorber Larva</a>
    </td>
    <td>Drain Buster</td>
  </tr>
  <tr>
    <td>One-Eyed</td>
    <td>
      <a href="../system/monsters/gaze">Gaze</a>,
      <a href="../system/monsters/iron-head">Iron Head</a>,
      <a href="../system/monsters/absorber-larva">Absorber Larva</a>,
      <a href="../system/monsters/peetan">Peetan</a>
    </td>
    <td>One-eye Killer</td>
  </tr>
  <tr>
    <td>Dragon</td>
    <td>
      <a href="../system/monsters/dragon">Dragon</a>,
      <a href="../system/monsters/impasse-dragon">Impasse Dragon</a>
    </td>
    <td>Dragon Killer</td>
  </tr>
</table>

In addition to the above, the following items have different properties when thrown at certain monsters

- Herbs and Otogiri-so deal damage to Ghost types in the amount they heal for.
- Antidote Herb deals 50 damage to the Absorber Larva monster family
- Rice Ball instantly kill Monster Nigiri Beast monster family

## [Traps](../system/traps/)

Inside dungeons exist hidden traps. When Shiren steps on a trap, the trap is revealed and activates;
triggering various effects. While traps are somewhat unavoidable, there are ways to reveal them or
intuit their location. Vision Herb will reveal all traps for the current floor. A "Practice Swing"
(attacking an empty tile) will reveal a trap if there is one on that tile. Traps cannot exist on the
same tile as an Item or the Stairs.
