## Disable serial console

In order for the UART to work, the serial console needs to be disabled. To do it, run:

`sudo raspi-config` -> `Interface...` -> `Serial` -> login shell via serial? `No` -> Enable UART hardware? `Yes`

## Remapping UART pins
As the EDU uses different pins for UART than the default ones, they need to be remapped. To do this, edit the `/boot/config.txt` file. Add the following line and reboot.
```
dtoverlay=uart0,txd0_pin=32,rxd0_pin=33,pin_func=7
```

## Pinout
<table>
  <tr>
    <th>Function</th>
    <th>Pin CM</th>
    <th>GPIO</th>
    <th>note</th>
  </tr>
  <tr>
    <td>EDU_SPI_CS3</td>
    <td>57</td>
    <td>GPIO16</td>
    <td>SPI Bus from the EPS to the EDU to communicate the sensor values from the EPS to the EDU, EDU is the Master, CS3 is TBD</td>
  </tr>
  <tr>
    <td>EDU_SPI_CS2</td>
    <td>59</td>
    <td>GPIO17</td>
    <td>SPI Bus from the EPS to the EDU to communicate the sensor values from the EPS to the EDU, EDU is the Master, CS2 is TBD</td>
  </tr>
  <tr>
    <td>EDU_SPI_CS1</td>
    <td>63</td>
    <td>GPIO18</td>
    <td>SPI Bus from the EPS to the EDU to communicate the sensor values from the EPS to the EDU, EDU is the Master, CS1 is TBD</td>
  </tr>
  <tr>
    <td>EDU_SPI_MISO</td>
    <td>65</td>
    <td>GPIO19</td>
    <td>SPI Bus from the EPS to the EDU to communicate the sensor values from the EPS to the EDU, EDU is the Master</td>
  </tr>
  <tr>
    <td>EDU_SPI_MOSI</td>
    <td>69</td>
    <td>GPIO20</td>
    <td>SPI Bus from the EPS to the EDU to communicate the sensor values from the EPS to the EDU, EDU is the Master</td>
  </tr>
  <tr>
    <td>EDU_SPI_CLK</td>
    <td>71</td>
    <td>GPIO21</td>
    <td>SPI Bus from the EPS to the EDU to communicate the sensor values from the EPS to the EDU, EDU is the Master</td>
  </tr>
  <tr>
    <td>EDU_Boot_Pin</td>
    <td>27</td>
    <td>GPIO8</td>
    <td>Pin used by the EDU to switch between potential boot systems. The COBC can set this pin, the EDU just consumes it.</td>
  </tr>
  <tr>
    <td>EDU_HEARTBEAT</td>
    <td>52</td>
    <td>GPIO34</td>
    <td>-</td>
  </tr>
  <tr>
    <td>EDU_UPDATE</td>
    <td>54</td>
    <td>GPIO35</td>
    <td>Connection to inform the COBC that the EDU wants to communicate with the COBC</td>
  </tr>
  <tr>
    <td>EDU_EN</td>
    <td>-</td>
    <td>-</td>
    <td>Used to enable the EDU module, pulling it to low enables the EDU</td>
  </tr>
  <tr>
    <td>UART_COBC_EDU_RX</td>
    <td>46</td>
    <td>GPIO32</td>
    <td>Used for communication between COBC and EDU, RX from COBC</td>
  </tr>
  <tr>
    <td>UART_COBC_EDU_TX</td>
    <td>48</td>
    <td>GPIO33</td>
    <td>Used for communication between COBC and EDU, TX from COBC</td>
  </tr>
</table>

