Welcome to the ioBroker.selverf wiki! WIP

# Prerequisites

- This Adapter needs a "Selve Commeo USB-RF Gateway"
- The gateway needs to be set up with the corresponding tool from Selve: [English version](https://www.selve.de/en/Service-downloads/Software/) [German version] || (https://www.selve.de/Service-Downloads/Software/)

# Connecting the adapter with the USB-Gateway (LINUX)

1. Do not connect the USB-Gateway yet
2. In the terminal use the command: "ls -la /dev/serial/by-id/"
3. Connect the USB-Gateway with your device, on which ioBroker runs
4. In the terminal use the command: "ls -la /dev/serial/by-id/" a second time
5. There should be a new entry with an id like "usb-FTDI_FT230X_Basic_UART_XXXXXXXX-if00-port0". The complete path for this id would be "/dev/serial/by-id/usb-FTDI_FT230X_Basic_UART_XXXXXXXX-if00-port0"
6. Enter the complete path in the adapter instance configuration

# Usage

After entering the correct path and starting the instance no further configuration is required. WIP
