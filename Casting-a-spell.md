### Requirements for casting

In order to cast a spell, a character needs to have enough mana points (MP) to cast it. Every spell (except Cantrips) has a mana cost depending on its level.

Every character has a fixed mana pool, which regenerates passively outside of combat. Mana Potions can also be used to replenish some or all of a character's mana pool. The rate of regeneration is 1/10th of the max per half-second.

### Different types of casting

Spells can be divided into 2 categories:
- Targets self
- Targets other

Both categories are fairly self-explanatory. The former are spells a character casts on themselves (defensive spells, like a heal), while the latter are spells cast on others (offensive spells, like Fireball).

### Evaluating cast success

Spells cast on self succeed automatically - there are no additional checks involved. However, when spells are cast on an enemy, there is a chance it may not succeed. In order to cast spells on enemies, a character has to make a *Spell Attack* against the target's *Armour Class*. The process is as follows:

```javascript
if (rand(1,20) + player.INT_MODIFIER >= target.getArmourClass())
    // Success - hit
else
    // Failure - miss
```