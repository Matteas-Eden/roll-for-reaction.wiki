In *Roll for Reaction*, each and every entity in the world has certain stats associated with it. Of these statistics, there are six values that have the most influence in dictating the abilities of the entity - so-called *Ability Scores*.

Each ability score is a single number, typically between 1 and 20, which indicates a entity's prowess in that area. Based on this value, an ability bonus is calculated which is added to dice rolls the player makes when determining actions relevant to that stat.

Ability score values are calculated using points-based allocation. Each score starts at a base value of 8, and the player may add additional points from a pool as they see fit.

<!-- Ability score values are calculated based on internally calculated 4d6 dice rolls. For each ability score value, values for rolling 4d6 are generated. The lowest roll is dropped and the sum of the remaining 3 are used as the ability score. -->

The ability bonus for an ability score is calculated as follows: 

`Ability Bonus = floor((Ability Score - 10) / 2)`

#### Constitution
Measuring endurance, this is used in calculating a character's hit points (HP). 

Total HP: `base_health + (ability_bonus >= 0) ? (level * (5 + ability_bonus)) : (level * 2 - 2)`

#### Dexterity
<!-- Measuring agility, this is used when determining who moves first in battle - their *reaction*. Which they roll for, naturally. The ability bonus is added to the dice roll when determining a character's reaction. -->

Measuring agility, this is used when determining whether a character is hit by a monster's attack. The *Dexterity Ability Bonus* is added to a character's defence that they receive from the armour they wear.

Total Defence: `total_armour_defence + (ability_bonus >= 0) ? (ability_bonus + 1) : 0`

This is also used for ranged attack rolls. So when attacking an enemy with a ranged weapon, the *Strength Ability Bonus* is added to the virtual `d20` roll when calculating the total attack roll.

#### Strength
Measuring physical power, the ability bonus contributes to a character's attacks. When attacking an enemy with a melee weapon, the *Strength Ability Bonus* is added to the virtual `d20` roll when calculating the total attack roll.

#### Wisdom
Measuring perception and insight, this is used when consuming potions. A character may achieve enhanced benefit from health or mana potions based on their *Wisdom Ability Bonus*.

Total amount healed/restored: `base_amount + (ability_bonus > 0) ? 2 ^ ability_bonus:0`

#### Charisma
Measuring force of personality, this is used for bartering with shop owners. Depending on the ability bonus, a character will receive higher or lower prices when shopping for negative and positive ability bonuses, respectively. Prices are calculated based on a range of percentages of the original price. So, for a character with terrible bargaining skills, the most they can sell their items for is 10% of its original price and they will need to buy items at 120% of the original price. Conversely, a character with brilliant bargaining skills can sell and buy items for 60% of the original price.

Buy Price: `base_price * ((ability_bonus + 5) * 0.05 + 0.1)`

Sell Price: `base_price * ((ability_bonus + 5) * -0.06 + 1.2)`

Note: Sell price cannot exceed buy price. If sell price would go below 0, it becomes equal to 5% of `base_price`.

#### Intelligence
Measuring reasoning and memory, this is used to determine the *Mana Points* (MP) available to a character.

Total Mana: `base_mana + (ability_bonus >= 0) ? (level * (ability_bonus + 2) * 5) : (level * 5 - 5)`

This is also used for spellcasting attack rolls. So when attacking an enemy with a magical weapon or spells, the *Intelligence Ability Bonus* is added to the virtual `d20` roll when calculating the total attack roll.
