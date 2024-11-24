Continuous Glucose Monitors have enabled a more proactive approach to managing diabetes. Unlike traditional methods such as the finger prick test, CGMs provide users with continuous data allowing them to make timely decisions about their glucose levels. A crucial aspect of the CGM system is their ability to seamlessly communication data between the sensor, the processing unit, and an application on an external device such as a smartphone, iPad, or tablet. This communication process is the center of the GCM system, ensuring accurate and timely glucose level readings are delivered to the user. This paper will focus on the overall design of the Glucowizzard™ and its communication system, as well as how to optimize the communication process.

### Overview of the CGM System Design
The Glucowizzard™ is a small needle-implantable glucose sensor which is wirelessly linked to a proximity communicator interfacing with a smartdevice. The Glucowizzard™ is inserted just under the skin where it uses an electrochemical sensor to detect glucose levels.
 
<img width="461" alt="Screenshot 2024-11-23 at 6 13 52 PM" src="https://github.com/user-attachments/assets/b24e58d7-71de-4684-b2ea-042fba274650">

_**Figure 1.** The components and layout of the Glucowizzard™ CGM system._

Embedded into the circuitry of the glucose sensor is a current-to-frequency converter which converts the glucose levels into a raw proportional frequency signal. Using electromagnetic radiation in the form of light, this raw frequency is transmitted to the proximity communicator which lies on top of the skin, directly above the implanted glucose sensor. More specifically, once the glucose levels are converted into a raw frequency signal, this frequency is encoded into light which is emitted by an LED and received in photodiodes attached to the proximity communicator. 


Figure 2. An LED on the glucose sensor transmitting glucose readings encoded in light frequency to the photodiode in the proximity communicator.

Then, the proximity communicator decodes the light signal back into its original glucose level form and stores this value in a file. The proximity communicator is connected via Bluetooth Low Energy (BLE) to an external device such as a smartphone, Ipad, or tablet. The proximity communicator is able to transmit the glucose level readings to the smart device in which the data is displayed in the form of a graph for the user to view and monitor.

### The Communication Process Between the Proximity Communicator And The Smart Device
Once two BLE devices have been connected and paired, they are able to wirelessly communicate with each other.
