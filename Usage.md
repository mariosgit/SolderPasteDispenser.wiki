# Usage

### Load a gerber file

Find a gerber file containing the solder pads, these might be named "TopPaste" or "Silk" or "Adhesive"... just find the gerber with the best solder pads in it.

Just drop it anywhere or use the top left upload button. All data is handled locally by your browser, no uploads to servers, no copying.

### And then...

#### Select pads

Click somewhere or drag over some pads, the selected pads highlight with purple crosses. The Lower left corner has a larger cross, this is used for single operations like "set zero".

#### Connect to the dispenser

Plug the dispenser into a USB port.

In the right panel you find a button "connect" or a list of devices with connect buttons. Click It! You might be asked to select a serial device. You may need to allow usage of serial devices.

In the lower right you should see some commands running through and the dispenser does a homing run.

#### Move the syringe

At the top of the left panel you find areas with white lines, labeled "xy" and "z". Move the mouse over these shows you the coordinates to move relative to current position. Then you click it will start to move. You can hold down shift for more precise movements.

#### Zero

You need to align the device zero coord with your pcb.

1. Move the syringe or the PCB on the dispenser device, such that the syringe is exactly aligned with one of the pads on your PCB - all dimensions including Z - the syringe should almost touch the PCB pad.
2. Select the same PAD in the loaded gerber (highlight with the big cross). Then right click and click on "set zero"

The zero position will be marked with a big black cross.

### UI

Left side has a ToolBar with some common function.

Right side has a sidebar which can be hidden. To open it use top right button.

Context Menu - right click.

#### Toolbar Buttons

* Recenter - places the gerber in the center of the view.
* Rotate - rotate the gerber.

#### Sidebar

This contains device controlls. Each Section can be toggled on/off.

#### Context Menu

##### Marlin

Contains Controls for a Marlin 3DPrinter - controls are visible after connecting

##### Device

Here you can connect to the serial port. Also send command lines out, see stuff coming in over serial.

### The View

You can drag around using the middle or right mouse button. Zoom with the scroll wheel.

