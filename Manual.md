# Port settings

* Select the COM port (click refresh if needed)
* The default baud rate is 115200 (Grbl v1.1)
* Press "Connect" button to start (or "Disconnect" to close connection)

By default the machine is in "Alarm" state.
Home the machine (Home button) or unlock the machine (Reset/Unlock buttons) if homing is not available in Grbl settings.
Laser, Jogging, File and Grbl settings windows are now available.

# Machine control
* Home : start homing the machine.
* H1 & H2 : two pre-defined positions (set by G28.1 and G30.1 in Grbl settings window).
* Pause/Resume: stop/restart sending g-code data.
* STOP : reset the machine.
* Unlock the machine after a reset (position is unknown if alarm is triggered).

# Console
* Shows sent/received data. If verbose is selected it shows machine state and settings. Only the fifth last commands are shown.
* Clear : clear console data and G-code file.

# Jogging
## Send data
* Send : send manually command line (example G1 X10 Y-5 F300) or use Macros M1, M2, M3 and M4 to store lines of commands.
## Jog
* Move X & Y
* Select speed (max 2000) and steps.
* Select keyboard to use keypad: Home position is <5> and arrows to move (<1><2><3><4><6><7><8><9>).
* Select metric (or inch).
## Laser
* Power ON/Off (Only 2500 mW laser is available)
* Power in % (100% = 2,5 Watts)

# File
## G-Code file
* Load file (extension .txt, gcode, ngc, nc and cnc)
* Gcode is edited in textbox.
* Start/Pause/Stop sending file (transfer speed = slow, normal, fast and Ultrafast).
* Total lines, buffer state, progress bar and total time.

Status report mask should be to get buffer state for a better control of transfer file.

# Settings
## Command
* Grbl Real time and settings commands
* Grbl version and build information
## Setting
* Refresh : show settings (command $$).

Change settings by using "send" button (ex $10=3).