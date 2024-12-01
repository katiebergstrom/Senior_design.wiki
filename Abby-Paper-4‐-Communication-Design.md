Continuous Glucose Monitors have enabled a more proactive approach to managing diabetes. Unlike traditional methods such as the finger prick test, CGMs provide users with continuous data allowing them to make timely decisions about their glucose levels. A crucial aspect of the CGM system is their ability to seamlessly communication data between the sensor, the processing unit, and an application on an external device such as a smartphone, iPad, or tablet. This communication process is the center of the GCM system, ensuring accurate and timely glucose level readings are delivered to the user. This paper will focus on the overall design of the Glucowizzard™ and its communication system, as well as how to optimize the communication process.

# Overview of the CGM System Design
The Glucowizzard™ is a small needle-implantable glucose sensor which is wirelessly linked to a proximity communicator interfacing with a smartdevice. The Glucowizzard™ is inserted just under the skin where it uses an electrochemical sensor to detect glucose levels.
 
<img width="461" alt="Screenshot 2024-11-23 at 6 13 52 PM" src="https://github.com/user-attachments/assets/b24e58d7-71de-4684-b2ea-042fba274650">

Embedded into the circuitry of the glucose sensor is a current-to-frequency converter which converts the glucose levels into a raw proportional frequency signal. Using electromagnetic radiation in the form of light, this raw frequency is transmitted to the proximity communicator which lies on top of the skin, directly above the implanted glucose sensor. More specifically, once the glucose levels are converted into a raw frequency signal, this frequency is encoded into light which is emitted by an LED and received in photodiodes attached to the proximity communicator. 

<img width="586" alt="Screenshot 2024-11-23 at 6 14 04 PM" src="https://github.com/user-attachments/assets/7ac0cd5e-e87b-4fce-93da-6854e47199b1">


Then, the proximity communicator decodes the light signal back into its original glucose level form and stores this value in a file. The proximity communicator is connected via Bluetooth Low Energy (BLE) to an external device such as a smartphone, Ipad, or tablet. The proximity communicator is able to transmit the glucose level readings to the smart device in which the data is displayed in the form of a graph for the user to view and monitor.

# Bluetooth Low Energy (BLE)
Bluetooth Low Energy is a wireless communication designed for short range, low-power data transmission. BLE specifically targets applications that require ultra-low power and efficient connectivity, such as wearable healthcare devices, allowing these devices to run on small batteries for months at a time. Data communication in BLE uses a low energy radio to periodically send out signals in short bursts. A typical BLE case includes periodically turning on the radio, transferring or receiving a few bytes of data, and then turning off the radio and going back to sleep. This contrasts Classic Bluetooth use cases in which the radio is constantly on.

## Classic Bluetooth vs Bluetooth Low Energy (BLE)
BLE and Classic Bluetooth were both designed for wireless communication, but each targeted at different markets. Classic Bluetooth was designed for continuous connection, making it better for streaming applications like audio streaming and file transfers. Classic Bluetooth can handle large amounts of data, but it also consumes a lot of power. On the other hand, BLE was designed for low power consumption and is tailored for applications that require small, periodic data transfers. Additionally, Classic Bluetooth has a longer range of communication distance because it uses more power. The main differences between BLE and Classic Bluetooth are in power consumption, data throughput, and communication range.

## Advantages and Limitations of BLE for CGMS
adfadfa

# The Communication Process Between the Proximity Communicator And The Smart Device
Once the proximity communicator and the smart device have been connected and paired, they are able to wirelessly communicate with each other. Both devices need to be able to transmit data to and receive data from the other device. In order to design the most efficient and responsive system, it was important to research the difference between polling and streaming data transmission.

## Polling
Polling is a transmission method in which the server (the smart device) periodically sends a request to the client (the proximity communicator) to send over new data. Once the client processes the request, it checks whether or not new data is available and sends a response back to the server. 

## Streaming
Streaming is the process in which the server (the smart device) is continuously looking for data being sent by the client (the proximity communicator). The client automatically pushes the new data to the server as soon as it is updated.

## Key Differences Between Polling and Streaming
1. **Communication Pattern**: In polling, the server makes a request to the client to pull any new data. In streaming, a more open communication system is set up in which the server is constantly on standby for the client to push over new data. The client is able to push data every time it gets an updated reading.
2. **Data Latency**: Latency refers to the time it takes for data to travel across a network. Streaming provides data with a lower latency compared to polling because the data is sent immediately as it is updating. Polling has a higher latency because it requires the server to first send a request before the client sends its response.
3. 
