---
layout: post
title: "Piece 3: Glow Pouch"
subtitle: My most complex piece from my Glow Kit
author: Gianluca Bocanegra
---

For this piece I made a felt pouch with a LilyPad USB Plus on the felt. While the clip touches the patch an LED will blink and a buzzer will beep too. The pitch of the buzzer will change with how bright it is around you. In bright light it sounds higher and in the dark it sounds lower.

**Why I made it:** Let’s say you are digging around in your bag in the dark to try and find your keys or your earphones. It is not that easy when you can’t see anything and your hands are full. And with this pouch you just touch the clip to the patch and the light blinks and the buzzer beeps so you can find it by sight or by sound. The pitch is just a small bonus, what it does is that it tells you how bright it is where the pouch is without looking at it.

**How this works:** A conductive patch and a paper clip work as a homemade switch here. When the clip touches the patch the board knows the clip is touching and then the code blinks the LED and makes the buzzer beep. The light sensor basically is telling the code how bright it is where I am, and the code uses that to change the pitch. All the negative (−) threads go around the edge of the pouch in one frame and I hid it under embroidery floss so it looks clean. This is the most complicated piece I have out of the 3 I’m doing because it has a microcontroller, a sensor, LED, buzzer, code.

## Materials

- Felt
- LilyPad USB Plus
- LilyPad light sensor
- LilyPad buzzer
- 1 white LED
- 1 piece of conductive fabric
- 1 paper clip
- Conductive thread
- Embroidery floss
- Regular thread and a needle
- LiPo battery (3.7 V)
- USB cable
- Alligator clips (for testing)
- Paper prototype

## Paper prototype

Here is my paper prototype. Red lines are + and blue lines are −. The pin map is on the right.

![Paper prototype](/assets/img/piece3-prototype.jpg)

**What I changed from my prototype**
In the paper prototype I did, I had two patches pressed together as the switch, but in the real piece I did, I used one patch and one paper clip because it was easier to sew and the contact is better. The pins and the code are the same by the way. 

## Alligator clip test

Before sewing I wanted to test the whole circuit with alligator clips. I had 9 clips:

- Light sensor + to the board +, S to A2, and − to the board −
- Patch 1 to A3, and patch 2 to the board −
- LED + to pin 6, and LED − to the board −
- Buzzer + to pin A7, and buzzer − to the board −

When I squeezed the patches the LED was blinking and the buzzer was beeping.

![Alligator clip test](/assets/img/piece3-clips.jpg)

## The finished piece

Here the clip is not touching the patch so the LED is off and the buzzer is in silent

![Glow Pouch off](/assets/img/piece3-off.jpg)

And here the clip does touch the patch so the LED is blinking and the buzzer is beeping

![Glow Pouch on](/assets/img/piece3-on.jpg)

## Code

My code is in moodle. It checks the light sensor then checks the switch on A3. If the clip touches the patch the buzzer beep with a pitch based on the light and blinks the LED. If they are not touching everything is off.

## 2 tips for my past self

1. Have the LilyPad USB Plus as the board in Arduino before uploading. If the upload says it can't open the port, double-press the reset button and pick the new COM port that shows up.
2. Test all with alligator clips before sewing. It's much easier to fix a wrong clip than a wrong stitch, and I really mean it. 

## Sources

- COMP 103 class handouts and the LilyPad component guide
