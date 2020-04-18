In *Roll for Reaction*, each and every entity in the world has certain stats associated with it. Of these statistics, there are six values that have the most influence in dictating the abilities of the entity - so-called *Ability Scores*.

Each ability score is a single number, typically between 1 and 30, which indicates a entity's prowess in that area. Based on this value, an ability bonus is calculated which is added to dice rolls the player makes when determining actions relevant to that stat.

Ability score values are calculated using points-based allocation. Each score starts at a base value of 8, and the player may add additional points from a pool as they see fit. This pool will be a randomly generated number between 25-50, and a player can use as many or as few of those points as they wish. 

<!-- Ability score values are calculated based on internally calculated 4d6 dice rolls. For each ability score value, values for rolling 4d6 are generated. The lowest roll is dropped and the sum of the remaining 3 are used as the ability score. -->

The ability bonus for an ability score is calculated as follows: 

`Ability Bonus = floor((Ability Score - 10) / 2)`

#### Constitution
Measuring endurance, this is used in calculating a character's hit points (HP). In addition to the base HP of a character decided by a dice roll, additional HP equal to *Ability Bonus * Level* is given.

#### Dexterity
Measuring agility, this is used when determining who moves first in battle - their *reaction*. Which they roll for, naturally. The ability bonus is added to the dice roll when determining a character's reaction.

<!-- In addition to that, the ability bonus is also added to a character's *Armour Class* (AC) on top of the number they receive from their equipped armour. -->

This is also used for ranged attack rolls.

#### Strength
Measuring physcial power, the ability bonus contributes to the amount of items that can be carried by a character independent of carrying capacity bonuses granted by backpacks.

This is also used for melee attack rolls.

#### Wisdom
Measuring perception and insight, this is used when consuming potions. A character may achieve enhanced benefit from health or mana potions based on their *Wisdom Ability Bonus*.

Total amount healed/restored: `base_amount + (ability_bonus > 0) ? 2 ^ ability_bonus:0`

<!-- identifying weaknesses in enemies. A character may receive advantage on rolls (attack or otherwise) they perform against enemies depending on the result of a Wisdom check.

Wisdom checks are performed by rolling a d20 and adding the *Wisdom Ability Bonus*, then comparing this against the *Defence Class* (DC). If the sum of the roll and the bonus are higher than the DC, then the character in question gains advantage against that enemy. 

*Note: Advantage refers to rolling twice and taking the higher roll* -->

#### Charisma
Measuring force of personality, this is used for bartering with shop owners. Depending on the ability bonus, a character will receive higher or lower prices when shopping for negative and positive ability bonuses, respectively.

Buy Price: `base_price * (1.0 - ability_bonus / 10)`
Sell Price: `base_price * (0.5 + ability_bonus / 10)`

Note: Sell price cannot exceed buy price.

#### Intelligence
Measuring reasoning and memory, this is used to determine the *Mana Points* (MP) available to a character. A character's MP is their *Intelligence Ability Bonus* multiplied by 10, with negative bonuses equating to 0 MP.

This is also used for spellcasting attack rolls.
