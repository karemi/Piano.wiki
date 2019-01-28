## 5 Layer IoT Architecture

![](https://user-images.githubusercontent.com/43635179/51839420-766c5600-2309-11e9-94cc-617e5a9d8595.gif)

(Source: Future Internet: The Internet of Things Architecture, Possible Applications and Key Challenges, https: //ieeexplore.ieee.org/abstract/document/6424332)

**Perception Layer**

The Perception Layer, also known as Device Layer, consists of physical objects and sensor devices and deals with the identification and collection of objects specific information by the sensor devices. The collected information is then passed to the Network layer for its secure transmission to the information processing system. 
For the Smart Apiano Feedback Service, the Perception Layer consists of the Apiano Card transferring the feedback data to the NFC Reading Device.

**Network Layer**

The Network Layer, also known as Transmission Layer, securely transfers the information from sensor devices to the information processing system. The transmission medium can be wired or wireless and technology depends upon the sensor device.
For the Smart Apiano Feedback Service, here the gathered feedback data is transmitted via Wifi to the pre-processing unit in the Apiano Cloud.  

**Middleware Layer**

The Middleware Layer stores the received data in a database, and performs data pre-processing and analytics. In the case of Apiano, this is conducted by the data storage and pre-processing unit in the Apiano Cloud.

**Application Layer**

The Application Layer provides management of applications based on the objects information processed in the Middleware Layer. It also is responsible for graphic data representation and maintenance of Smart Applications.
For Apiano, Smart Applications in the Apiano Cloud create visual results for analyzed data.

**Business Layer**

This layer is responsible for the management of overall IoT system including the applications and services as well as alignment with the overall Business Model. The Smart Apiano Feedback Service helps to improve the Apiano Business Model by giving insights for product and service improvements.





## 4 Stage IoT Architecture for the Smart Apiano Feedback Service

The 4 Stage IoT Architecture represents the structure and set up of an IoT solution from a process view. For any kind of IoT solution, some sort of data is collected or created by analogue, real-world things, often equipped with sensors. This data will then be transferred and processed, passing through different architecture layers. Data communication between those layers is bilateral but exclusive in a way that only neighbouring layers communicate with each other.

**Stage 1: Networked Things (wireless sensors and actuators)**

* Convert information obtained in the outer world into data for analysis

**Stage 2: Data Acquisition System** 

* Output data aggregation and analog-to digital data conversion, measurement & input control

**Stage 3: Edge IT / Framework IT**

* Data structuring and pre-processing

**Stage 4: Data Storage & Analysis**

* In-depth data processing, data analytics and archiving


Following Model describes the **IoT Architecture** of the **Smart Apiano Feedback Service** in a schematic way. 

![](https://user-images.githubusercontent.com/43635179/51664953-eb165c00-1fba-11e9-8de5-952085618cc5.png)

* The **Apiano Card** is the connected real-world “thing” enabling the IoT feedback process. Information about food, time and feedback is communicated to the next layer via NFC.
* The **NFC Reading Device** collects this information, acting as a gateway for the data to enter the Apiano system. Wired communication transfers the data into the next layer.
* The **Checkout Terminal**, consisting of Computer and Cash Register, enables payment and check-out and further processes the feedback information. Communication with the last layer happens over the internet, the feedback data is uploaded to the Apiano Cloud.
* In the **Apiano Cloud**, all gathered feedback data is analyzed. Insights gained from customer feedback are used for product, process and service improvements.
