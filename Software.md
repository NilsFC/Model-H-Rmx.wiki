# **Bootloader**

- Attach a ST-LINK v2 programmer to the Debug connector. Only the 3 wires shows in the pic are needed. ST-LINK pinout are indicated normally on the side of the programmer<br>
  ![Programmer connection](https://github.com/NilsFC/Model-H-Rmx/blob/main/site/pics/ST-Link%20connection.png)

- Power supply the board with a USB cable;<br>

  > NOTE: USB cable must be connected to the PC where the ST Link is attached to, NOT to a power supply! GND between Model H and ST-LINK must be common.<br>
  > <br>

- Use the "STM32-ST LINK Utility" program<br>

![STM32 ST-Link Utility](https://github.com/NilsFC/Model-H-Rmx/blob/main/site/pics/STM32-STLink.png)

Select:

- Target -> Connect ;
- Target -> Erase Chip ;
- File -> Open -> “bootloader-modelh.bin” ;
- Target -> Program & Verify ;
  <br>
  <br>
  <br>
  <br>
  <br>

---

# **Zadig drivers installation**

> You just need to install them on the PC once.

1. Download ZADIG application; it's portable so you don't need to install it.<br>
   https://zadig.akeo.ie

2. Put the Model H controller in DFU mode (Programming) by eighter:

   - Unconnect and reconnect the USB Cable while holding the ESC key pressed (if it's mounted inside a keyboard);
   - By pressing the Reset tactile button on the board, if it's reachable;

3. Run Zadig application. Following screen should appear:
   ![alt text](pics/Zadig.png)

Just select:

1.  Option -> List All Devices;
2.  Select DFU;
3.  Select the driver WinUSB;
4.  Install Driver;
    > NOTE: Installation process sometimes requires more than 5 minutes.

<br>
<br>
<br>
<br>
<br>

---

# **Firmware**

## Flash software preparation

1. Download lates DFU-utility from following site: https://dfu-util.sourceforge.net/
   > At the present moment latest version is this one: https://dfu-util.sourceforge.net/releases/dfu-util-0.11-binaries.tar.xz
2. Once downloaded, unpack it somewhere (for example on the Desktop);
3. Create a new folder “Firmware” on the Desktop;
4. Copy the content of the folder “dfu-util-0.11-binaries\win64”, in the “Firmware” folder;
   > In case of 32 bit Windows, pick the content of the “win32” folder
5. Copy in this location also the .bin file that you want to upload on the board, in this example the .bin file is "ibm_model_m_modelh_vial.bin";

## Flash of .bin file in the controller

1. Open a Command Prompt:

```
Press WINDOWS+R and type "CMD" + Enter;
```

2. Move to "Desktop\Firmware" by typing:

```
cd Desktop\Firmware
```

3.  Put the Model H controller in DFU mode (Programming) by eighter:
    - Unconnect and reconnect the USB Cable while holding the ESC key pressed (if it's mounted inside a keyboard);
    - By pressing the Reset tactile button on the board, if it's reachable;
4.  Launch DFU writing utility by typing:

```
dfu-util.exe -D ibm_model_m_modelh_vial.bin
```

![Cmd prompt](https://github.com/NilsFC/Model-H-Rmx/blob/main/site/pics/dfu-util%20command%20prompt%20screenshot.png)

<br>
<br>
<br>
<br>
<br>

## Possible FLASH errors

### "No DFU capable USB device available"<br>

Simply the controller Model H ha to be put in DFU mode (Programmazione) by eighter:

- Unconnect and reconnect the USB Cable while holding the ESC key pressed (if it's mounted inside a keyboard);
- By pressing the Reset tactile button on the board, if it's reachable;

<br>

### "Cannot open DFU device NNNN:NNNN found on devnum N (LIBUSB_ERROR_NOT SUPPORTED)"

No driver that explains to the operative system how to interact with DFU device.<br>
Proceed with ZADIG driver installation!
