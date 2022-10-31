## Running software tests
To test the command handling without the UART stuff, use `cargo test --features mock`.

This "mocks" the hardware and uses the testing framework.

## Setting up the logic analyzer
Install WaveForms on your laptop ([digilent.com](https://digilent.com/shop/software/digilent-waveforms/download))

Hookup the analog discovery thingy to power and your laptop.

Connect cable 0 to Pin 15 (UART TX) of the dev board and cable 1 to Pin 14 (UART RX).

Open WaveForms and select the `Protocols` thing. Select the `UART` tab.

Set the baudrate to 115200.

Switch to the `Send & Receive` tab and enable Receiving.

## Running automated hardware tests
Soon to be done

## Running the scheduler

Hook up the blue dev board to a monitor/keyboard/mouse. Use a USB stick to transfer the aforementioned executable to the Desktop (overwrite existing). Open a terminal and enter

`cd ~/Desktop`

`chmod +x STS1_EDU_Scheduler`

`sudo ./STS1_EDU_Scheduler`

(su password is `raspberry`)


## Sending packets to the EDU

### Creating pack files
In order to wrap data into the CEP Packets, write stuff in `tests/raspberry_tests.rs` (examples provided).

Then use `make packs` to build them.

### Sending pack files
In WaveForms `Send & Receive` tab, click on the `send file` icon next to the send button.

Change the File type from `Text File (*.*)` to `Binary File (*.*)`!

Select the appropriate pack file