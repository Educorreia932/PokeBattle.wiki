# Header 
When making a PokeBattle program, you must start by naming all of the Pokemon and trainers in the battle. No two Pokemon can have the same name. Use this header:

```
Trainer 1: *trainer*
*pokemon*
*pokemon*
*pokemon*
*pokemon*
*pokemon*
*pokemon*
Trainer 2: *trainer*
*pokemon*
*pokemon*
*pokemon*
*pokemon*
*pokemon*
*pokemon*
 
Battle Start!
Turn 0:
*trainer*: *pokemon* Go!
*trainer*: *pokemon* Go!
```

The Pokemon listed with Turn 0 are the starting Active Pokemon.

'''Footer:'''<br />
At the end of the program, you must include this footer:

 Battle End!
 Winner: *trainer*

Name whichever trainer you want as the winner; it doesn't matter.

# Pokemon 
'''Variables:'''<br />
Each Pokemon stores a single variable. This variable is the Pokemon's HP. Each Pokemon starts the battle/program with 5 HP. There is no maximum or minimum HP. Being at 0 or less HP has no special effect.<br />
<br />
'''Pokemon Count and Names:'''<br />
There are two versions of PokeBattle: Strict and Open.<br />
In Strict PokeBattle, each trainer can only have 6 Pokemon and they must all be existing Pokemon from canon.<br />
In Open PokeBattle, each trainer can have any number of Pokemon and they can have any name.<br />'
In both modes, no Pokemon name is allowed to be used on both teams.<br />
<br />
'''Pokemon and Moves:'''<br />
There are no limits regarding which Pokemon can use which moves.<br />

# Syntax 
All commands must be done in the following format:

 Turn 1:
 *command*
 *command*
 
 Turn 2:
 *command*
 *command*
 
 Turn 3:
 *command*
 *command*
 
 Turn 4:
 *command*
 *command*

Each of the two commands in a turn must be from different trainers. The order may change freely between turns.<br />
A move is from a trainer if:<br />
* It starts with the trainers name, or
* It starts with the trainers active Pokemon.

# Commands/Moves 
'''Nothing:''' (does nothing)<br />
<nowiki>*trainer*</nowiki> tried to run away! You can't run from a trainer battle!<br />
<nowiki>*pokemon*</nowiki> flinches!<br />
<nowiki>*pokemon*</nowiki> uses Splash!<br />
<br />
'''Damage:''' (reduce the HP of the opposing active Pokemon by the level of the move)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
* Level 2: Tackle, Ember, Vine Whip, Water Gun, Thunder Shock, Rock Throw, Confusion, Mach Punch, Wing Attack, Powder Snow.
* Level 4: Body Slam, Flamethrower, Razor Leaf, Hydro Pump, Thunderbolt, Earthquake, Psychic, High Jump Kick, Fly, Ice Beam.
As an additional effect, you can add either of these tags after the command:<br />
* "It's super effective!": the level of the move is doubled.
* "It's not very effective.": the level of the move is halved.
<br />
'''Math Damage:''' (reduce the HP of the opposing Pokemon by the HP of the user)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
Moves: Hyper Beam, Dragon Rage.<br />
<br />
'''OHKO:''' (Set the HP of the opposing Pokemon to zero)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
Moves: Fissure, Guillotine, Sheer Cold.<br />
<br />
'''Heal:''' (increase the HP of the trainer's active Pokemon by the level of the item)<br />
<nowiki>*trainer*</nowiki> uses *item*!<br />
* Level 1: Potion.
* Level 2: Super Potion.
* Level 4: Hyper Potion.
* Level 8: Max Potion.
<br />
'''Leech:''' (increase the users HP by the HP of the opposing Pokemon)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
Moves: Absorb, Leech Life.<br />
<br />
'''Sync:''' (Set the users HP to the HP of the opposing Pokemon)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
Moves: Skill Swap, Heart Swap.<br />
<br />
'''Switch:''' (change the trainer's active Pokemon to the Pokemon named)<br />
<nowiki>*trainer*</nowiki>: That's enough! Go *new_pokemon*!<br />
<br />
'''Status:''' (inflict a status condition if the HP totals are right)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
* Freeze: Blizzard
* Paralyze: Thunder Wave
* Sleep: Sing
Each condition only works if the HP totals are right:<br />
* Freeze requires the two active Pokemon to have matching HP totals.
* Paralyze requires the two active Pokemon to have non-matching HP totals.
* Sleep requires the opposing active Pokemon to have less HP than the Pokemon "using" the move.
If a status condition is inflicted, the next command is skipped.<br />
<br />
'''Jump:''' (jumps code execution to the start of the named turn)<br />
<nowiki>*trainer*</nowiki> thinks about Turn *number*.<br />
<br />
'''Output:''' (outputs the HP of the user to the screen)<br />
<nowiki>*pokemon*</nowiki> uses *move*!<br />
* ASCII: Swords Dance
* Integer: Barrier
The data sent depends on which move was used: 
* ASCII outputs the ASCII character with an encoding value equal to user's HP.
* Integer directly outputs the users HP as a number.
<br />
'''Input:''' (sets the HP of the opposing Pokemon to an input)<br />
<nowiki>*pokemon*</nowiki> uses *move*!
* ASCII: Growl
* Integer: Lear
The data requested depends on which move was used:<br />
* ASCII takes in an ASCII character and uses its encoding value.
* Integer takes in an integer and uses it.