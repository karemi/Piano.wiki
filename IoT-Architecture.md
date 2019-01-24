The IoT Architecture represents the structure and set up of an IoT solution. For any kind of IoT solution, some sort of data is collected or created by analogue, real-world things, often equipped with sensors. This data will then be transferred and processed, passing through different architecture layers. Data communication between those layers is bilateral but exclusive in a way that only neighbouring layers communicate with each other.

Following Model describes the **IoT Architecture** of the **Smart Apiano Feedback Service** in a schematic way. 

## IoT Architecture for the Smart Apiano Feedback Service
![](https://user-images.githubusercontent.com/43635179/51664953-eb165c00-1fba-11e9-8de5-952085618cc5.png)

* The **Apiano Card** is the connected real-world “thing” enabling the IoT feedback process. Information about food, time and feedback is communicated to the next layer via NFC.
* The **NFC Reading Device** collects this information, acting as a gateway for the data to enter the Apiano system. Wired communication transfers the data into the next layer.
* The **Checkout Terminal**, consisting of Computer and Cash Register, enables payment and check-out and further processes the feedback information. Communication with the last layer happens over the internet, the feedback data is uploaded to the Apiano Cloud.
* In the **Apiano Cloud**, all gathered feedback data is analyzed. Insights gained from customer feedback are used for product, process and service improvements.
