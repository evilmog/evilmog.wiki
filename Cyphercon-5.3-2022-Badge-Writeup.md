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

# IR Communications
The badges communicated over IR, 38 khz, a device called a HackIR running at 4800 8N1 could be purchased from the vending machine in order to hack on the badge.

[HackIR](https://github.com/Wireb/Cyphercon-5_3-2022/tree/master/mplab/Tymkrs_Cyphercon2020_IRhack/Tymkrs_Cyphercon2020_IRhack.X) could be used to interface with the badges. Also the flipper zero's are compatible but they do not work with the Perl or Python tooling.

## Perl Tool
[Badge Perl Tool](https://github.com/Wireb/Cyphercon-5_3-2022/blob/master/perl/Cyphercon_2020_test.pl)


