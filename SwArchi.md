# Software Architecture

## Main loop

is implemented in index.ts. This creates all resources and handles inputs and stuff.

## Extend to other devices

There is an abstract class Device.
Actual Devices can be implemented in subclasses. The main loop will only access functions in Device so that in can be exchanged to other derivates. However, the UI does not yet allow to choose a different device.

## Other file formats

In theory other file types might be implemented by subclassing the Parser class. Not much effort was made to think this through.
