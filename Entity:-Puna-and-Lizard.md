![PunaPic](https://github.com/TombEngine/Resources/blob/main/Wad2%20Objects/Pics/punaPic.jpg)

## Description:
Included in TR3, Puna is the boss who posses the Ora dagger, he uses the artefact to obtain the power of lightning and the mutation to create Lizard men. 

When the Puna triggered in the level, he remains immobile until Lara gets close, then he rotates toward her and shot her with lightnings from his throne, eventually, he also invoke Lizard men to harass Lara, while Lizards are in the place, Puna summons a magic shield to stops Lara's bullets. Once he gets defeated, a big magical explossion happens in the place making Puna dissapear.

## Links:
* TEN Repo: https://github.com/TombEngine/Resources/blob/main/Wad2%20Objects/tr3_puna_TEN.wad2

***

## OCB and AI
No OCB or AI objects in use.

### Puna
* HP: 200
* Damage: 350
### Lizard
* HP: 36
* Damage Swipe: 120
* Damage Bite: 100
* Poison power: xx

Lizard has general mobility, and he is able to climb blocks of 2, 3 and 4 clicks. He has 3 attacks:
- Poison Gas:
- Swipe:
- Bite:

***

## Technical
Puna
* Itemflags[0] - flag to indicate if there is an spawned Lizard.
* Itemflags[3] - Attack type
* Itemflags[4] - Timer for the attacks.
* Itemflags[5] - Timer for the death animation before to play the death explosion effect.
* Itemflags[7] - Timer for the death explosion effect.

For Puna spawn a Lizard, this creature must be placed in the same room.

## Conversion Requirements
* Puna can be taken from TR3 games. Puna Temple. Lizard is also available in the level Madubu Gorge.
* For Puna can work properly, he needs two custom objects (available in the wad provided in the download area).
- (290) BOSS_SHIELD
- (291) BOSS_EXPLOSSION_SHOCKWAVE
* Once placed in the level, it's also need to manually activate the sound TR3_Blast_Circle
