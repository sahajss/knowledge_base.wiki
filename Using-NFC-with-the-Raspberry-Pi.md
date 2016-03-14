For many IoT applications, the Raspberry Pi is a popular choice for computing functions due to its low cost and small size while managing run Linux and perform lots of different tasks. For some projects, NFC scanning may be a useful way to provide desired functionality. This guide explains how to use the Raspberry Pi with the Adafruit PN532 NFC/RFID scanner and the Mifare NFC hardware to create a system that can write and read data.

# Setting up the hardware
Beginning from a raw PN532 breakout board, one must first solder the row of pins opposite to the reader area. The two three-pin sets (SEL0, SEL1) must also be soldered. Once this is done, use two included plastic caps to turn SEL0 OFF and SEL1 ON. From there, the breakout board can be plugged into a small breadboard and wired up to a Pi Cobbler, specifically:

### Pi GPIO (via Cobbler) / PN532
GND ~~~~~~~~~~~~~~~ GND    
3.3V ~~~~~~~~~~~~~~~ 3.3V (same side as ground)     
18 ~~~~~~~~~~~~~~~~ SSEL/SCL/RX   
23 ~~~~~~~~~~~~~~~~ MOSI/SDA/TX      
24 ~~~~~~~~~~~~~~~~ MISO     
25 ~~~~~~~~~~~~~~~~ SCK    

The Pi Cobbler is inserted into the Raspberry Pi so that the cable is facing out and fits naturally.

# Installing the software

Getting the NFC reader to work in code means downloading Adafruit's special library for the device.
Type the following into Terminal:

`sudo apt-get update`     
`sudo apt-get install build-essential python-dev git`     
`cd ~`     
`git clone https://github.com/adafruit/Adafruit_Python_PN532.git`      
`cd Adafruit_Python_PN532`     
`sudo python setup.py install`     

Now, in the `examples` folder, there are a few example Python programs. The most important of these are `readmifare.py` and `mcpi_write.py`. Be mindful that this library is built for a Minecraft-related project on Adafruit, so aspects of these programs will be geared towards that end. Thus it is best to write one's own Python program to achieve desired functionality.

# Writing a Python program

Of course, depending on what one wants to do, there are a variety of different ways that one can structure a program for NFC. I will not give an entire example program, but will let you figure out how you want to make your own program with a few key pointers:

* As of this time, my entire operating code is inside of a `while(1):` loop to keep on scanning cards and processing information until the program is stopped.
* A UID string for a Mifare device can be received from `n532.read_passive_target()`
* The next step is to authenticate the UID via `n532.mifare_classic_authenticate_block(a,b,PN532.MIFARE_CMD_AUTH_B, CARD_KEY)` Where `a` is the UID string just set, and `b` is the block you want to write on the Mifare card. This function returns true if the authentication is successful and false if it is not. 
* There are 16 blocks on each Mifare card, each with 16 bytes that you can write data on. **However, blocks 0, 3, 7, 11, and 14 are reserved and should not be written to.**
* You can get an array of the current data in a block using `n532.mifare_classic_read_block(b)`, where `b` is an int for the block number.
* To write to the card, use a byte array sixteen bytes long: `bytearray(16)` and then set each byte to the data that you with to write. Strings will have to be encoded into ASCII before they are put into the byte array in order to function properly `str.encode('ascii')`.
* The actual write function is performed using `n532.mifare_classic_write_block(b, data)` where `b` is the int for the block number to write to, and `data` is the byte array of data. This function returns true if successful and false if it was not able to write to the card.


Using these tips and looking at and running the example code, one should be able to build a program to utilize NFC functionality without much difficulty. Within the program, one can include additional code such as accessing a database to allow data read to be used elsewhere, like in a mobile app. Good luck!