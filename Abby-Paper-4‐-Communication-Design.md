Continuous Glucose Monitors have enabled a more proactive approach to managing diabetes. Unlike traditional methods such as the finger prick test, CGMs provide users with continuous data allowing them to make timely decisions about their glucose levels. A crucial aspect of the CGM system is their ability to seamlessly communication data between the sensor, the processing unit, and an application on an external device such as a smartphone, iPad, or tablet. This communication process is the center of the GCM system, ensuring accurate and timely glucose level readings are delivered to the user. This paper will focus on the overall design of the Glucowizzard™ and its communication system, as well as how to optimize the communication process.

# Overview of the CGM System Design
The Glucowizzard™ is a small, needle-implantable glucose sensor which is wirelessly linked to a proximity communicator interfacing with a smart device. The Glucowizzard™ is inserted just under the skin where it uses an electrochemical sensor to detect glucose levels.
 
<img width="461" alt="Screenshot 2024-11-23 at 6 13 52 PM" src="https://github.com/user-attachments/assets/b24e58d7-71de-4684-b2ea-042fba274650">

Embedded into the circuitry of the glucose sensor is a current-to-frequency converter which converts the glucose levels into a raw proportional frequency signal. Using electromagnetic radiation in the form of light, this raw frequency is transmitted to the proximity communicator which lies on top of the skin, directly above the implanted glucose sensor. More specifically, once the glucose levels are converted into a raw frequency signal, this frequency signal is used to modulate the light emitted by an LED, which is then received in photodiodes attached to the proximity communicator.  

<img width="586" alt="Screenshot 2024-11-23 at 6 14 04 PM" src="https://github.com/user-attachments/assets/7ac0cd5e-e87b-4fce-93da-6854e47199b1">


Then, the proximity communicator decodes the light signal back into its original glucose level form and stores this value in a file. The data is stored in a tuple format including the timestamp of when the reading was taken, the glucose level value, and the battery life of the proximity communicator. These tuples of data are stored for up to a week before being erased. The proximity communicator is connected via Bluetooth Low Energy (BLE) to an external device such as a smartphone, Ipad, or tablet. The proximity communicator is able to transmit the glucose level readings to the smart device in which the data is stored in a database and displayed in the form of a graph for the user to view and monitor.

# Main Modules
For designing this CGM system, we split up the system into 3 main modules:
1. Front End Development
2. Communication Protocols
3. Data Management

### Front End
The front end team, consisting of Katie Bergstrom and Ashik Samin, is responsible for the design and implementation of the visual aspects of the application. They are working on organizing the navigation of the application, the login system, and the visual display of the glucose readings on a graph. The front end team has to interact with the data management team to pull data from the database in order to graph a certain time range of glucose readings.

### Communication Protocols
The communication protocols team, consisting of Abby Horning and James Kiernan, is responsible for setting up and implementing BLE protocols. They are working on the scanning, pairing, and authentication between two bluetooth devices, as well as how to transmit and receive data between those two connected devices. Their work ensures that data is transferred and received efficiently and securely. The communication protocols team has to interact with the front end team to set up buttons allowing the user to connect the application with their proximity communicator as well as transmit codes from the application to put the proximity communicator in different modes such as alignment mode or streaming mode. The communication protocols team also has to interact with the data management team to store the received data in the database.

### Data Management
The data management team, consisting of Alina Sigdel and Santiago Vasquez, is responsible for handling and storing all data. They are working on building a database that can store a couple weeks worth of glucose readings. Their work ensures that data is properly stored in a way that it can be easily accessed by other modules in the application as well as ensures the data shared between the application and the proximity communicator are consistent and up-to-date. The data management team has to interact with the communication protocols team to add the received data into the database. They also have to interact with the front end team to display the stored data on a graph for the user to see.

# Bluetooth Low Energy (BLE)
Bluetooth Low Energy is a wireless communication designed for short range, low-power data transmission. BLE specifically targets applications that require ultra-low power and efficient connectivity, such as wearable healthcare devices, allowing these devices to run on small batteries for months at a time. Data communication in BLE uses a low energy radio to periodically send out signals in short bursts. A typical BLE case includes periodically turning on the radio, transferring or receiving a few bytes of data, and then turning off the radio and going back to sleep. This contrasts Classic Bluetooth use cases in which the radio is constantly on.

## Classic Bluetooth vs Bluetooth Low Energy (BLE)
BLE and Classic Bluetooth were both designed for wireless communication, but each targeted at different markets. Classic Bluetooth was designed for continuous connection, making it better for streaming applications like audio streaming and file transfers. Classic Bluetooth can handle large amounts of data, but it also consumes a lot of power. On the other hand, BLE was designed for low power consumption and is tailored for applications that require small, periodic data transfers. Additionally, Classic Bluetooth has a longer range of communication distance because it uses more power. The main differences between BLE and Classic Bluetooth are in power consumption, data throughput, and communication range.

## Advantages of BLE for CGMs
1. **Low Power Consumption**: The Proximity Communicator requires an extended battery life because its sensors need to operate for weeks on small batteries. BLE helps to extend this battery life and minimize the time needed to recharge or replace the Proximity Communicator.
2. **Low Latency**: BLE is designed for low-latency communication, meaning the system minimizes the time taken for data to travel between the Proximity Communicator and the application. This allows for the glucose readings to reach the smart device almost immediately after being read from the sensor.
3. **Compact and Cost-Effective**: BLE hardware modules are small and inexpensive. Because of the compact design of the Proximity Communicator, small hardware is necessary in order to fit the design size, and low cost hardware pieces are always a benefit.
4. **Efficient Data Transfer**: BLE supports small, periodic data transmissions which are ideal for glucose readings. The CGM is generating readings every 3 minutes, thus the radio only needs to be turned on periodically to transmit the readings from the Proximity Communicator to the smart device.
5. **Compatibility**: BLE is supported by almost all smartphones, tablets, and Ipads, making the CGM compatible with almost any smart device. This allows for seamless integration between the app and the Proximity Communicator.

## Limitations of BLE for CGMs
1. **Limited Data Throughput**: While BLE is sufficient for sending small amounts of data like periodic glucose readings, it may struggle with transmitting larger amounts of data like diagnostic logs or firmware updates.
2. **Range Limitations**: Because BLE has a limited range, if the smart device is not within range of the Proximity Communicator, it will cause gaps or delays in the CGM readings.
3. **Connection Stability**: BLE connections can occasionally disconnect due to environmental factors, movements, or range issues. Interferences with the connection can also cause gaps or delays in the CGM readings.

# Overview of the Communication System
The communication between the Proximity Communicator and the medical application on a smart device is the backbone of the CGM’s functionality. There are seven steps in this communication system that are all necessary for seamless communication:

> **Step 1:** Turn on the Proximity Communicator and launch the medical application on a smart device.

> **Step 2:** Ensure that Bluetooth is enabled on the medical application and use BLE to scan for the Proximity Communicator and pair it with the application.

> **Step 3:** Initialize the Alignment Mode from the application. Once the Proximity Communicator receives the request for alignment from the application, it will initiate the alignment with the implanted sensor and send a “Done Signal” to the application when completed.

> **Step 4:** Initiate the Start Reading Mode from the application which triggers the sensor to start taking glucose level readings.

> **Step 5:** Real-time data is read, stored and displayed on the application. Every 3 minutes, a glucose level reading is taken and transmitted to the app where it is stored in a database and displayed visually on a graph for the user to see.

> **Step 6:** A “Stop Signal” can be sent from the application to the Proximity Communicator to turn off the BLE. The Proximity Communicator will then run independently and store data in flash memory.

> **Step 7:** Once the BLE is woken up again. It will immediately send all stored data in the flash memory to the application to be stored in a database and displayed on a graph.


# Optimization of the CGM Communication System
Once the proximity communicator and the smart device have been connected and paired, they are able to wirelessly communicate with each other. Both devices need to be able to transmit data to and receive data from the other device. In order to design the most efficient and responsive system, it was important to research the difference between polling and streaming data transmission.

## Polling
Polling is a transmission method in which the server (the smart device) periodically sends a request to the client (the proximity communicator) to send over new data. Once the client processes the request, it checks whether or not new data is available and sends a response back to the server. 

## Streaming
Streaming is the process in which the server (the smart device) is continuously looking for data being sent by the client (the proximity communicator). The client automatically pushes the new data to the server as soon as it is updated.

## Key Differences Between Polling and Streaming
1. **Communication Pattern**: In polling, the server makes a request to the client to pull any new data. In streaming, a more open communication system is set up in which the server is constantly on standby for the client to push over new data. The client is able to push data every time it gets an updated reading.
2. **Data Latency**: Latency refers to the time it takes for data to travel across a network. Streaming provides data with a lower latency compared to polling because the data is sent immediately as it is updating. Polling has a higher latency because it requires the server to first send a request before the client sends its response.
3. **Bandwidth Usage**: Bandwidth Usage refers to the amount of data transmitted over a network in a given period. Polling has a higher bandwidth usage because it has to send lots of frequent requests. Streaming has a lower bandwidth usage because it only sends data when necessary
4. **Applicability**: Streaming is better for applications that require real-time data delivery while polling is better for less time-sensitive data.

Based on these differences between polling and streaming, it makes the most sense to use streaming for the communication method between the Proximity Communicator and the application.

## Advantages of Streaming for CGMs
1. **Real-Time Data Delivery**: Streaming sends updates immediately when new glucose data is available. This is beneficial for real-time monitoring and alerting the patient quickly when glucose levels are too high or too low.
2. **Lower Latency**: Data is transmitted immediately without having to wait for a request from the application. This ensures quick communication response times which is necessary for diabetes management as timely updates can improve one's outcome.
3. **Efficient Bandwidth Usage**: Streaming eliminates redundant requests as it only sends data when necessary. Thus, it has a lower bandwidth consumption.
4. **Power Efficiency**: Streaming conserves energy by minimizing unnecessary transmissions. This is beneficial in extended battery life as the Proximity Communicator needs to operate for weeks on small batteries. 

## Limitations of Streaming for CGMs
1. **Connection Management**: Streaming requires maintaining a constant connection between the client and the server. This may cause an increase in the usage of memory.
2. **Complexity**: Streaming is more complicated to implement than polling because it requires more protocols like BLE notifications.

# Communication Flow
Once the app and the proximity communicator have gone through pairing and authentication, the communication flow can begin.

> **Step 1:** The user can set the proximity communicator to a specific mode such as streaming mode by clicking a button which transmits a unique code to the proximity communicator to start a specific program.

> **Step 2:** Once streaming mode is activated on the proximity communicator, glucose readings are taken by the sensor and stored in a file on the proximity communicator in a tuple format (timestamp, glucose value, battery percentage).

> **Step 3:** The proximity communicator encodes and transmits this tuple to the application.

> **Step 4:** The application receives the tuple, decodes the information, and stores this data in the database.

> **Step 5:** The graph is notified of new data, pulls this new data from the database, and plots in on a line graph.

> **Step 6:** The user can choose to disconnect the proximity communicator by clicking a disconnect button which transmits a unique code to turn off the BLE on the proximity communicator.


# Implementation of the Communication System on the Application Side
### BLE Library **react-native-ble-plx**
In order to implement the communication system on the application, we used the BLE library react-native-ble-plx. This library allows React Native applications to interact with BLE devices by handling tasks like scanning, connecting, reading/writing characteristics, and subscribing to notifications. This library is a powerful tool as it has cross-platform support, allowing it to work for both iOS and Android. This library aided in implementing the three main functions that handle data transmission and reception:

### startStreamingData()
As soon as the connection between the application and the proximity communicator is made, the startStreamingData() function is called. This function takes a device object as its input, which in the case of this project would be the Proximity Communicator we want to monitor.

    const startStreamingData = async (device: Device) => {
       if (device) {
         device.monitorCharacteristicForService(
           GLUCO_UUID,
           GLUCO_RX_CHARACTERISTIC,
           onglucoseRateUpdate
         );
       } else {
         console.log("No Device Connected");
       }
     };

The function first uses an if-statement to check if a device was indeed passed to the function and is properly connected to the application. If not, an error is logged that the device is not connected. If a device is properly connected, the device.monitorCharacteristicForService() function is called using the specified service UUID and RX UUID characteristic on the device to monitor for updates. The function monitorCharacteristicForService() is a built-in function from the BLE library react-native-ble-plx. This function enables the device (Proximity Communicator) to send updates automatically to the app whenever a new glucose reading is taken. Then, the onglucoseRateUpdate() function is executed each time new data is available, allowing the glucose data to be processed in real-time.

### onglucoseRateUpdate()
The onglucoseRateUpdate() function is used to decode the received data and update the new current glucose reading. The function first checks to see that the information from the Proximity Communicator was properly received. If not, an error logged and -1 is returned. If the data was received correctly, it is decoded using base64 from its ASCII format into binary format. This value is then used to update the current glucose reading using the setglucoseRate() function.

     const onglucoseRateUpdate = (
       error: BleError | null,
       characteristic: Characteristic | null
     ) => {
       if (error) {
         console.log(error);
         return -1;
       } else if (!characteristic?.value) {
         console.log("No Data was recieved");
         return -1;
       }

       const rawData = base64.decode(characteristic.value);
       //console.log("rawData= ", rawData);

       setglucoseRate(+rawData);
     };

In the future, this function will also call store_data(), which is a function that will store the newly received tuple of data in the database.

### transmitData()
In addition to continuously receiving data, the application needs to also be able to transmit data to the Proximity Communicator in order to initiate and enable different settings on the board. After pushing a button, the transmitData() function is called to send this data. This function also takes a device object as its input, which in the case of this project would be the Proximity Communicator. The function first checks that the device is properly connected. If so, it encodes the binary string, which is associated with a different mode of the board, using base64. This encoding step needs to occur because the BLE library react-native-ble-plx requires that data transmitted is encoded using base64. After the string is encoded, it is transmitted to the Proximity Communicator using the built-in function write.CharacteristicWithoutResponseForService(). If an error occurs in the transmission or no device is connected, an error is logged.

     const transmitData = async (device: Device) => {
       if (device && connectedDevice) {
         try {
           // Writing data to the characteristic
           const disconnect = "1116";
           const bytes = base64.encode(disconnect);
           await device.writeCharacteristicWithoutResponseForService(
             GLUCO_UUID,
             GLUCO_TX_CHARACTERISTIC,
             bytes
           );

           console.log(`Data transmitted: ${bytes}`);
         } catch (error) {
           console.log("Error transmitting data:", error);
         }
       } else {
         console.log("No device connected or device is not ready.");
       }
     };

Through the use of the startStreamingData() function, the onglucoseRateUpdate() function, and the transmitData() function, the application is able to communicate back and forth with the Proximity Communicator to collect glucose readings in real-time and set the Proximity Communicator to different settings.


# Works Cited
https://novelbits.io/bluetooth-low-energy-ble-complete-guide/

https://ieeexplore.ieee.org/document/7299421/metrics

https://ieeexplore.ieee.org/document/8802132

https://pmc.ncbi.nlm.nih.gov/articles/PMC3545049/#R9

https://www.svix.com/resources/faq/polling-vs-streaming/