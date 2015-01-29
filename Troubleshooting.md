### No User Interface On Monitor ###

motionPie will never display anything useful on your monitor. It is meant to only be used from a web browser. The ugly text that appears on the monitor is actually useful when debugging motionPie. Most users should ignore it.

### Raspberry PI Model A ###

*Model A* has no wired ethernet connector and thus it's impossible to access it unless it is connected to a wireless network. To preconfigure the wireless network for a Model A you must use `writeimage.sh` with the `-n ssid:psk` argument.

### System Continuously Rebooting ###

The system will reboot whenever something goes wrong (i.e. disconnected from network, software hangs or kernel crashes). This is accomplished using the hardware watchdog as well as software watch scripts. It is therefore possible that the system enter an indefinite reboot loop if, for example, the network is misconfigured. Invoking `writeimage.sh` with `-w` when writing the image disables rebooting when wireless connection issues are encountered.

### Date & Time ###

NTP is used to synchronize the system time, so an Internet connection is required. Initial date is set upon each boot and uses HTTP instead of NTP for faster boot. The local time is established by the time zone setting in the web UI.

### Shell Access ###

If you connect a monitor and a keyboard to your PI, you'll be prompted to login in the text console. `root` is the username and the password is your administrator's password that you had configured in the UI. If you haven't configured it (i.e. you left it empty), the password is the serial number of your PI unit. Don't worry, the serial number is part of motionPie's hostname and will appear as part of the welcome banner when you're prompted for a password.

You can also log into your motionPie using ssh or putty. It listens on the standard 22 port, unless you tweaked the system otherwise.

As an alternative, you can log in on the serial port of your PI. Just connect it to your PC's serial port and use your favorite serial terminal program to log in. The serial port is configured as 115200 8N1.
