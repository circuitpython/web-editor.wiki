# Preparation
1. Open the browser and navigate to code.circuitpython.org (or similar if testing locally/beta)
1. Clear all bluetooth devices from OS by opening bluetooth settings, finding any CircuitPython device and removing/forgetting it.
1. Clear all bluetooth devices from Chrome by visiting chrome://bluetooth-internals/#devices
1. Click the Start Scan
1. **[TODO]** The next step doesn't currently work in Chrome
1. For each device starting with CIRCUITPY:
   - Click Inspect
   - Click Forget

# All Workflows
These should be tested in each workflow

## UI Testing
1. Load Web Page
1. The connection dialog should be displayed.
1. Click outside of box and the dialog should disappear
1. Try typing code in the Code Editor
1. Click **Save As** to save the file.
1. Connect using whichever method works for your board
1. Save the file as "test.py" by typing it the box at the bottom and clicking **Save**
1. This file will be used for testing **File Ops** later on down.
1. With the board connected, click the info button in the bottom right corner of the screen.
1. A dialog should pop up with info about the board.
1. Close the dialog
1. Slick the Editor and Serial Buttons in the bottom right corner.
1. The possible states should be:
   - Editor Only
   - Serial Only
   - Both appear side-by-side
1. With both showing, resize the divider.
1. The panes should resize properly
1. Try resizing the window
1. The panes should still adjust properly.

## File Ops
1. Follow the UI Testing to create a new file named "test.py"
1. Click Open
1. Create a new folder named "testfolder" with the **+ Folder button**
1. Rename the folder using the **Rename button**
1. Enter into the folder by selecting the folder and clicking **Open**
1. Folder Renaming/Moving is not currently supported by the FS API, so an error should appear in the console, but control should return to the user.
1. Enter into the "testfolder" folder by selecting it and clicking the Open Button
1. Double-click .. to go back up a directory
1. Select the "test.py" file and the using **Rename**, change it to "testfile.py"
1. Select "testfile.py" and click the **Move** button
1. Select "testfolder" as the location to move the file and click **Move**
1. The file should be moved and the new folder and the folder is entered into automatically
1. Select testfile.py and click **Download**
1. Click **Upload** and select the file you just downloaded
1. It should ask if you want to overwrite the file. Select Yes.
1. Select "testfile.py" press "Delete"
1. Upload the file again
1. Go up a directory
1. Select Testfolder
1. Click Download and it should download a file named Testfolder.zip with the contents of the folder inside of a subfolder as a zip file
1. Unzip the file and check its contents and ensure it has a valid file that matches the contents of the code you typed. Keep the folder which will be used in an upcoming step.
1. Select Testfolder in the editor and delete it
1. Select Upload, Upload Folders, and choose the Testfolder you unzipped
1. Check that Testfolder contains the correct contents
1. Enter into Testfolder
1. Without selecting anything, press download
1. It should download a zip file named Testfolder.zip with the contents at the root of the zip file
1. Go back up a directory and do the same thing at the root of the drive
1. Reload the browser and Select Open
1. Choose Testfile.py and it should load the contnts of the file into the editor
1. Click Open once more and select an item. While holding shift, select another item and everything in that range should be selected.
1. Hold Ctrl/Command and click on another item and just that item should be selected or deselected.
1. Let go of any modifier keys and select something else not already selected and everything else should be deselected
1. Check that when no item is selected, the Delete, Rename, and Move buttons are grayed out.

## Serial
1. Once you are connected, enter a program into the editor with output such and printing a string and click "Save + Run".
1. You should see the output in the serial window.
1. Click on the serial window and press Ctrl+C for the REPL.
1. Enter some commands and run them.
1. While entering a command, try pressing backspace to delete some of the text you typed

# Bluetooth Workflow Testing

## Connection
1. Make sure the bluetooth device is in Bluetooth mode by pressing reset while the neopixel flashes blue.
1. Start with a clean page load.
1. If the connection dialog is not shown, click connect.
1. Click **Bluetooth**
1. Click Request Bluetooth Device
1. The device should connect and the connect dialog dismissed
1. Make sure the connect button changes to disconnect
1. Click disconnect and the device should disconnect
1. Click connect, then Bluetooth
1. Click Reconnect
1. The device should connect again

# Web Workflow Testing

## Connection from Website
1. Make sure the web workflow device is set up to connect (see [Learn Guide](https://learn.adafruit.com/getting-started-with-web-workflow-using-the-code-editor/device-setup)).
1. Start with a clean page load.
1. If the connection dialog is not shown, click connect.
1. Click **WiFi**
1. Instructions for connecting from the device should be displayed

## Connection from Device
1. Make sure the web workflow device is set up to connect (see [Learn Guide](https://learn.adafruit.com/getting-started-with-web-workflow-using-the-code-editor/device-setup)).
1. Note that only port 80 is currently working.
1. Navigate to **http://circuitpython.local/code/** (note the HTTP without the S and the ending slash).
1. Use the password you assigned in the settings file
1. The page should load, but appear like it is loading from the device itself.
1. A Current Device Info Dialog should be displayed with details about the device.

# USB Workflow

## Device with Built-in USB
Use a device such as the ESP32-S2 or ESP32-S3

### Connection through FSAPI for File Ops
Devices with built-in USB use the FileSystem API.

1. Make sure the USB device is connected and running CircuitPython.
1. Start with a clean page load.
1. If the connection dialog is not shown, click connect.
1. Click **USB**
1. Click **Connect to Device**
1. Click off the window or hit cancel
1. An error should appear that no Serial Port was selected.
1. Click Click **Connect to Device** again
1. This time, select the serial port of the device you want to test and click **Connect**
1. If you have previously selected a folder on a device, there will be a button that says something like "Use CIRCUITPY"
1. Click **Select a Different Folder**
1. Select the root of the device and click Select or OK
1. Click the **Use &lt;location&gt;** button
1. The dialog should automatically be dismissed
1. Make sure the connect button changes to disconnect
1. Click **disconnect** and the device should disconnect
1. Click **connect**, then **USB**, then **Connect to Device**, then **Use &lt;location&gt;**
1. The device should connect again

## Device without Built-in USB

Use a device such as the ESP32 or ESP32-C6

### Connection using Serial for File Ops
Devices without built-in USB use serial to send/receive files.

1. Make sure the USB device is connected and running CircuitPython.
1. Start with a clean page load.
1. If the connection dialog is not shown, click connect.
1. Click **USB**
1. Click **Connect to Device**
1. Click off the window or hit cancel
1. An error should appear that no Serial Port was selected.
1. Click Click **Connect to Device** again
1. This time, select the serial port of the device you want to test and click **Connect**
1. The dialog should automatically be dismissed
1. Make sure the connect button changes to disconnect
1. Click **disconnect** and the device should disconnect
1. Click **connect**, then **USB**, then **Connect to Device**
1. The device should connect again
