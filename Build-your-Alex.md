# Wiring up the bowels
See the [Hardware](https://github.com/culturelab/csc8604-alex/wiki/Hardware) page for the list of hardware that is needed to build the teddy. The general connection overview is as follows:
<img src="https://openlab.ncl.ac.uk/publicweb/alex/assets/Connection.png" width="600px" />

### Connecting the display
The display comes with an HDMI bridge between Raspberry Pi and an on-board connector.
<img src="https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/Display1.JPG" width="600px" />

Align the Raspberry Pi and display so that the HDMI connectors are aligned and join them with the HDMI bridge.

<img src="https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/Display2.JPG" width="300px" /><img src="https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/Display3.JPG" width="300px" />

### Connecting the camera
The camera comes with a jumper wire cable of random colours.
<img src="https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/Camera1.JPG" width="600px" />

Connect it to the display connector as specified in the following table:

| Display | Camera |
| ------- | ------ |
| CE0     | CS     |
| MI      | MOSI   |
| MO      | MISO   |
| SCK     | SCK    |
| GND     | GND    |
| **3.3V** | **5V** |
| SDA     | SDA    |
| SCL     | SCL    |

**Important notes:**

1. Note that the camera must be powered from the 3.3V power, as it communicates with the Raspberry Pi and could otherwise potentially damage the board inputs.

2. MI is MOSI and MO is MISO. Either this is an error in labelling or they are the first and last letters.

### Connecting the RFID
The RFID module is separate from the RFID antenna and they need to be soldered together.
<img src="https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/Rfid1.JPG" width="600px" />

Connect it to the display connector as specified in the following table:

| Raspberry Pi | Display | RFID | Antenna |
| ------------ | ------- | ------ | --- |
| GPIO27 | P2     | RST     | D13 |
| GPIO22 | P3     | TAGF    | D11 |
| 5V | 5V | VCC | 5V |
| Ground | GND | GND | GND |

**Important notes:**

1. The RFID seek for tag command does not work unless powered by 5V power supply, so use 5V for this module.

2. Due to the TTL logic, the TAGF to P3 must be connected through a 1K resistor to interface the Raspberry Pi.

# Deploying the device code
1. Deploying the code requires Windows 10 build 10069 or newer and Visual Studio 2015 CTP 5 or newer. Copy of the Windows can be obtained for free at http://preview.windows.com/, copy of Visual studio at https://www.visualstudio.com/.
2. Follow the [Getting Started](http://ms-iot.github.io/content/en-US/win10/SetupRPI.htm) guide to install Windows IoT core on the Raspberry Pi.
5. Use PowerShell to configure the device according to [this guide](http://ms-iot.github.io/content/en-US/win10/samples/PowerShell.htm). We will assume the device's hostname is `alex`.
3. Open the solution in Visual Studio and make sure `ARM` configuration and `Remote Machine` targets are selected.
![](https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/VsConfig.PNG)
4. Deploy the project either by starting a debugging session or using `Build | Deploy Solution` menu. If you are asked for the remote machine details, use the device's hostname and no authentication.
![](https://openlab.ncl.ac.uk/publicweb/alex/assets/Guide/RemoteMachine.png)
6. Use `iotstartup add Alex` to register the deployed application for startup.
7. Restart the device and enjoy the tasks.

# Running the web server on Raspberry Pi
1. Download Apache web server: `sudo apt-get install apache2`
2. Download PHP server: `sudo apt-get install libapache2-mod-php5`
3. Download subversion: `sudo apt-get install subversion`
4. Navigate to web server root: `cd /var/www`
5. Get the web site: `sudo svn checkout https://github.com/culturelab/csc8604-alex/trunk/web`
6. Navigate to the web site root: `cd web`
7. Create the folder for content: `sudo mkdir contents`
8. Allow the web site to store the content there: `sudo chmod 777 contents`
9. Test in web browser! `http://alex-pi/web`

