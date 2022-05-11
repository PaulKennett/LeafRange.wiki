## Motherboard for Arduino Micro/Pro Mini

![LeafRange motherboard PCB for Arduino Micro/Pro Mini](http://www.myonlinediary.com/uploads/Energy/LeafRange-for-Micro-V04A.jpg)

Features :
1. SW2 is for a push button switch - I don't currently use this in the LeafRange code yet, but it is used in the LeafSOC code.
2. H1 is a header in parallel with the switch - so you can add an external push button if you want.
3. Display is a 10 way IDC box header socket - for the 10 way ribbon cable leading off to the display.
4. U3 is for an Arduino Pro Micro or Pro Mini board. I use stand-offs for this so that I can easily replace the Micro if needed. (Note: the Micro USB socket on cheap Pro Micros is REALLY easy to pop off the board.)
5. U5 is two options for a 5V-3.3V DC-DC converter module. Populate whichever fits the module you get. If using this board for the LeafSOC project you don't need this (becasue the OLED display runs at 5V).
6. Power is for the 12V-5V DC-DC buck converter module. I solder it on directly.
7. MCP2515 is for the MCP2515 module. I use standoffs so that I can plug the module in up-side-down easily.
8. J1 is for a 2x3 header that holds two jumpers - for selecting Car-CAN (for LeafRange project) or EV-CAN (for LeafSOC project)
9. OBS2 is for the OCB2 plug. (Note: the holes are not big enough for the socket bought so I just soldered the pins to the top of the pads.)
10. Dimensions are: 80 * 55 mm for version 0.4A board
11. This board can also be used for the LeafSOC project. You need to move the CAN jumpers (J1) from Car-CAN to EV-CAN. The OLED display used in the LeafSOC project does not need the 5V-to-3.3V DC-DC converter, so you can leave that off.

## PCB for level shifter module

![LeafRange level shifter PCB](http://www.kennett.co.nz/paul/LeafRange/LeafRange-level-shifter-26042022-400x446.png)

Features from top left):
1. Room for a 5V-3.3V DC-DC buck module (I couldn't quite descide if this should be here or on the the main motherboard - so I allowed for either way. Don't install more than 1 though!)
2. 10-way IDC box header
3. TXS0108E level shifter module
4. 8-way flat flex goes here. (I started with 10-way flat flex and just trimmed the excess off with scissors.) The other end of the flat flex shoul;d match up perfectly with the display

