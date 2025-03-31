# **Layout change ISO-ANSI-SSK**

The IBM Model M keyboard have two main layout types:

- ANSI: Model M Keyboards with a "Horizontal" Enter key, such as 1391401 (US).
- ISO: Model M Keyboards with an "L" shaped Enter key, such as 1391402 (Fr), 1391403 (De), 1391404 (It), 1391405 (Sp), 1391406 (UK).

In addition both layout can be in present in a special version without Numeric Keypad (SSK).

It is possible to select the correct layout to reflect the hardware of your keyboard, in real time, by opening a browser and entering the address:
https://vial.rocks

After connection to the keyboard, select the "Layout" tab and tick Split LShift and Enter Tickboxes, according your needs
![Vial GUI - Layout Tab](pics/Vial_layout_tab.png)
For ANSI select:<br>
Split LSHift "NO", ISO Enter "NO"<br>
For ISO select:<br>
Split LSHift "YES", ISO Enter "YES"<br>

# **Windows Key on 101/102 keyboards**

In legacy keyboards "Windows" key is missing, but thanks to new board firmware it's possible to assign to an existing key a new "double function".

I find particularly usefull, in ISO layouts to assign the special function "LGui_T (kc)" to the key next to Left Shift.

You can do this in real time by opening a browser and entering the address:
https://vial.rocks

"LGui_T (kc)" is listed in the Quantum group and acts as "Left Windows Key" when held pressed or as (kc) key when tapped.<br>
"kc" is whitchever key selectable by the user.<br>

![Vial GUI - Layout Tab](pics/Vial_LGui_T.png)
