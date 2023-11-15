Welcome to the WES-2.0 wiki!

Instructions for using the _ble_mouse.py_ script

1. Activate Bluetooth on the computer, then connect the battery to the wireless module. Subsequently, establish a connection with the device 'Mouse_UART'.
2. Identify the MAC address of 'Mouse_UART' and specify it in the 'ble_mouse.py' file on the 'address' line. Example: address = "D5:57:15:07:1D:A6".
3. Navigate to the directory housing the ble_mouse.py program using Windows Explorer.
4. In the line displaying the current path, type "cmd" and press the "Enter" button. This action will initiate the standard Windows console at its present location, opening in a separate window.
5. Install the 'bleak' and 'keyboard' modules using the command 'pip install bleak keyboard'.
6. Enter the launch command in the console line as follows: ble_mouse.py [frequency] [channel list]

Where:
frequency - Refers to the sampling rate with valid values being 1000, 500, 250, 125, or 62.
Channel list - Denotes the specific channel numbers from which data will be received. These values range from 1 to 32 and are separated by a space.

Based on the selected sample rate, the following number of channels are expected:

    1000Hz - 2 channels
    500Hz - 4 channels
    250Hz - 8 channels
    125Hz - 16 channels
    62Hz - all 32 channels are read, channel numbers need not be specified.
4. Press the "Enter" button to run the command. The script will run and save the received data into a .csv file.
5. To stop the script , press and hold the "Space" button.
***

Command examples:

1. To read the **7** and **25** channels at a frequency of **1000 Hz**, use the following command:
`ble_mouse.py 1000 7 25`

2. To read channels **1 - 16** at a frequency of **125 Hz**, use the following command:
`ble_mouse.py 125 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16`

3. To read the **1, 2, 5, and 6** channels at a frequency of **500 Hz**, use the following command:
`ble_mouse.py 500 1 2 5 6`