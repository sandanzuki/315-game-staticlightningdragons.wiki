# Project Overview

## Abstract

> “[a] turn-based strategy game.. with some aspects of role-playing”

We envision our game as following the tradition of other turn-based strategy games with some aspects
of role-playing. We have decided on a fantasy-steampunk aesthetic, and therefore, our units will
assume the roles of robe-clad warriors wielding a mixture of industrial, magical, and medieval
weaponry. A development span of eight weeks and a four person team, as well as other limitations,
encourages us to keep things on a smaller scale, meaning that features common in many contemporary
strategy games, such as large numbers of units in play, expansive map environments, and long, drawn
out matches lasting hours at a time will (probably) become scaled down or excluded entirely from the
end product. With that in mind, we do intend for our game to feature a minimum of two players,
customizable units, a small collection of maps to play on, and gameplay time measurably longer than
most small-scale games, particularly those offered on mobile platforms.

## Aesthetic

> “steampunk affords [us] to create a diverse and complex world.. without sacrificing that
> inimitable sense of individualism and impressionable personality”

Strategy games, forgoing those steeped in realism, e.g. Sid Meier’s Civilization games, tend towards
a stark divide between the world aesthetics of science fiction and fantasy. Rarely do these worlds
coincide, opting instead for mutual exclusion. Games with a strong science fiction theme enjoy the
benefits of manipulating the possibilities that near limitless technology provides, which makes for
interestingly diverse units and variable settings both in their look and ability. The inclusion of
such features in more fantasy-based games rely heavily on the supernatural as a means of justifying
the departure from realism, and the result can feel awkward in its need for suspending disbelief on
part of the player. On the other hand, one can argue that fantasy games offer a better sense of
intimacy and individualism due to the fact that their aesthetic often exaggerates an older time from
reality, e.g. the ancient times or the European Middle Ages, resulting in far lesser abstractions
than in science fiction. This attribute lends itself to its popularity among role-playing games, who
place a great emphasis on creating a personal experience between the game and the player; i.e. there
is something to be said about how assuming the role of a sword and magic wielding hero on horseback
gives an impression closer to a familiar reality than, in perhaps the most pessimistic
interpretation, a faceless armoured spaceman equipped from head to toe with futuristic weaponry. So
the question arises, how do we gain the benefits from both the pros of the science fiction and
fantasy aesthetics? For those familiar with video games the answer is obvious; the solution, of
course, already exists as its own genre - steampunk. Because steampunk largely mirrors the
real-world period ranging from the Renaissance to the mid-19th century Industrial Revolution, it
possesses the tension brought about by powerful, emerging technologies colliding with the remains of
the traditional way of life. Much like the historical inspiration it draws from, steampunk sits at a
crossroads between the old and new, the rural and the urban, the fantastical and scientific. Due to
its philosophical tautness and definitive internal conflict centered about timeless binaries,
steampunk affords our team the ability to create a diverse and complex world of science fiction
without sacrificing that inimitable sense of individualism and impressionable personality that only
a fantasy game can provide. We can produce a world of sorcerous heros and villains who at once wield
the sword, bow, and cannon (and gun sword) while fluidly maintaining the player’s willful suspension
of disbelief.

For inspiration, we have mostly looked to the aesthetic of video games like Intelligent System’s
Fire Emblem and Square Enix’s Final Fantasy, whose look creates a fine balance between high fantasy
and elements from steampunk. Additionally, these games depict their characters in a style that
greatly borrows from modern Japanese animation, a style that we also intend to incorporate into our
game and the respective playable characters, units, and environmental backdrop. Though much remains
tentative in terms of specific design and aesthetic decisions, we believe that we have demonstrated
a satisfactory justification of which direction to head in. We need only to narrow down on
particularities.

## Features and Gameplay
> “the grid environment [will] serve as a free-form and modular canvas upon which to shape gameplay
> according to virtually any direction in mind.”

We intend to keep the scale of our game relatively small, which means supporting at least two
players simultaneously, though we will expand this to three and four players provided the necessary
time. In the spirit of Fire Emblem and similar titles such as Advanced Wars, we will base our game
around each player leading a small, five unit battalion into combat against one another on a flat,
two-dimensional grid environment presented from a bird’s-eye perspective.

To incorporate role-playing elements, one particular unit of the five will serve as the leader unit
or character of the troupe, and each player can customize this character’s attributes, including
appearance, ability, and weaponry among other options.** In contrast, the other units will retain
default, preset appearances and abilities and will serve as stock units from which the player can
choose. Though we do not currently have specific characterizations of these stock units, we do plan
to create three primary classifications - a fighter, archer, and mage class, each fulfilling the
traditional roles of melee, ranged, and magic units and offering particular strategic advantages,
whether in terms of maneuverability on the grid space or combative strength. In addition, we will
have a fourth classification that solely functions as healing unit and has no offensive
capabilities, i.e. a healer class. Note that the leader character will also take on one of these
three classifications, albeit with more elite properties. For the core mechanics, we will rely on a
rock-paper-scissor mechanism, which excludes the healer class, such that melee units will have an
advantage over ranged units, who in turn will overpower mage units, who will effectively handle
melee units, thus completing the cycle. Additionally, every unit will have a list of statistics, or
stats, from which to abide by when in play; these items include attack, defense, and health.
Gameplay will largely revolve around unit interaction and unit movement with each unit class having
variable stats in both; i.e. a melee unit will have limited range compared to a ranged unit but will
deliver greater damage. Players will utilize these stats to grow their own strategies in order to
win a match. For more flushed out details regarding gameplay mechanics, please refer to the Outline
of Rules and Mechanics section. A tentative feature regarding units is the inclusion of mounts, e.g.
horses, pegai, wyverns, et al. Though we currently do not plan on supporting mounts for units, they
do offer an appealing strategic dimension in terms of maneuvering units.

The simplicity of the grid environment allows us to precisely assign specific properties to each
tile within the grid, as well as manage the scale of maps with relative ease. We intend to include a
variety of terrain elements such as forests, rivers, roads, and fortifications, which will have
strategic consequences when a unit occupies a certain tile. For example, if a unit occupied a tile
with a forest terrain, the tile will offer protection against ranged attacks, decreasing their
accuracy and therefore chances of hitting their target. By the same token, mountainous terrain will
slow down unit mobility, thus forcing players to think strategically as to how to outmaneuver one
another. We intend to offer a small collection of map environments for the players to select from,
and provided the time, a simple interface for players to quickly create custom maps of their own. On
a further note regarding tentative features, we would also like to expand upon the role that maps
will have in gameplay, specifically having certain maps purposed for a game mode. As of now, we do
not plan on supporting said game modes aside from the default “battle arena” or “deathmatch” mode
which entails that any given number of players in a match simply engage each other in a free-for-all
combat until all the units in play belong to one player. Considering that we currently support only
two players simultaneously, this mode essentially becomes one-versus-one, but the inclusion of up to
four players will make for team battles, traditional king of the hill, defend the castle, a
capture-the-leader mode, and others. We have every intention of the grid environment to serve as a
free-form and modular canvas upon which to shape gameplay according to virtually any direction in
mind.

## Outline of Rules and Mechanics
> “the rules and mechanics currently intended for this game”

These are the rules and mechanics currently intended for this game. The reader may consider these to
be a semi-rigid outline of intentions, subject to change and refactoring after substantive
development and user studies.

#### Operational rules 
> define how players interact with and experience game systems.

* Games are played on a match-by-match basis, without any form of persistence between matches.

* Each match features two players controlling five units each.

* Prior to the the match proper, each player will be prompted to select four units and an enhanced
 “player unit”.

* Each unit must be an instance of exactly one of the following classes:
 * Fighter - focused on directly adjacent attacks with considerable force. 
 * Archer - focused on ranged attacks diagonally or from a two tile distance.
 * Mage - focused on both adjacent and diagonal attacks with increased accuracy.
 * Healer - focused on healing friendly units, unable to cause damage, still receives damage.

* During the match proper, each player (beginning with one randomly selected) will take turns moving
 their whole army by directing the actions of each friendly unit on a variable-sized tile-based
 map.

##### Player Phase

The direction of an individual unit is done is performed in two phases, in the following order:
* Move Phase - the unit may remain stationary or may be moved tile-by-tile up, down, left, or right.
 This may be performed a limited number of times determined by unit class and the terrain being
 traversed. The maximum movement distance for each class are:
 * Fighter - 4 tiles
 * Archer - 6 tiles
 * Mage - 5 tiles
 * Healer - 6 tiles

* Action Phase - the unit may perform an attack action against an enemy unit or optionally end their
 action phase without performing an attack. Requirements for each class’s attack are as follows:
 * Fighter - attacks may only be performed against directly adjacent enemy units (up, down, left,
or right exactly one tile). 
 * Archer - attacks may be performed against diagonally adjacent enemy units or directly adjacent
enemy units at a distance of two tiles.
 * Mage - attacks may be performed against any (directly or diagonally) adjacent enemy units within
a one tile distance.
 * Healer - no attacks may be performed, but heals may be performed with the same reach as mage attacks.

<img src="http://i.imgur.com/Y3yWzRh.png" width="30%" height="30%" />
<img src="http://i.imgur.com/b0AjYj1.png" width="30%" height="30%" />
<img src="http://i.imgur.com/N3gZLPk.png" width="30%" height="30%" />

Important Attack Considerations:
* Each attack may succeed, succeed but provoke a counterattack, or miss entirely.
* Each successful attack will result in a deduction of a unit’s HP.
* When a unit’s HP reaches zero, the unit is removed from play.
* The order in which units are directed within a player’s turn is unimportant, but each unit should
  execute all phases before control is transferred to the next unit.
* When all units on a player’s team have performed all necessary actions, control will be transferred to the
 rival player.
* A strict time limit of 30 seconds is given for each player’s turn, with automatic forfeiture of
 remaining actions should a player exceed their given time limit.
* When all of a player’s units have been removed from play, the match is immediately finished, and the
 player with remaining units is declared the winner.

#### Constitutive rules 
> define how game systems and internals operate, rather than how players interact with the game.

##### Class Stats

* Each class exists with specific, immutable statistics that determine their effectiveness in battle.

 * Fighter - Attack: 29 / Defense: 23
 * Archer - Attack: 26 / Defense: 23
 * Mage - Attack: 28 / Defense: 23
 * Healer - Defense: 23

* Each non-character unit starts each match with 100 health points (HP) whereas each character unit
will start with 120 HP.

##### Attacking

* Upon each attack, a random number (0-99 inclusive) determines how the attack is performed
 * For Fighters and Archers, 0-29 is a miss, 30-49 succeeds but provokes a counterattack, and 50-99
  succeeds without provoking a counterattack.
 * For Mages, 0-9 is a miss, 10-39 succeeds but provokes a counterattack, and 40-99 succeeds
  without provoking a counterattack.

* If the attack succeeds, the following expression is used to determine the damage dealt:
`(friendly_unit.attack_skill - enemy_unit.defense_skill) * (9 - 1d5)`,
where d5 represents a random integer between 1-5 inclusive.

* Each unit class is super-effective against one other unit class. When a unit attacks an enemy that
it is super-effective against, an additional 1d10 damage is inflicted if the attack succeeds. The
combat triangle is as follows:
 * Fighter is super-effective against Archer.
 * Archer is super-effective against Mage.
 * Mage is super-effective against Fighter.
 * Healer is entirely neutral and cannot attack.

* The following expression is used to determine health recovered when a heal action is performed
by a healer upon a friendly unit: `10 + (1d20)`

##### Countering

* Counterattack damage is calculated the same as standard damage, but halved.

* Even if a unit is allowed to counterattack, they must be within attack range.

* Counterattacks, if applicable, are performed automatically without player input.

## User Interface and Experience

The user interface that is presented in the mock-ups below represent how most of the screens will
look throughout the game. The lower dialogue box will function as the primary communicator of
textual conversation to the player and will sport several buttons for the user to respond to cues,
prompts, etc. We also intend to design the dialog box so that it minimizes upon idleness. This
feature will keep our various screens fairly uniform and free up space for player movement,
gameplay, et al.

## Final Thoughts

Overall, we expect our game to sufficiently entertain and provide a rich, complex experience with
high replay value, all the while retaining fairly simple mechanics and ideas that allow anyone to
have an enjoyable experience.	

## Sources / Disclaimer

For lightweight prototyping, we are pulling sprites and map tiles from a variety of sources; most 
notably [Fire Emblem](http://fireemblem.nintendo.com/): Awakening for the sprites of the archer, 
fighter, and mage.