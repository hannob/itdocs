# Spin-down external HD

`udisksctl power-off -b [device]`

See also: http://linuxfocus.org/~guido/scripts/spin-down-usb-hard-drive-linux.html

Alternatively, spin-down can be achieved with:

`hdparm -y [device]`

# Check USB speed

`lsusb -t`

Shows speed of connected devices. Reasonably modern external USB HDs usually support at
least 5000M ("SuperSpeed").
