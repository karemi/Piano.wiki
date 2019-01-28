## Embedded Service

A true IoT solution "embeds" a technology and the connected service into real-world objects and processes. This embedded solution is characterized by a seamless integration into the existing environment without any media disruption or other noticable interruption of performed activities.

The **Smart Apiano Feedback Service** follows the concept of the Embedded Service. It aims to significantly reduce the media disruptions within the feedback process of a Fast-Casual-Restaurant with a self-service system by embedding the rating of the restaurant service in the physical world and combining it with [As-Is-Process-Steps](https://github.com/karemi/Piano/wiki/Ideation#as-is-situation) that the customer needs to perform anyway. For our first feedback option regarding the waiting time, realized through our [Prototyp #1: Star-Slider](https://github.com/karemi/Piano/wiki/Test-Phase#prototyp-1-star-slider), the rating activity is combined and integrated within the process step of placing the card on a reader device so that the order can be booked on the card. For our second feedback option regarding the meal, realized through our [Prototyp #2: Smiley-Box](https://github.com/karemi/Piano/wiki/Test-Phase#prototyp-2-smiley-box), the rating activity is combined and integrated within the process step of placing the card on the reader device to show the final order balance.     

As an embedded IoT solution, the **Smart Apiano Feedback Service** meets all **Design Principles** for IoT applications:

## Invisibility
* Technology works in the background / no separate use of technology: The user does not need to operate additional devices as the feedback technology is integrated into existing appliances and infrastructure.
* No separate GUI is required: The Smart Apiano Feedback Service does not require separate GUIs but uses the GUIs existing in the current process



## Manual Override
* User intervention can overwrite default settings: The customer in the restaurant is free to ignore the feedback system and follow the As-Is process steps by selecting the field/slot "No Feedback".
* System recognizes and accepts priority of manual overwrite: The feedback system prioritizes the selection "No Feedback" even if feedback has been submitted before already.


## Feedback
* Level of invisibility does not make system status incomprehensible: The feedback process is explained on screen for both feedback options, making it easy to understand.
* System gives feedback on whether or not the process was successful: The system displays a "Thank-you-message" on screen after feedback has been submitted, indicating a successful feedback process. 