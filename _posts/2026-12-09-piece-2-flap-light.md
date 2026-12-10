---
layout: post
title: "Piece 2: Flap Light"
subtitle: A flap that lights up when you fold it down
author: Gianluca Bocanegra
---

This is my second piece for the Glow Kit I'm doing for my final project. It is a felt flap with two LEDs one red and one yellow. When I fold the flap the lights turn on. When I open it again they turn off. There is no button in this one and no Arduino neither, just a coin cell battery at the back. 

**Why I made it:** Let's say you are walking at night with a bag that has a flap on it, and let's say you close the flap and now the bag lights up so people and cars can see you. When you open the flap the lights go off and you don't waste the battery. I really liked this idea because you don't need to look for a switch, you can just close the flap like you always do and it will work.

**How it works:** There is a conductive patch on the flap and there is a metal piece on the base. The battery + goes to the flap patch. The base goes to the + side of both the LEDs, and the − side of both LEDs goes back to the battery. When I fold the flap down the two pieces touch and the circuit closes so both LEDs turn on. I have a paper clip as the second piece on the base because it was easy to sew and it stays in the felt nicely.

## Materials

- Felt
- 1 conductive fabric patch
- 1 paper clip 
- Conductive thread
- Regular thread and a needle
- 1 red LED
- 1 yellow LED
- LilyPad switched battery holder
- CR2032 coin cell battery
- Alligator clips (for testing)
- Paper prototype

## Paper prototype

Here it is my paper prototype. Red lines are + and blue lines are −. The left side is the front and the right side is the back with the battery holder. I wanted to mention here that in my drawing the flap is longer as you can see, but when I tried it the long flap covered the LEDs when I folded it so I cut the top of the felt to make the flap shorter. The circuit is the same by the way. 

![Paper prototype](/assets/img/piece2-prototype.png)

## Alligator clip test

Before sewing I made sure the circuit was working with the alligator clips. The battery + went to the flap patch. The other piece went to the + of both the LEDs. The − of both LEDs went back to the battery −. When the two pieces touched both the LEDs turned on.

![Alligator clip test](/assets/img/piece2-clips.jpg)

## Piece finished

Here the patches are not touching so the LEDs are off

![Flap Light off](/assets/img/piece2-offoff.jpg)

And here they do touch with each other so the LEDs are on.

![Flap Light on](/assets/img/piece2-onon.jpg)

## Code

I didn't use code for this piece, so I didn't upload any code to moodle. 

## 2 tips for my past self

1. I would say to check the + and − marks on the LEDs before you sew them. They are kind of small and it is easy to put them the wrong way, and you don't want this. And if you do a mistake the light won't turn on.
2. Do the alligator clip test first because it is much easier to fix a clip than to take out stitches, to take out stitches sometimes is very stressful. 

## Sources

- COMP 103 class handouts and the LilyPad component guide
