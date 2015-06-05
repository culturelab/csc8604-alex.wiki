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

