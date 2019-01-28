## What could the set-up of a test platform look like?

### Conductive considerations
In the [Ideation](https://github.com/karemi/Piano/wiki/Ideation) section we thought about which feedback methods would be useful and practicable.
Since we identified two points in the current order & payment process where feedback could be integrated, we also decided to test two feedback variants.
It is important that the feedback variants are seamlessly embedded into the process and carried out using the Apiano Card without any media disruption or noticeable interruption.

Therefore we have decided to explore the following two feedback variants:

**1. Star-Slider:** Swipe Card on a reader until you reached the count of stars you want (maximum: 5 stars)         
**2. Smiley-Box:** Box with 3 inputs where you can put your card in (good, neutral, bad)

### Star-Slider Feedback
We would embed the Star-Slider feedback in [process step #3](https://github.com/karemi/Piano/wiki/Ideation#as-is-situation). After ordering at the food counter you have to put the Apiano card on the card reader so that the order can be booked on the card. Instead of simply placing the card on the card reader, you can integrate the Star-Slider to evaluate the waiting time at the food counter. This means that instead of a small field, there is a larger rectangular field where the number of stars will light up when you swipe from left to right. As soon as you have reached the number of stars you want to give as feedback, you leave the card - at the same time the order is booked on the card. In order to comply with the [IoT principles](https://github.com/karemi/Piano/wiki/IoT-Principles#embedded-service) there is also the option to select "No feedback".
The following picture represents an early prototype of our idea:
![](https://user-images.githubusercontent.com/43635147/51608796-c36eb780-1f18-11e9-9e96-7f3080844ce2.jpg)

### Smileys-Method
We would integrate the smileys feedback method in [process step #6](https://github.com/karemi/Piano/wiki/Ideation#as-is-situation). During the as-is payment process, the Apiano card must be placed on a card reader again so that the booked orders can be read out and a total invoice can be created for the cost items incurred. The card must then be handed over manually to the employee at the checkout. We combine these two steps, payment and handover of the card, in one step and add the possibility to give feedback. We provide a box with a total of four slots where you can insert your card, depending on how satisfied you were with your food represents through smiley. When the card is inserted, the data is read out and at the same time feedback is given and linked to the cost items in the database for further analysis. The customer also has the option to select "No feedback". 
How we imagine this feedback method as a mock-up becomes visible in this picture:
![](https://user-images.githubusercontent.com/43635147/51608810-ccf81f80-1f18-11e9-9056-0388d50f43d6.jpg)