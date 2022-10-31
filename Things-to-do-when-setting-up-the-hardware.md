## Disable serial console

In order for the UART to work, the serial console needs to be disabled. To do it, run:

`sudo raspi-config` -> `Interface...` -> `Serial` -> login shell via serial? `No` -> Enable UART hardware? `Yes`