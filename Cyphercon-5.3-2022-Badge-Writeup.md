# Introduction
This years cyphercon badges were like those tomagotchis or pocket pets. You had to feed them or they would die, they needed to go poop, and every badge the communicated with would earn them credits that could be spent at the vending machine.

# Badge Types
* Normal
  * Flamingo
  * This badge had no special powers, it was a normal attendee badge
* Speaker
  * Parrot
  * This badge would make other badges pregnant
  * The bee item from the vending machine was just a speaker badge
* Activate
  * Big button on a box
  * This badge activated the badges
* Founder
  * Llama / Wolf in Llamas Clothing
  * Keeper of the Necrollamacon
  * Revives Dead Badges
  * The necrollamacon from the vending machine was a Founder Badge
  * could not die
* Vendor
  * Coyote
  * Feeds other badges
  * Birdseed from the vending machine was a Vendor Badge
  * could not die (in theory)
* Vending Machine
  * This was a badge
  * also vended things
  * caused a badge status dump
* Outhouse
  * These were also badges
  * emptied poo counter
  * Outhouse from vending machine was also an outhouse badge
* Peacock badge
  * Lifetime / Red Badge

# Post Con Mode
Removing R1 puts the badge into post con mode, ensures badge can't die and also disables IR Comms and state saving, then makes it blink, a lot

# Game Mechanics
1. Badges could communicate with other badges and when they did so they each gained another credit
2. When a badge communicated with more than 50 badges it got `pink eye`
3. Pinkeye could only be cured by the pinkeye cure in the vending machine
4. Once pinkeye was cured you could not get pinkeye again
5. Pinkeye would make you consume food faster and would spread to anybody you connected with
6. a `HackIR` was available in the vending machine to communicate with the badges
7. badges would store who they communicated with, you could not get credits from the same badge twice
8. Speakers could give you an egg
9. The egg could be picked up by the vending machine
10. if you were dead and had the quest activated the egg would turn into a necrollamacon cultist
11. if the quest was completed you could dispense the necrollamacon
12. if you ran out of food you died
13. vendors could give you more food
14. Founders/Llamas could bring you back to life
15. every time you consumed food your poo counter would increase
16. poo could be drained from the outhouse

# IR Communications
The badges communicated over IR, 38 khz, a device called a HackIR running at 4800 8N1 could be purchased from the vending machine in order to hack on the badge.

[HackIR](https://github.com/Wireb/Cyphercon-5_3-2022/tree/master/mplab/Tymkrs_Cyphercon2020_IRhack/Tymkrs_Cyphercon2020_IRhack.X) could be used to interface with the badges. Also the flipper zero's are compatible but they do not work with the Perl or Python tooling.

## Perl Tool
[Badge Perl Tool](https://github.com/Wireb/Cyphercon-5_3-2022/blob/master/perl/Cyphercon_2020_test.pl)

## Badge Status Communications
The overall badge layout looked like this: header + status + type + badgeid + data bytes + checksum

### Header
The badge status communications had the header of `Smash?`

### Status
The badge status bits were:
* Bit 0
  * Con Start
* Bit 1
  * Sick Status

### Badge Type
The badge type could be any of the following:
* 0x00
  * Standard ping give social point
  * Length 0
* 0x01
  * Request dump
  * Length 0
* 0x02
  * Storage Dump
  * Length 132
* 0x03
  * Spend Credits
  * Length 10
  * Crypto Shenanigans
* 0x04
  * Confirm Credits Spent
  * Length 10
  * Crypto Shenanigans
* 0x05
  * Hyr0n
* 0x06
  * set quest
  * length 2
  * Dest Badge ID as payload
* 0x07
  * request food
  * length 3
  * Dest Badge ID, how many food as payload
  * Badge must be awake for this to work
* 0x08
  * confirm food
  * length 1
  * if food >= requested value + 20% limit return requested value
* 0x09
  * clear egg
  * length 4
  * target badge ID as payload
  * payload dest badge id, egg id to clear
* 0x0A
  * go uber
  * length 2
  * dest badge id as payload
* 0x0B
  * complete quest
  * length 2
  * dest badge id as payload
* 0x0C
  * trigger mine animation
* 0xDE
  * reset badge to factory
  * length 4
  * badge id = 0xadbe, data = 0xef29d6a2

### Data payload
The Data payload was variable and could be anywhere from 0 to 132 Bytes in length

### Checksum
See the perl code for the checksum calculation, a cleaner version of the code is coming.
