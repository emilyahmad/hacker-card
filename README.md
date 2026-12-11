# Hacker Card

A PCB hacker card with an LED that lights up when users tap the card. This would have the guys in American Psycho tearing up ⋆｡✩

<div align="center">
    <img src="https://raw.githubusercontent.com/emilyahmad/hacker-card/main/images/readme-card.png" width=70%>
    <br>
</div>
<br>

Rather than just a simple silkscreen on the front and back of the PCB, I thought it would be really cool to add some more texture so there's some dummy traces in the outline of/filling in the NYC skyline. The yellow LED is also placed at the top of the Empire State Building's outline so when someone scans the card it looks like they're lighting it up.

<div align="center">
    <img src="https://media3.giphy.com/media/v1.Y2lkPTZjMDliOTUycnp4YXc2OWsyaGY4NmcwOWlpbHoxZnZ1b2kycGRxeW8xODRpMWt1OCZlcD12MV9naWZzX3NlYXJjaCZjdD1n/3YuR0bdGXlP6U/source.gif" width=60%>
    <br>
    <sub>Christian Bale's live reaction to this hacker card</sub>
</div>
<br>

I feel like there's still not a great way of exchanging information, especially in professional manners. Even Apple's NameDrop is kind of awkard, but NFC cards feel pretty natural, so I was tempted to make my own NFC business card. Designing the PCB was relatively simple, as it really only consists of a few components: the NFC controller, antenna, and an LED. I'm pretty excited to start using this and hopefully handing some out, I want an excuse to make a new version better tailored to the college I attend/whatever I end up doing next.

I used [this jam](https://jams.hackclub.com/jam/hacker-card) from Hack Club and Nathan's [CyberCard](https://github.com/notaroomba/cybercard/tree/main) for guidance and inspiration.

#### Bill of Materials

| Designator | Footprint | Quantity | Value | LCSC Part # |
| -- | -- | -- | -- | -- |
| C1 | 0603 | 1 | 220 nF | |
| L1 | 25X48MM_NFC_ANTENNA | 1 | 25X48MM_NFC_ANTENNA | |
| LED1 | 0805 | 1 | 17-21SUYC/TR8 | C2296 |
| R1 | 0603 | 1 | 47 Ω | |
| U1 | XQFN-8_L1.6-W1.6-P0.50-BL_NT3H2111W0FHKH | 1 | NT3H2111W0FHKH | C710403 |
