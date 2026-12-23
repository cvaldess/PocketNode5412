# Building the PocketNode case

How to assemble the 3D-printed case around the [PocketNode5412](../README.md) board: three checks
first, then 20 steps in order. The video shows every step, in English and in Spanish, and takes about
ten minutes.

<!-- Replace VIDEO_ID_EN and VIDEO_ID_ES in the whole file once the videos are on YouTube. -->

| English | Español |
|---------|---------|
| [![Watch the assembly video in English](Mery_Christmas%20PocketNode.png)](https://youtu.be/VIDEO_ID_EN) | [![Ver el vídeo de montaje en español](Feliz_Navidad_PocketNode.png)](https://youtu.be/VIDEO_ID_ES) |

The times next to each step open the video at that point.

> [!IMPORTANT]
> The case has been printed and test-fitted with a 3D-printed mock-up of the board, not with a working
> one. The battery charger stays off until firmware turns it on, and
> [there is no firmware for this board yet](../README.md#firmware), so step 16 cannot be done for now.

> [!WARNING]
> This build uses a lithium battery. The board has **no reverse-polarity protection**, so a battery
> with its wires swapped can destroy it. Ask someone qualified to review the design and your build
> before you use it.

## What you need

▶ [English 0:13](https://youtu.be/VIDEO_ID_EN?t=13) · [Español 0:13](https://youtu.be/VIDEO_ID_ES?t=13)

**Printed parts**, all in PETG. Both files are laid out as in
[this picture of the print bed](Case-3D-Bed.JPG):

| File | Parts |
|------|-------|
| [tapas-separador.stl](tapas-separador.stl) | Front cover, back cover and battery spacer |
| [botones-tapon.stl](botones-tapon.stl) | Clip, four buttons and Qwiic plug |

**Hardware and materials**

| Qty | Part | Used in |
|-----|------|---------|
| 3 | M2 × 6 machine screw | Board |
| 5 | M2 × 8 machine screw | 3 to close the case, 2 for the clip |
| 8 | M2 × 3 × 3 brass heat-set insert | 6 in the front cover, 2 in the back cover |
| 1 | Foam ring, 5 mm outside, 2 mm inside, 1 mm thick | Microphone |
| 2 | Open-cell adhesive foam strip, 8 × 45 × 1.5 mm | Under the battery |
| 1 | Soft, electrically insulating silicone thermal pad, 6 × 6 mm, 7 mm tall | Between the battery and the board's thermistor |
| – | Kapton tape | Battery wires and probe |

**Electronics**

- PocketNode5412 board, assembled.
- Single-cell LiPo battery **with protection circuit**, 51 × 35 × 6 mm at most (circuit included), with
  a 2-pin JST PH 2.0 mm connector and 120 mm wires (100 mm at least).
- Molex 1462362102 NFC antenna, 15 × 25 mm, with a 102 mm cable.
- U.FL to SMA pigtail: 56 mm cable, 10 mm thread, with its toothed washer and 8 mm nut.
- SMA LoRa antenna for your band (868 or 915 MHz), about 50 mm long and 8 mm in diameter.
- Thermometer with a thin probe (thermocouple), for the first charge.

**Tools:** soldering iron with a tip for M2 inserts, M2 screwdriver, 8 mm wrench, multimeter and
plastic tweezers.

## Before you start

### Check 1: test an insert

▶ [English 0:44](https://youtu.be/VIDEO_ID_EN?t=44) · [Español 0:45](https://youtu.be/VIDEO_ID_ES?t=45)

Before the covers, print one button, the plug and a small block with a 2.8 mm hole (the block is not
in the STL files). Press an insert into the block: it must sit straight and firm, and an M2 screw must
go in straight without turning it. If the insert wobbles or cracks the plastic, change the hole
diameter in both covers before you print them.

### Check 2: the charge current

▶ [English 1:07](https://youtu.be/VIDEO_ID_EN?t=67) · [Español 1:08](https://youtu.be/VIDEO_ID_ES?t=68)

The nPM1300 charger is set by firmware. The charge current must not exceed half the battery capacity
(500 mA for a 1000 mAh battery) or the limit given by the battery maker. If you don't know what
current your firmware sets, don't connect the battery.

### Check 3: the battery

▶ [English 1:33](https://youtu.be/VIDEO_ID_EN?t=93) · [Español 1:35](https://youtu.be/VIDEO_ID_ES?t=95)

Measure the polarity at the battery connector with a multimeter and compare it with the board: the
**+** contact is the one **closest to the USB-C connector**, and it is marked on the silkscreen. JST PH
batteries are sold with both wire orders. Never use a swollen, dented or punctured cell.

## Front cover

### 1. Front cover, face down

▶ [English 2:04](https://youtu.be/VIDEO_ID_EN?t=124) · [Español 2:05](https://youtu.be/VIDEO_ID_ES?t=125)

Lay the front cover on a cloth, screen side down.

### 2. Six inserts in the front cover

▶ [English 2:14](https://youtu.be/VIDEO_ID_EN?t=134) · [Español 2:16](https://youtu.be/VIDEO_ID_ES?t=136)

Set the soldering iron to 230–250 °C. Push each insert slowly and straight until it is flush with its
post, and let it cool. The one in the screen corner goes 1.7 mm deeper than the others. Work in a
ventilated room: hot PETG gives off fumes.

### 3. The microphone foam

▶ [English 2:50](https://youtu.be/VIDEO_ID_EN?t=170) · [Español 2:51](https://youtu.be/VIDEO_ID_ES?t=171)

Stick the foam ring on its round seat, with its hole over the microphone hole. Never push anything
through that hole.

### 4. Screw in the board

▶ [English 3:05](https://youtu.be/VIDEO_ID_EN?t=185) · [Español 3:06](https://youtu.be/VIDEO_ID_ES?t=186)

Place the board with the screen facing the window and fasten it with the three **M2 × 6** screws. The
M2 × 8 screws don't fit here. Tighten only until the board stops moving.

Nylon screws are recommended in the two holes on the side opposite the buttons (H1 and H3), because
they are close to the antennas' circuits. The video doesn't mention this.

## Back cover

### 5. Two inserts in the back cover

▶ [English 3:29](https://youtu.be/VIDEO_ID_EN?t=209) · [Español 3:30](https://youtu.be/VIDEO_ID_ES?t=210)

Fit them from the inside, in the two clip holes. Let the cover cool before the battery goes near it.

### 6. The NFC antenna

▶ [English 3:47](https://youtu.be/VIDEO_ID_EN?t=227) · [Español 3:49](https://youtu.be/VIDEO_ID_ES?t=229)

Clean any burrs out of the recess. Stick the antenna with the adhesive against the cover and the
ferrite facing up. The solder joint of the cable goes toward the USB side, never under the battery.

### 7. The two foam strips

▶ [English 4:08](https://youtu.be/VIDEO_ID_EN?t=248) · [Español 4:09](https://youtu.be/VIDEO_ID_ES?t=249)

One on each side of the NFC antenna. They hold the battery and leave it room to swell.

### 8. The SMA connector

▶ [English 4:23](https://youtu.be/VIDEO_ID_EN?t=263) · [Español 4:24](https://youtu.be/VIDEO_ID_ES?t=264)

Fit the hexagon in its slot. Only the toothed washer and the nut go on the outside. Tighten the nut
without straining the plastic, and leave the cable loose in the side gap, over the partition.

### 9. The battery and the probe

▶ [English 4:43](https://youtu.be/VIDEO_ID_EN?t=283) · [Español 4:45](https://youtu.be/VIDEO_ID_ES?t=285)

Lay the battery in with its wires toward the end away from the USB. It must go in without squeezing or
bending. Tape the tip of the temperature probe next to it for the first charge. Keep metal tools away
from the battery, and **don't connect it yet**.

### 10. The spacer

▶ [English 5:06](https://youtu.be/VIDEO_ID_EN?t=306) · [Español 5:08](https://youtu.be/VIDEO_ID_ES?t=308)

Fit it with the feet and the cable guides facing up. The battery wires come out through the slot at
the end, and the NFC cable through the notch in the USB corner. The spacer must lie flat, with no cable
underneath.

### 11. Route the battery wires

▶ [English 5:29](https://youtu.be/VIDEO_ID_EN?t=329) · [Español 5:31](https://youtu.be/VIDEO_ID_ES?t=331)

Press the wires one at a time into the four guides, flat and together. Leave about 25 mm after the last
guide, fold the rest into the gap at the end and hold it with Kapton tape. No wire may cross a foot or
the edge of the case.

### 12. The thermal pad

▶ [English 5:55](https://youtu.be/VIDEO_ID_EN?t=355) · [Español 5:56](https://youtu.be/VIDEO_ID_ES?t=356)

Stand the pad in its window until it touches the battery. It must stick out above the guide.

> [!WARNING]
> Never charge the battery without this pad: the thermistor on the board could not sense the battery
> temperature.

### 13. The four buttons

▶ [English 6:12](https://youtu.be/VIDEO_ID_EN?t=372) · [Español 6:14](https://youtu.be/VIDEO_ID_ES?t=374)

Starting from the USB end: power (groove), down (arrow toward the USB), OK (dot) and up (arrow the
other way). The wide base stays inside. Hold them from the outside with a piece of tape until the case
is closed.

## Connect and close

### 14. Connect the three cables

▶ [English 6:38](https://youtu.be/VIDEO_ID_EN?t=398) · [Español 6:40](https://youtu.be/VIDEO_ID_ES?t=400)

Stand the covers at a right angle, joined at the USB side, and connect in this order:

1. **LoRa antenna** (`LORA`): press the connector straight down until it clicks.
2. **NFC antenna** (`NFC`).
3. **Battery** (`Battery`): last, with the red wire on the USB-C side. Check the polarity again before
   you plug it in, and only do it if you know the charge current.

### 15. Close the case by hand

▶ [English 7:09](https://youtu.be/VIDEO_ID_EN?t=429) · [Español 7:10](https://youtu.be/VIDEO_ID_ES?t=430)

Hook the USB side first and lower the other end, guiding the spare battery wire into the gap at the
end. The case must close without force. If it doesn't, open it and look for the cause: never pull it
shut with the screws. Check all the sides for trapped wires.

### 16. The first charge, supervised

▶ [English 7:34](https://youtu.be/VIDEO_ID_EN?t=454) · [Español 7:36](https://youtu.be/VIDEO_ID_ES?t=456)

Leave the screws out, with the probe cable coming out through the Qwiic opening. **Screw on the LoRa
antenna first**, then plug in the USB-C cable. Compare the probe with the temperature the node reads.
When the charge ends, unplug the USB.

> [!WARNING]
> Charge it on a surface that can't burn and never leave it alone. Unplug it if it goes above 45 °C,
> smells or swells.

### 17. Remove the probe and reconnect

▶ [English 8:07](https://youtu.be/VIDEO_ID_EN?t=487) · [Español 8:09](https://youtu.be/VIDEO_ID_ES?t=489)

With the USB unplugged, turn off the node and open the case slowly, to a right angle. Unplug the
battery by pulling the connector, never the wires, and take out the probe without lifting or bending
the battery. Check that the thermal pad and the wires are still in place, check the polarity again,
reconnect the battery and close the case by hand.

### 18. The three closing screws

▶ [English 8:33](https://youtu.be/VIDEO_ID_EN?t=513) · [Español 8:35](https://youtu.be/VIDEO_ID_ES?t=515)

Three **M2 × 8** screws, through the back cover. Tighten them a little at a time, alternating. If one
stops before its head sits flat, don't force it. Remove the tape and check that the four buttons move
freely.

### 19. The clip

▶ [English 8:55](https://youtu.be/VIDEO_ID_EN?t=535) · [Español 8:58](https://youtu.be/VIDEO_ID_ES?t=538)

Two **M2 × 8** screws, never longer. The screwdriver goes in through the holes in the arm. To carry
the node in a pocket, take the clip off.

### 20. The antenna and the plug

▶ [English 9:16](https://youtu.be/VIDEO_ID_EN?t=556) · [Español 9:18](https://youtu.be/VIDEO_ID_ES?t=558)

Check by hand, without a wrench, that the antenna is tight. The plug presses into the Qwiic port.

## Using it safely

▶ [English 9:39](https://youtu.be/VIDEO_ID_EN?t=579) · [Español 9:41](https://youtu.be/VIDEO_ID_ES?t=581)

- Never transmit without the LoRa antenna: it can damage the radio.
- Don't charge the node in the sun or below 0 °C, and don't leave it in a closed car.
- Stop using it if the case bulges.
