# Register a new Watson IoT Platform Organization to receive SensorTag Data
## Step 1 - Create a Internet of Things Platform Starter Boilerplate
screenshots
## Step 2 - Launch your new Watson IoT Platform instance
screenshots
## Step 3 - Create a sensortag1350 Device Type
* Turn to the Devices tab
* Add Device
* First you will need to create a "sensortag1350" Device Type (1)
![Add a new Device Type](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDeviceType.png?raw=true "WIoTP Add a new Device Type")
* Select to create a Device Type (2) not a Gateway Type
![Create new Device Type](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDeviceType-Create.png?raw=true "WIoTP Create a new Device Type")
* You must enter 'sensortag1350' as the name of your Device Type (3). Press the Next button (4)
![Name new Device Type](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDeviceType-Name-sensortag1350.png?raw=true "WIoTP Name a new Device Type")
* Press the Next button several times.
![Press the next button new Device Type](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDeviceType-Next.png?raw=true "WIoTP Device Type Next button")
![Press the next button 3 times](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDeviceType-Next3x.png?raw=true "WIoTP Device Type Next button")
![Done Device Type create](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDeviceType-Next3x.png?raw=true "WIoTP Device Type Done")
### Step 4 - Create a new DeviceID
* Now you are ready to create a new DeviceID. Select sensortag1350 as the Device Type for this new device.
![Add Device start](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDevice-Start.png?raw=true "WIoTP Device Create Start")
* Name your new DeviceID. For example - 'MunichIoTSensorTag1350'. You can give it any name.  Press the Next button.
![Add Device DeviceID](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDevice-DeviceID.png?raw=true "WIoTP DeviceID")
* Provide a device authentication token that you can remember. I used a long passphrase. Auto Generated tokens will be rather complex.
![Set Device Token](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDevice-DeviceToken.png?raw=true "WIoTP Device Token")
* Take a screenshot of the Device Summary.  This is last time you will see your auth token.
![New Device Summary](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/WIoTP-AddDevice-Summary.png?raw=true "WIoTP Device Summary")
### Step 5 - Add Watson IoT Platform Node to the Node-RED Palette
* By default the Internet of Things Starter app uses a different IoT input node. To install an additional Node-RED package, press the Menu in the upper right corner.  Press the 'Manage palette' menu option. Turn to the Install tab. Enter node-red-contrib-ibm-watson-iot and finally press the Install button.
![Add WIoTP Node via Palette](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/NodeRED-AddWIoTPNode-Palette.png?raw=true "Add node to palette")
### Step 6 - Configure Watson IoT Node to receive Munich SensorTag data 
* Locate the new Watson IoT node in your Input section of the Node-RED palette. Drag it to the flow. Double click on the node to Edit the Watson IoT node properties.  Click on the Pencil to launch the Configuration dialog.
![Add WIoTP Node](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/NodeRED-AddWIoTPNode.png?raw=true "Add WIoTP Node")
* Enter the device details from Step 5 above.  Press the Add button.
![Configure WIoTP Node](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/NodeRED-AddWIoTPNode-creds.png?raw=true "Configure WIoTP Node")
* Press the Done button.
![Configure WIoTP Node](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/NodeRED-AddWIoTPNode-creds-done.png?raw=true "Configure WIoTP Node")
## Step 7 - Register your Org to the Sprayer
* You are finally ready to register your Organization to the Munich Sub1GHz Device Sprayer.  Open the [SensorTag Registration](https://tisub1ghz.mybluemix.net/ui/#/2) page.  Add a new Org by providing your Org name, Device Type, Devide ID and Auth Token.  Press the SUBMIT button. A few seconds later, your Org will be added to the Active IoT Orgs table.
![Register Org to Sprayer](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/RegisterWIoTPOrg2Sprayer.png?raw=true "Register Org to Sprayer")
* If you need to delete this Org, select it from the center drop down and press the DELETE THIS ORG button. A few seconds later, your Org will be removed from the Active IoT Orgs table.
![Delete Org from Sprayer](https://raw.githubusercontent.com/wiki/binnes/Code_IoT/screenshots/DeleteWIoTPOrgFromSprayer.png?raw=true "Delete Org from Sprayer")