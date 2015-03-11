#### Raspberry PI Model A and A+ ####

*Model A(+)* has no wired ethernet connector and thus it's impossible to access it unless it is connected to a wireless network. To preconfigure the wireless network for a Model A you must use `writeimage.sh` with the `-n ssid:psk` argument.

The limited amount of RAM (compared to the Raspberry PI Model B & 2) can be a problem. In the default configuration, 128 MB are assigned to the GPU. With SMB & FTP services, video streaming and motion detection enabled, only 30-35 MB are left. Copying files over SMB or FTP will quickly use up this memory. Zipping images or creating timelapse movies will most likely generate an error, even if you reduce the GPU's memory to 96 MB (the minimum). However, if you only use live video streaming, the A+ works quite nice.