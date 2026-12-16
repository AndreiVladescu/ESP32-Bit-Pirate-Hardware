Cardputer ADV to Bit Pirate Dock Adapter
========================================

1. The J3 jumper offers the possibility to chose which 5V source is used to supply the 5V --> 3.3V converter that generates the 3.3V for the Dock.
   1. 5VIN is the one that comes from the USB port. This prevent stressing the onboard converter of the Cardputer. The current limit is the one of the USB port (and the tracks in the Cardputer off course!!).
   2. 5VOUT is the 5V generated inside the Cardputer from the LiIon battery, don't use it if the equipment connected to the Dock expects more than a few hundreds of mA.
   3. **/!\\** remove the jumper if you connect an external 5V source to J7 header on the Dock. **Never apply an external 3.3V on J7 when the adapter is connected**
2. J1 of the adapter can be either a male or a female header that respectively connects to J1 or J2 on the Dock.
3. There is a little mechanical problem, the body of the female header that connects the Cardputer to the Dock has some thickness that creates a clearance between the Cardputer and J4-J5 of the Dock. There are 2 ways to circumvent that problem:
   1. adding some foam over J4-J5 so the Cardputer will rest without jiggling
   2. using a female header for J1 of the adapter, providing the female header has a body height of 7mm or less. 
