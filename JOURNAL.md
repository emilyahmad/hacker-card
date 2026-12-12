# October 17: Idea & Project Setup (1h 40m)

Some inspo:
![hackaday](https://hackaday.com/wp-content/uploads/2019/12/linuxcard_feat.jpg?w=600&h=450)
![purdue](https://cdn.vigue.me/assets/28b00078-e255-44a4-9118-7c86210aac37.png)
![embossed?](https://cdn-blog.adafruit.com/uploads/2021/12/Untitled-45.png)
![simple](https://user-images.githubusercontent.com/22257322/212734680-56e4b8f4-9d41-4294-b3af-e1afb594dcd1.png)

I'll loosely follow the [hack club jam](https://jams.hackclub.com/jam/hacker-card) for this.

Components:
+ capacitor (150-220 nF total on VOUT, with 220 nF as the maximum), resistor (150-220 nF on VOUT)

+ 2V LED, search for the illumination color you want [here](https://jlcpcb.com/parts/2nd/Optoelectronics/LED_Indication_Discrete_71)

Some colors need 3.3V to turn on (not enough from an NFC reading)
The NFC chip's max output voltage is 3.3V, but increasing the output current decreases the NFC communication range ([Datasheet](https://www.nxp.com/docs/en/data-sheet/NT3H2111_2211.pdf))

+ NFC chip ([NT3H2111W0FHKH](https://jlcpcb.com/partdetail/NxpSemicon-NT3H2111W0FHKH/C710403)) - [download](https://www.snapeda.com/parts/NT3H2111W0FHKH/NXP%20USA/view-part/?ref=search&t=NT3H2111W0FHKH&ab_test_case=b)

Parts aren't already part of Kicad library like they are on EasyEDA, so I'll grab them off SnapEDA.
+ When I download the footprint/symbol for a part does it have to match the manufacturer?
Nope just has to have the same physical properties.

Because I'm limited to 1-2 LEDs turning on (low current), I want to try doing a sequence with the LEDs, so I can have many but they can be turned off. Maybe a line of LEDs, once the card gets scanned, they turn on/off (chase pattern).

Claude recommends:
Low-power MCU (GPIO drives each LED through its own resistor)	~0.5-3 mA while awake	Most flexible: any pattern, and it can respond to the NFC chip’s field-detect pin. But the MCU’s own draw comes out of the same budget.
CMOS 555 timer + 4017 decade counter	~100-200 µA total	No code. The timer clocks the counter, which lights outputs 0-9 in sequence. Use a CMOS 555 (TLC555, LMC555, ICM7555), not a classic bipolar NE555, which draws several mA.
Self-flashing LEDs	Varies	Usually designed for 3-5V and draw more than a plain LED. Not ideal here.

Board measurements
Width: 88.9mm
Height: 50.8mm
Radius: 4mm

I want the design to be similar to this:
![mockup](https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/mockup.png)
The front, with my information and LinkedIn qr code, and the back 14 red LEDs oriented to be a heart and the NFC chip. I'll add cute symbols on the silkscreen layer around the sides of the board.

I'll look for an NFC chip that can harvest more power. Instead of a timer, counter and decoder I'll use an MCU.

Components:
NFC chip (NTAG 5 family)	Harvests power from the phone and provides VOUT
PCB trace coil antenna, plus a tuning capacitor if needed	Picks up the 13.56 MHz field. This is the biggest factor in how much power you get.
Capacitor on VOUT	Value set by the chip’s datasheet or app note (for the NT3H2111 it was 150-220 nF max, so check the NTAG 5 numbers)
14 red LEDs	Red has the lowest Vf, which matters at about 2 V
14 resistors (one per LED)	Limits each LED to about 1-2 mA

# October 28: Started Schematic (42m)

I think the heart is going to be too cutesy, I'll stick with the NFC and one amber LED.
To recap, we're just using the [suggested NFC chip](https://jlcpcb.com/partdetail/NxpSemicon-NT3H2111W0FHKH/C710403) and one [amber LED](https://jlcpcb.com/parts/2nd/Optoelectronics/LED_Indication_Discrete_71), we can use the built in 0603 LED in KiCad to represent it. I'll just use the LED symbol and ```LED_SMD:LED_0603_1608Metric``` footprint

looking at the datasheet
![polarity](https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/polarity-led.png)
the footprint should be representative

nevermind, the ideal part for this is SML-311DTT86, [this orange LED](https://jlcpcb.com/partdetail/ROHMSemicon-SML311DTT86/C84984) with a better Vf range. Now I'll figure out which antenna to use. The one used is user created in EasyEDA, its 25 x 48mm. I may grab the EasyEda part and run it through [this tool](https://github.com/uPesy/easyeda2kicad.py) that will convert it to a format that works in KiCad.

EasyEDA -> KiCad tool: ```/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3 -m pip install easyeda2kicad``` then 
```easyeda2kicad --full --lcsc_id=C2040 --output ~/libs/my_lib```

my_lib = /Users/emilyahmad/Projects/Kicad/symbols_and_packages/nfc_antenna

I'll open a random EasyEDA project, go to libraries (Shift + F) and search the parts (User contributed = Public tab)
+ The C # for the orange LED is C84984, although I probably won't need it as it lists 0603 as the footprint.

No C # for the 25X48MM_NFC_ANTENNA because it's user-contributed, I didn't think about that.

# December 10: Continuing (30m)

Lowkey don't know why I was trying to make it so complicated. Quick google search told me infrared & red LEDs require the least amount of voltage, whereas higher-energy light wavelengths like white and blue need more electrical push across the semiconductor junction.

If I were to backlight/give the appearance of lighting up a small component, ex. Cherry MX, the 0603 should go inside the MX, I'll keep that in mind for any component I decide to do that with? Like I could 3D print a kind of case for it?

I'm just going to make it simple I guess, just the one LED, NFC coil and some silkscreens :(

Oh I remember what I was doing last time, I was looking for the antenna symbol/footprint (25x48mm_NFC_antenna). Oh it's not an actual part lol it'll be made from the copper traces. 

Lowkey, I could add a coin battery, but that would be hard to travel with. It's cheap ($.70 but I won't be able to travel nicely with it.)

Instead of making a type of case I could even raise the copper layers for different shapes. Because the guide is in EasyEDA I'm still figuring out how to make the antenna, found this helpful [repo](https://github.com/marcuslechner/PCBA_Business_Card)

There's [this tool](https://kbeckmann.github.io/nfc-antenna-generator/) for generating NFC antennas but it needs a lot of details regarding the antenna (DPI, margin, etc.) maybe I can find more details on the user-generated antenna used in the Jam & generate the antenna?

Looking at [Nathan's](https://github.com/marcuslechner/PCBA_Business_Card) cybercard, he's using the same antenna so I can just grab the symbol and footprint from him. Ok I guess we add the existing NFC antenna symbol & put the custom footprint. Wait I don't think that works, I'll just add his .sym file as an additional one in my KiCad library. For some reason only the LED & NFC controller are in the sym file?

<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/grabbing-antenna.png" width=65%>
    <br>
    <sub>Open footprint/symbol editor then copy into the file you need</sub>
</div>
<br>

I talked to someone at my makerspace and they showed me you can just edit the footprints/symbols and you can copy them into your own project, I tried it and it worked, so I'll finish that up.

# December 11: Finishing schem & starting PCB (1h 33m)
The guy from my makerspace emphasized my board thickness and dielectric qualities should be super similar to the board I'm taking the antenna from, so I'll look into this, but considering he also got the antenna from the guide then I should be okay as long as I follow it closely as well.

Some progress..
<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/schem-done.png" width=50%>
    <br>
    <sub>Schematic done</sub>
</div>

Also footprint assignments are not that hard, the LCSC parts are identified so it's just the type of part ex. capacitor/resistor, using the way KiCad formats footprint assignments, then their size like 0603, and SMD, THT, handsoldered/whatever method.
<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/footprint-assignments.png" width=75%>
    <br>
</div>

Running the ERC I got some pin unconnected and "pins of type unspecified and passive are connected" errors, I just put no connect flags on the unused pins and am currently figuring out the other error. ERC errors are resolved.

A passive pin can act as input or output, unspecified has no assigned electrical type (common in custom/imported symbols). Hopefully I can just specify the electrical type of the used pins. A Google search recommended the following configuration:
| Pin | Electrical type | Justification |
| -- | -- | -- |
| LA & LB | Bidirectional | Current and signals flow both ways |
| VSS & VOUT | I/O, respectively | intuitive |
| LED cathode & anode | passive | all two-termanl discrete components use passive for both pins as a KiCad Library convention |

PCB time! I'll follow the jam's guide closely as the dimensions and other qualities have to match super precisely if we're using the same antenna.

Hm, everything else looks good but the antenna doesn't seem to be connected to anything on the PCB, there's no wires wanting to connect.. it looks like this was happening in Nathan's PCB too so I guess I can still connect the antenna? Nevermind his LB connects to the antenna fine. Maybe it's because I specified the electrical type? Hm, changing back to "unspecified" didn't help. Actually, when I delete his traces then try tracing again, it won't let me, he's tracing them somehow else.

It's been like 10 hours/I'm back, trying to figure out how to connect the LB pin to the antenna. I had Claude look at the CyberCard project and this project and help diagnose what was happening, it's suggesting I renumber the antenna footprint's pads from PS2 and PS1 to 1 and 2 respectively. Yay it worked! Now I'll add the silkscreens and place the LED.

Used [this website](https://research.swtch.com/qr/draw/) to generate a qr code.

<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/v2.png" width=35%>
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/v1.png" width=35.68%>
    <br>
    <sub>I've added some silkscreens & here it is. I want to see what it could look like if I wired up the city skyline instead of having a silkscreen.</sub>
</div>
<br>

<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/v3.png" width=50%>
    <br>
    <sub>Claude replaced city skyline silkscreen with routing.</sub>
</div>
<br>
Now I'm brainstorming some ideas for the back of the card. I might just do a photo of me, either a silkscreen or the same routing style. I'll go on pinterest to see creative pcbs too.

<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/v3-back.png" width=50%>
    <br>
    <sub>I just decided to go with a simple silkscreen (the one I used as an outline for the decorative traces on the front side), my name, and the sparkles to cover/have a cool effect for the via from the NFC controller.</sub>
</div>
<br>

Because of how I imported the NFC antenna, we're going to have to ignore some of the DRC errors (track dangling). Woah it looks so nice, just need to decide between white and black. I'll probably do black so the yellow LED looks better. Red/blue/purple would be really cool if I got to a university with those colors in the future.

<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/white-or-black.png" width=50%>
    <br>
</div>
<br>

Hm one of my sisters likes the white one, especially the silkscreen on the back, and the other one likes the "dark mode" one.. but I'm not sure if the yellow LED will look nice on the front..

Waiting to receive the cards and flash them with A2:03:E1:10:6D:00,A2:04:03:04:D8:00,A2:05:00:00:FE:00