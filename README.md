# Flatpack2-CAN-ESPHome
Controller board for monitor and configure Eltek Flatpak2 HE PSU by CANBUS protocol using ESPhome.
Config for ESP32-Nodemcu-32 and ESP32-S3-Zero.
Included fonts and images for ESPHome.

![layout](image/layout.jpg "layout")

## Schematics

![layout](image/Schematic_Flatpack2-ESP32.png "ESP32")

![layout](image/Schematic_Flatpack2-ESP32-S3.png "ESP32-S3")

I decided to assemble it on the ESP32-S3. I designed the board and sent the order to JLCPCB.  
Here is the [Gerber](files/Gerber_Flatpack2-ESP32-S3_PCB.zip) for ordering the PCB and the [BOM](files/BOM_Flatpack2-ESP32-S3.csv) file of components.  
I received the boards from JLCPCB for this power supply.  

![layout](image/boards.jpg "Boards")

> [!WARNING]
> This board has an error: the ASM1117-5.0 is missing a capacitor harness. This error has been fixed in the BOM and Gerber. I didn't print a new board and fixed it by surface-mounting the capacitors. The lack of capacitors resulted in interference, and sometimes the display would freeze or disappear.

## Test printing of enclosure on a 3D printer

![layout](image/cases1.jpg "Cases")

![layout](image/cases2.jpg "Cases")

The [first enclosure](files/Flatpack2_cover_final.stl) is for vertical printing on its side. It has a rounded face.  
The [second enclosure](files/Flatpack2_cover_final_flat.stl) is for horizontal printing. Printing is much easier! Flat front side with first layer pattern.  
The [third enclosure](files/Flatpack2_cover_final_support.stl) hasn't been printed yet. It's printed at 45 degrees and has a rounded face. This should make printing easier and improve quality. Additional support is required!  

### I assembled the board and installed it in the case.

![layout](image/pic1.jpg "PSU")

![layout](image/pic2.jpg "PSU")

![layout](image/pic3.jpg "PSU")

![layout](image/test.jpg "PSU")

## Connecting to the PSU. 
I get 12V from the fan's power supply. There's always power there! 

![wires](image/con1.jpg "wires")

I laid the wires from the CAN and fixed them so they wouldn't dangle.
I routed all the wires to the front panel.

![wires](image/con2.jpg "wires")

![wires](image/con3.jpg "wires")

![layout](image/pic5.jpg "PSU")

> [!WARNING]
> The CAN ground and the power ground must be connected together.

## The final appearance of the device

![final](image/pic4.jpg "wires")

Top line: CAN connected, WiFi signal, Battery (from HA), Time (from HA)  
Bottom line: Status (Normal, Warning, Alarm), Mode (CV, CC), Brightness (1-10), Heartbeats (Every packet from CAN)  

On the left in the frame are the set values ​​of current and voltage, on the right are the actual values  

## Controls
Single press - set current. Turn the encoder. Single press - save.  
Double press - set voltage. Turn the encoder. Single press - save.  
Hold the button for 2 seconds - adjust brightness. Turn the encoder. Single press - save.  
