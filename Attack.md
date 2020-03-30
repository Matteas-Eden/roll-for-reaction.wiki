### What's an attack?

During combat, one of the actions that an entity can take is an *Attack*. Attacks are made by one entity to another and involve exactly one *Attacker* and exactly one *Defender*. 

There are three types of attacks:
- Melee Attacks (uses `STR_BONUS`)
- Ranged Attacks (uses `DEX_BONUS`)
- Spell Attacks (uses `INT_BONUS`)

Each of the above attacks follows the same process for calculating whether the attack hits, but use different values in those calculations:

### Does the attack hit?

In order to know whether the *Attacker* is successful in hitting the *Defender*, a comparison is made between an *Attack Roll* made by the *Attacker* and the *Armour Class* of the *Defender*. The attack roll is as follows:

`Attack Roll = d20 + {STR_BONUS | DEX_BONUS | INT_BONUS}`

Different bonuses are used depending on the type of attack, as indicated above. This value is then compared with the *Armour Class* of the *Defender*- if higher, the attack hits and damage is calculated. Otherwise, the attack misses.

### How much damage does it do?

Once an attack has been determine to hit, the damage is then calculated based on what the *Defender* is being hit with. Typically this is a weapon, like a sword or an arrow fired from a bow, but it can also be a spell. In all of those cases, the damage depends on the weapon/spell. All of them have a damage value listed, and this is used when calculating damage dealt.

For example, if an *Attacker* hits a *Defender* with a `Greatsword (1d4 + 1d8)`, then the *Defender* takes `1d4 + 1d8` damage.