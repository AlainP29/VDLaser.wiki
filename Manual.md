# Port settings:

* Select the serial port (click refresh if needed)
* The default baud rate is 115200
* Press "Connect" button (or "Disconnect" to close connection)

The machin is in "Alarm" state.
Home the machin (button Homing).
Laser, Jogging, File and Grbl settings windows are now available.

# Machine control:
* Home : start homing the machine.
* Two pre-defined positions set by G28.1 and G30.1 in Grbl settings.
* Pause/Resume: stop/restart sending g-code file.
* STOP to RESET the machine.
* Unlock the machine after a reset.

# Data console
* Shows lines sent and received + machine state if Verbose is selected.
* Clear data button

# Jogging
## Send data
* Send data: send command line (example G1 X10 Y-5 F300) or use Macros to store lines of commands
## Jog controle
* Select speed and step and move X,Y
* Select keyboard to use keypad: Home <5>
## Laser
* Power ON/Off (Only 2500 mW laser is available)
* Power in % (100% = 2500mW)

# File
## G-Code file
* Load file (extension .txt, gcode, ngc, nc and cnc)
* Gcode is edited in textbox
* Start/Stop sending file (transfer speed = slow, normal and fast)
* It shows the number of remaining and sent lines + progress bar

# Grbl settings
## Command
* Grbl Real time and settings commands
## Infos
* Grbl build information
## Setting
* First refresh and then load Grbl settings of Arduino

# Laser image
* Load image (not in yet)