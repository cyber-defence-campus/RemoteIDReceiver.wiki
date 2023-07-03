# Installation on Raspi 4
The system was tested on a Raspberry Pi 4, therefore, installation instructions are provided for this. It is intended to be used with any Linux distribution. The installation requires the following:
- a Device to read SD-cards (e.g., Laptop)
- a Raspberry Pi 4
- Raspberry Pi Imager [download link](https://www.raspberrypi.com/software/)
- working internet connection (e.g., WLAN)
- WLAN adapter with promiscous/monitor mode capabilities

**Note:** This installation instruction was written using version 1.7.5 of the 
Raspberry Pi Imager for Windows.

## Steps
1. Start Raspberry Pi Imager
2. Install OS Lite 64 bit on SD-card with the following settings:
   - set hostname: `<host>`
   - enable ssh (use pw authentication for simplicity)
   - set username and password: `<user>, <pw>`
   - configure Wireless LAN: `<ssid>`
   - (optionally) set locale settings: `<timezone> and <keyboard layout>`
3. Insert SD into Raspberry Pi 4
4. Connect Raspberry Pi 4 to power (compatible power source)
5. Connect your machine to same WLAN as Raspberry Pi 4
6. Connect to Raspberry Pi 4 via ssh (may take a few minutes for raspi to be connected with wlan and be ready)

    ```bash
    ssh <username>@<host>.local / <pw>
   ```
7. Download code from this Repository
8. Execute install script with

    ```bash
    sudo sh install.sh
   ``` 
   OR make install script executable and run it with 
    ```bash
   sudo ./install.sh
   ``` 
   (This step requires a working internet connection)

After the installation script is through, the application should be 
available via < host >.local in the browser.