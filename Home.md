Welcome to the MC10-M8-Back-Porch wiki!

Expands your TRS-80 MC-10 Micro Color Computer with M8 bus-compatible peripherals.

Compatible with:

    [M8 Game Board](https://exileinparadise.com/sst-6809:m8_game_board) which adds video display, audio, and joystick port for games
    MC-10 M8 Back Porch which adds flash ROM usable like a “multi-cart” and a hardware serial port

## Installation

The monitor flash binary file provided should be programmed to location $C000-$FFFF in the memory map of the SST39SF010 flash memory IC. Programming software will often give you an option to relocate binaries, that is how this is done in this case.

## Tutorial

Connect the M8 board of your choice to the 40-pin connector J3.

Verify that pin 1 on your M8 board plugs into the marked pin 1 position of connector J3.

NOTE: The M8 bus supports 20 and 40 pin cards - match the position of pin 1 on the card to pin 1 of the J3 connector for both types of M8 cards.

Turn off your Tandy Micro Color Computer MC-10 and unplug it from mains power.

On the back of the MC-10 Micro Color Computer, remove the Memory Expansion Connector cover between the TV connector and the RESET button if it is installed.

Position the M8-MC10 J1 connector against the MC-10 Memory Expansion Connector edge connector and press the M8-MC10 into place gently until it is firmly seated.

Double-check your connection, and verify the supports for the M8-MC10 reach your desk surface.

Re-attach mains power and power on your MC-10.
## How-Tos

How to select Addressing Range:

    JP2: 1-2 selects $B400 (default)
    JP2: 2-3 selects $B000

How to Select IRQ Control:

    JP3: 1-2 selects Interrupt Request (IRQ) routing (default)
    JP3: 2-3 selects Non-Maskable Interrupt (NMI) routing