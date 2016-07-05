Not including the programmer, each U2F token should cost about $4.5 in parts.

## SMT Parts

You need these 8 surface mount parts per U2F token which can all be purchased from Digikey or Mouser (totals ~$3 per board):

* Microcontroller 
    * Digikey: [EFM8UB11F16G-C-QSOP24](http://www.digikey.com/product-detail/en/silicon-labs/EFM8UB11F16G-C-QSOP24/336-3411-5-ND/5592439)
    * Mouser: [EFM8UB11F16G-C-QSOP24](http://www.mouser.com/Search/ProductDetail.aspx?qs=h6RIvS%252bzmlfRbNYtg60NqQ%3d%3d)
* Secure element [ATECC508A-SOIC8](http://www.digikey.com/product-detail/en/atmel/ATECC508A-SSHDA-B/ATECC508A-SSHDA-B-ND/5213053)
* [RGB LED](http://www.digikey.com/product-detail/en/LTST-C19HE1WT/160-2162-1-ND/4866310) for status indication.
* 100 Ohm current limiting [resistor](http://www.digikey.com/product-detail/en/CRCW0603100RFKEA/541-100HCT-ND/1179695).
* [Zener diode](http://www.digikey.com/product-detail/en/DF5A5.6JE,LM/DF5A5.6JELMCT-ND/5403466) for ESD protection.
* [Push button](http://www.digikey.com/product-detail/en/e-switch/TL3305AF260QG/EG5353CT-ND/5816198) for user input.
* [4.7 uF bypass capacitor](http://www.digikey.com/product-detail/en/CL10B475KQ8NQNC/1276-2087-1-ND/3890173) and [0.1 uF bypass capacitor](http://www.digikey.com/product-detail/en/CL05A104MP5NNNC/1276-1443-1-ND/3889529).

## Programmers

You can use any [EFM8 Silicon Labs development board](http://www.digikey.com/product-search/en/programmers-development-systems/evaluation-boards-embedded-mcu-dsp/2621773?k=silicon%20labs%20EFM8) ($30-40).

Or you can buy the [8 bit Silicon Labs debugger](http://www.digikey.com/product-detail/en/silicon-labs/DEBUGADPTR1-USB/336-1182-ND/807653) ($35).

## Tools

* Regular soldering iron and solder
* [SMT part holder](https://github.com/conorpp/SMT-Gravity-Holder) or painters tape.

You can also use an air solder gun, paste, and stencil which I find a little easier.  You can order a $5 stencil from [OSH Stencil](https://www.oshstencils.com/index.php).

## PCBs

Here is an [OSH park link](https://oshpark.com/shared_projects/Rq9evtm7) you can just use.  Warning: these PCBs are 1.6 mm
thick which is slightly too small for USB and you will have to add electrical tape or something similar.  You can get a ten pack of PCBs from DirtyPCBs that are 2 mm and will fit a USB socket fine for $34.

Or you can upload the source to your preferred PCB vendor.

There is also a [panelized version of U2F Zero](https://i.imgur.com/yaNmOzT.png) you can use that may reduce costs if you're planning to making more than one.  Just export gerbers from `hardware/u2f-zero-panel.kicad_pcb`.