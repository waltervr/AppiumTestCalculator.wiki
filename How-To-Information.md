# Executing the Test

Assumptions:
- Android SDK is installed.
- ADB is configured on the Path environment variable.

Steps:
1. Connect the devices through ADB: We need to make sure the devices are connected before proceeding with the remaining configuration.

* Open a CMD
* Type _adb devices_ to confirm no devices are connected
* Connect any device to the computer.
* Type _adb tcpip 5555_, on confirmation, disconnect the device: This will allow the ADB to connect via IP to the devices instead of the via USB. Any device will work to make the change from USB to IP connection.
* Type _adb connect <deviceip>_ (repeat per device): If error, connect the device to the computer and execute the command again.
* Once all commands for connecting the devices are executed, type _adb devices_ to confirm all devices are connected.

2. Configure the Nodes (repeat configuration per node, changing the port and names).configuration file explanation:

`{
    "capabilities": [
        {
            "applicationName": "Samsung J3", -- This value doesn't need to match the actual device name, is for differentiation purposes 
            "browserName": "Samsung J3", -- This value doesn't need to match the actual device name, is for differentiation purposes 
            "platformName": "ANDROID",
            "maxInstances": 1
        }
    ],
    "configuration": {
        "cleanUpCycle": 2000,
        "timeout": 30000,
        "proxy": "org.openqa.grid.selenium.proxy.DefaultRemoteProxy",
        "host": "127.0.0.1",
        "port": 4723, -- Port of the device being connected in Appium
        "maxSession": 1,
        "register": true,
        "registerCycle": 5000,
        "hubPort": 4444, -- Port of the Grid
        "hubHost": "127.0.0.1" -- IP of the Grid
    }
}`

3. Run the Selenium Grid by running the following command in a cmd where the jar is located
java -jar selenium-server-standalone-<version>.jar -role hub
* Open localhost:4444/grid/console to confirm hub is running

4. Run nodes configurations with Appium
* Go to the Appium installation folder and open a cmd (Shift+Right Click -> Open command window here)
* Execute the following command per device
node.exe node_modules\appium\bin\appium.js --address 127.0.0.1 -p 4723 -bp 4724 -U <deviceip>:5555 --nodeconfig C:\Path\To\Device\Configuration\File\NodeConfigDevice1.json 

Where --address is the ip of the computer where appium is running, -p is the port of the device, -U the ip of the device and --nodeconfig configuration file created in step 2

5. Open the grid console in the browser to confirm the devices are connected
6. Execute the test cases

Here is an example of the commands above.

`node.exe node_modules\appium\bin\appium.js --address 127.0.0.1 -p 4723 -bp 4724 -U 192.168.2.198:5555 --nodeconfig C:\Users\Walter\Software\automation\appium\samsung_j3.json `

`node.exe node_modules\appium\bin\appium.js --address 127.0.0.1 -p 4730 -bp 4731 -U 192.168.2.233:5555 --nodeconfig C:\Users\Walter\Software\automation\appium\galaxy_tab.json`
