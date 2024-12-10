# Scanning and Connecting a Device Using Bluetooth Low Energy (BLE) for App Development


Bluetooth Low Energy (BLE) is a technological foundation for modern wireless communication. It is particularly used in applications requiring low power consumption and efficient data transfer. BLE is mostly seen in health-related devices, such as our Continuous Glucose Monitoring (CGM) app, fitness trackers, and other IoT applications. For the project, it was essential to understand how to implement BLE scanning and connection features to enable flawless communication between our mobile devices and the boards given to us. 


# Understanding BLE Scanning and Connection

BLE and Bluetooth are similar in the way that they are utilized on the same frequency spectrum, however, BLE is preferred because of the fact that it uses less energy and smaller bursts of data. Understanding the scanning and connection process process for BLE is crucial to comprehend how our app communicates with GlucoWizzard. The scanning process of BLE allows for mobile devices to discover peripherals that are nearby. These nearby peripherals reveal their accessibility via advertising packets. Inside of these packets consists of information such as the device’s unique identifier, name, and available services. These features are what makes the devices, like smartphones, locate and connect to specific peripherals. Next, the connection process immediately follows the scanning phase and ensures that there is a secure and smooth communication channel between the central and peripheral devices. Inside this step involves a handshake protocol that begins with the central device sending a connection request. The peripheral would then respond, providing a link for connection. After connection is secured, the devices could then exchange data using the Generic Attribute Profile (GATT) framework. GATT is used to help organize any and all data into attributes accessible through specific operations. 


# Steps for BLE Scanning and Connection in App Development


 - Here are the overall general steps in BLE Scanning and Connection in App Development. For a better understanding of how our communication system works, Abby also has a step-by-step process for that. All of these steps are done differently for Android and iOS. For our project we used Android, so I will be just focusing on the Android implementation in this paper. 

1 - The first step of this process is initializing Bluetooth in the App. Before scanning for BLE devices, our app needs to check whether or not Bluetooth is both enabled and accessible on the user’s device. This part involves requesting any Bluetooth permissions and verifying hardware compatibility. In Android, we used the bleManager to assist with this. 

2 - After ensuring Bluetooth is enabled and accessible, the scanning process can successfully take place. This is when any nearby BLE devices are searched for and located via the BLE devices that are broadcasting advertising packets. For Android, we used startDeviceScan and scanForPeripherals methods to handle all of the scan results. 

3 - As soon as the desired peripheral is found, a connection between the app and the peripheral is established. On Android, we wake up the connectedDevice method coming from the useBLE function. This is a very crucial part of the connection process and requires handling multiple states like connecting, connected and disconnected. These various states are communicated through callbacks. 

4 - After the connection is established and secure, the central device then discovers services and characteristics that the peripheral provides. The services' main function is grouping all the related functionalities, and then the characteristics portray specific data points. 

5 - The final step of the scanning and connection process is reading and writing data. This is where all of the data between the central and peripheral devices are exchanged. For our project we used the startStreamingData() and transmitData() functions which are both explained by Abby. As a closing note on this, this part of the process is where response codes are handled which ensures whether the data transfer was successful or not. 


# Pairing and Different Parties in BLE


The two different parties within our BLE communication protocol are the central device, an Android tablet, and the peripheral device, the communication board. The Android tablet initiates the connection and manages data exchange while the communication board sends the glucose readings in an energy-efficient manner. Pairing in BLE involves establishing a secure connection between the two devices using varying methods dependent on their capabilities and security needs. During this pairing, the two devices exchange keys for the possibility of further communication. If one party were to not respond, maybe a disconnection or timeout had occurred, then the whole pairing process fails, and re-initiation is required. This failure makes sure that security is maintained and allows for insecure connections to never occur. 


# Characteristics and Authentication in BLE


Characteristics in BLE are fundamental elements within the GATT framework previously talked about. They define how data is organized and exchanged between the Android tablet and communication board. The glucose readings the board communicates to the board are our characteristics, and typically each characteristic within BLE has different properties like read and write. Authentication in BLE is done through the pairing process and involves establishing a secure and trusted relationship within the Android tablet and communication board. In the authentication process is where we ensure that the devices involved are trustworthy and authorized. Once authentication is successful, a trusted connection is established, and any data that is exchanged will be encrypted to prevent interception. 


# Configurations for Plugins


```
    "plugins": [
      [
        "@config-plugins/react-native-ble-plx",
        {
          "isBackgroundEnabled": true,
          "modes": [
            "peripheral",
            "central"
          ],
          "bluetoothAlwaysPermission": "Allow $(PRODUCT_NAME) to connect to bluetooth devices"
        }
      ]
    ],
```

The first part of setting up communication for our app was configuring the plugins. We used the react-native-ble-plx library which is an ideal BLE library for React Native. The plugins array is a configuration block frequently used in Expo. We used it to incorporate and design the behavior of the specific plugins we wanted. Using our plugin of react-native-ble-plx allowed us to fully integrate BLE functionality within our app. This plugin ensured that any necessary BLE configurations were added during the building process. For a Continuous Glucose Monitoring app, it is imperative that we have persistent BLE connectivity, as we need consecutive and consistent glucose readings. Setting isBackgroundEnabled to true lets this happen as it allows our app to continue scanning for and interacting with BLE devices while running. As previously mentioned, our communication protocol involves both a peripheral and a central device. These are established here in “modes,” where the peripheral allows the app to act as a BLE peripheral, broadcasting to central devices and vice versa for central. Lastly, bluetoothAlwaysPermission is included to alert the user and send a message. This occurs when our app requests permission to always use Bluetooth, even when the app isn’t in use. This part of the code is very important to our app as it is designed to ensure that our app is correctly implemented for using BLE all the time while also communicating the required permissions to the user.  


# Permissions for API level 31 and Above

```
  const requestAndroid31Permissions = async () => {
    const bluetoothScanPermission = await PermissionsAndroid.request(
      PermissionsAndroid.PERMISSIONS.BLUETOOTH_SCAN,
      {
        title: "Scan Permission",
        message: "App Requires Bluetooth Scanning",
        buttonPositive: "OK",
      }
    );
```

The next step of the communication design was creating a new file called useBLE.ts where we created interfaces and requested permissions for Android on API Level 31 and above. This has to occur because additional Bluetooth related permissions are required due to enhanced privacy and security features. We establish the requestAndroid31Permissions, an asynchronous function that takes care of the permission request process. Inside of the function, we use PermissionsAndroid.request to request the BLUETOOTH_SCAN permission. This specific permission is needed for scanning all Bluetooth devices for modern versions of Android. Afterwards, we needed to give feedback to the user. The “title” field holds the value of “Scan Permission” as we need to alert the user that the app requires bluetooth scanning, which is displayed to the user via the “message” field. We confirm this permission by setting the “buttonPositive” field to OK ensuring everything went as expected. The const bluetoothScanPermission stores the result of this interaction and indicates whether or not the permissions have been accepted by the user. The purpose of this function is to make sure our app complies with Android’s runtime permissions model and improves user transparency as it provides exactly what the app is doing and needs. 


```
    const bluetoothConnectPermission = await PermissionsAndroid.request(
      PermissionsAndroid.PERMISSIONS.BLUETOOTH_CONNECT,
      {
        title: "Connect Permission",
        message: "App Requires Bluetooth Connecting",
        buttonPositive: "OK",
      }
    );
```

After successfully scanning for our device, we needed to address the permissions for securing a connection. Incorporating this is necessary since specific permissions are required to manage the connections to Bluetooth devices running on Android 12 and higher. In the code, we use PermissionsAndroid.request to request the BLUETOOTH_CONNECT permission. BLUETOOTH_CONNECT is a mandatory permission because it initiates and holds the Bluetooth connections with devices on Android. Again, we have to define the title, message, and buttonPositive fields to communicate with the user. The “title” field holds the value of “Connect Permission” and communicates with the user that the app requires bluetooth connecting which is sent via the “message” field. Again, we ensure that this exchange went as expected by verifying it with the “buttonPositive” field. We previously defined the bluetoothConnectPermission to store the result of the user’s decision of either granting or denying these permissions. This block of code ensures that our app can establish and maintain Bluetooth connections by requesting permission by the user. This has to happen for all apps that interact with Bluetooth Low Energy, complying with Android’s permissions model. 

```
    const fineLocationPermission = await PermissionsAndroid.request(
      PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION,
      {
        title: "Fine Location",
        message: "App Requires Fine Location",
        buttonPositive: "OK",
      }
    );
```

Lastly of the permissions for Android API level 31 and above was the fine location permission as our app requires to scan for outside BLE devices. We use PermissionsAndroid.request to request the ACCESS_FINE_LOCATION permission. This allows our app to learn the user’s exact location which is necessary to scan for nearby BLE devices. Similarly to the previous two Android permissions, we define our title, message, and buttonPostive fields. We express to the user that we need their precise location in the message field and then specify the text “OK” for the confirmation button. Lastly, the variable fineLocationPermission returns back to our app the result of whether or not the user has accepted the given permissions. This is a mandatory permission and is needed for all apps using BLE scanning as the ability to discover BLE devices is considered by Android to have potential implications for determining the user’s location. Thus, we use ACCESS_FINE_LOCATION to ensure the interaction with BLE devices while complying with Android and React Native. 


# Normal Permissions

```
  const requestPermissions = async () => {
    if (Platform.OS === "android") {
      if ((ExpoDevice.platformApiLevel ?? -1) < 31) {
        const granted = await PermissionsAndroid.request(
          PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION,
          {
            title: "Location Permission",
            message: "Bluetooth Low Energy requires Location",
            buttonPositive: "OK",
          }
        );
        return granted === PermissionsAndroid.RESULTS.GRANTED;
      } else {
        const isAndroid31PermissionsGranted =
          await requestAndroid31Permissions();

        return isAndroid31PermissionsGranted;
      }
    } else {
      return true;
    }
  };

```

After handling the Android API level 31 and higher permissions, it was necessary to do the normal permissions. This code block represents a function that handles permission requests for Bluetooth Low Energy functionality in our app. The function we defined as requestPermissions is asynchronous and both determines and requests the necessary permissions for proper BLE operation based on our platform, Android. We verify that the user is indeed running Android in the next line returning true if they are, and then assuming no other permissions are needed if they are running iOS. It was important to next check the version of Android the user is using since if the API level is below 31 it has to request ACCESS_FINE_LOCATION. This is due to the fact that BLE scanning requires location permissions on Android versions lower than this. We use PermissionsAndroid.request to show the user what we need and then return a PermissionsAndroid.RESULTS.GRANTED if the user agrees. If the API level is 31 or higher than the function calls requestAndroid31Permissions() to handle any other additional permissions such as BLUETOOTH_SCAN or BLUETOOTH_CONNECT. When the user makes their decisions to either accept or reject the permissions, we return either true or false and this result is the deciding factor as to whether or not the BLE scanning and connecting process will take place. Lastly, if the user isn’t using Android, we skip over all the steps and simply return “True” as BLE permissions probably wouldn’t require handling on those platforms like iOS. The purpose of this function is to ensure that our app requests the necessary permissions for BLE dependent on what versions and platforms the user is using. In doing so, we are able to handle permissions dynamically and make sure that the app is consistent and functional across different API levels.  


# scanForPeripherals()

```
  const isDuplicteDevice = (devices: Device[], nextDevice: Device) =>
    devices.findIndex((device) => nextDevice.id === device.id) > -1;

  const scanForPeripherals = () =>
    bleManager.startDeviceScan(null, null, (error, device) => {
      if (error) {console.log(error);  
      }
      if (device && device.name?.includes("GlucoWizard")) {
        setAllDevices((prevState: Device[]) => {
          if (!isDuplicteDevice(prevState, device)) {
            return [...prevState, device];
          }
          return prevState;
        });
      }
    });
```
In order to scan for Bluetooth Low Energy peripherals using React Native we incorporate a BLE manager. The BLE manager handles the scanning process, filters out devices by their title and ensures that no duplicate devices are added to the list of possible connections. Breaking down the isDuplicateDevice function, the purpose of it is to check if a certain device is already in a list of discovered devices. It does this by taking an array of devices previously discovered and a nextDevice, and then searches the array to see if a device has the same id as nextDevice. It would then return true if it does, ruling out any possible connection and false if not. For the scanForPeripherals function, its purpose is to initiate BLE scanning and process the discovered devices. It does so by firstly calling BleManager.startDeviceScan() to begin the scan. We pass parameters (null, null) to indicate that no filters are applied, and all potential devices will be scanned. We give out errors if there are errors during the scanning process and then filter the devices. In this case, we included our device name, GlucoWizzard to connect with the boards given to us. Preventing duplicates is a big part of the function as setAllDevices updates the list of devices and also checks whether or not the device has already been added. We use prevState if the device isn’t a duplicate and keep the state unchanged if there is a duplicate. This function is part of the traditional BLE implementation to dynamically discover peripherals that match certain criteria, in our case a target device “GlucoWizzard,” while ensuring that no redundant data is stored. 


# Comparing Android vs. iOS Permissions 

BLE permissions differ between Android and iOS in structure, management, and enforcement, which reflects their unique approaches regarding privacy. For Android, BLE permissions are granular and have features such as scanning, connecting, and advertising requiring distinct permissions such as BLUETOOTH_SCAN and BLUETOOTH_CONNECT. Location permissions were previously tied to BLE scanning, however, Android 12 disconnected them unless location data was inferred. Furthermore, Android enforces stricter rules for background BLE use. These permissions are requested during runtime in which the users need to grant consent via multiple prompts. On the other hand, iOS permissions are unified under NSBluetoothAlwaysUsageDescription with optional location permissions. BLE scanning on iOS doesn’t require location access unless a certain functionality mandates it. Android provides finer control but does come with larger complexity with background restrictions and runtime declarations. In contrast, iOS is simpler and requires setup for advanced use. This being said, it is evident that Android is more secure and provides greater configurability while iOS prioritizes simplicity. 












