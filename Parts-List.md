Not including the programmer, each U2F token should cost about $5 in parts.

## SMT Parts

You need these 8 surface mount parts per U2F token which can all be purchased from Digikey or Mouser (totals ~$3 per board):

* Microcontroller (E0)
     * Digikey: [EFM8UB11F16G-C-QSOP24](http://www.digikey.com/product-detail/en/silicon-labs/EFM8UB11F16G-C-QSOP24/336-3411-5-ND/5592439)
     * Mouser: [EFM8UB11F16G-C-QSOP24](http://pl.mouser.com/search/ProductDetail.aspx?R=0virtualkey0virtualkeyEFM8UB11F16G-C-QSOP24)
* Secure element (A1):
    * Digikey: [ATECC508A-SOIC8](http://www.digikey.com/product-detail/en/atmel/ATECC508A-SSHDA-B/ATECC508A-SSHDA-B-ND/5213053)
    * Mouser: [556-ATECC508A-SSHDAB](http://eu.mouser.com/search/ProductDetail.aspx?R=0virtualkey0virtualkeyATECC508A-SSHDA-B)
* [RGB LED] for status indication (RGB1):
    * Digikey: [Cree Inc. CLVBA-FKA](https://www.digikey.com/product-detail/en/cree-inc/CLVBA-FKA-CAEDH8BBB7A363/CLVBA-FKA-CAEDH8BBB7A363CT-ND/2650500)
* 100 Ohm current limiting resistor 0805 (R1):
    * Digikey: [Vishay Dale CRCW0805100RFKEA](https://www.digikey.com/product-detail/en/vishay-dale/CRCW0805100RFKEA/541-100CCT-ND/1180669)
* Zener diode for ESD protection (Z1):
    * Digikey: [Toshiba DF5A5.6FU](https://www.digikey.com/product-detail/en/toshiba-semiconductor-and-storage/DF5A5.6FUTE85LF/DF5A5.6FUTE85LFCT-ND/4304119)
*  Push button for user input (SW1):
    * Digikey: [E-Switch TL3305AF260QG](http://www.digikey.com/product-detail/en/e-switch/TL3305AF260QG/EG5353CT-ND/5816198)
    * Mouser: [E-Switch TL3305AF260QG](http://pl.mouser.com/ProductDetail/E-Switch/TL3305AF260QG/)
* [4.7 uF bypass capacitor](https://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=259107965&uq=636603288358578035) (C4) and [0.1 uF bypass capacitor](https://www.digikey.com/product-detail/en/murata-electronics-north-america/GRM219R71C104MA01J/490-12558-1-ND/5797548) (C3).  All 0805.

Thank you to [thenoviceoof](https://github.com/thenoviceoof) for upgrading the parts to be more hand-solder friendly.

## Programmers

You no longer need a programmer.  You can use the build in EFMUB1 USB HID bootloader.  You will have to disable [extra functionality](https://github.com/conorpp/u2f-zero/wiki/Extras-and-Usage) like the user RNG, SEED, wink, and HID locking (none of which is necessary for U2F).  Fair warning: if something messes up and the bootloader gets overwritten, you will need a programmer to recover. Note this only applies to non-programmed EFM8 chips!  

You can also use any Arduino board as a programmer.  See this [repository to get going](https://github.com/conorpp/efm8-arduino-programmer).

If you are interested in getting a programmer, read the following.
You can use any EFM8 Silicon Labs development board. It is available in [Digikey](http://www.digikey.com/product-search/en/programmers-development-systems/evaluation-boards-embedded-mcu-dsp/2621773?k=silicon%20labs%20EFM8) and [Mouser](http://pl.mouser.com/ProductDetail/Silicon-Laboratories/SLSTK2000A/?qs=%2fha2pyFadug%252b2YxPPuWW3YvVwTqX1oufsaus4laUmkmuJxLVsb0u3w%3d%3d) ($30-40).


Or you can buy the 8 bit Silicon Labs debugger. It is available in [Digikey](http://www.digikey.com/product-detail/en/silicon-labs/DEBUGADPTR1-USB/336-1182-ND/807653) and [Mouser](http://pl.mouser.com/ProductDetail/Silicon-Laboratories/DEBUGADPTR1-USB/) ($35).

## Tools

* Regular soldering iron and solder
* [SMT part holder](https://github.com/conorpp/SMT-Gravity-Holder) or painters tape.

You can also use an air solder gun, paste, and stencil which I find a little easier.  You can order a $5 stencil from [OSH Stencil](https://www.oshstencils.com/index.php).

## PCBs

Here I will provide links you can use to purchase PCBs.  You can order from Osh Park and get PCBs for about $1.5 each.  **Warning**: They are 1.6 mm thick which is slightly too small and will require some electric tape or something to compensate thickness.

You can order panelized or non-panelized from Dirty PCBs.  Free shipping is available and costs about $3.5 or $1.13 per PCB respectively.  You can get a long lasting ENIG finish for an extra $15.

* [Osh Park](https://oshpark.com/shared_projects/Rq9evtm7) (**Only 1.6 mm, too thin**)
* [Panelized Dirty PCBs](http://dirtypcbs.com/store/designer/details/9836/997/u2f-zero-panel-gerbers-zip) (**You must select 2 mm!**)
* [Non-panelized Dirty PCBs](http://dirtypcbs.com/store/designer/details/9836/998/u2f-zero-gerbers-zip) (**You must select 2 mm!**)

Alternatively you can upload the source to your preferred PCB vendor.

Thanks to [gregose](https://github.com/gregose) for panelizing the boards.

## Stencils (optional)

Link to OSH Stencils for a stencil.  Note these will only work with the boards linked above, and not what is currently in git repo.
*  https://www.oshstencils.com/#projects/2970c681c7ae11407329140579aec0a571775fe2
