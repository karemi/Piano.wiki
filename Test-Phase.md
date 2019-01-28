## How do the prototypes work and which tests do we want to do with them?

### Prototyp #1: Star-Slider
With the help of the Star-Slider we would like to evaluate the waiting time before the food counter. After ordering, the customer can swipe his card over the card reader field and give the desired number of stars as feedback. In our prototype, we used six NFC-enabled smartphones for the card reader field, which register as soon as the NFC-enabled Apiano card is pulled over the smartphone. If the card is swiped from left to right, a star appears; if it is swiped from right to left, the star disappears. As soon as the card remains over one of the NFC-enabled smartphones, the screen where the order was initially displayed shows the next screen where Apiano thanks you for the feedback and wishes you a good meal.

What do we want to test?
* We would like to test whether the test persons can handle the design of the feedback and whether they understand the way feedback is given.
* We would also like to test whether there are any operating difficulties with this type of feedback.
* Of course, it is also exciting to see how many people give feedback at all or choose the "No Feedback" option.

**[!! DEMO: Watch the Star-Slider-Feedback-Video !!](https://ibm.box.com/s/xn4iorpfz1sya7hhvsbqw2yqv8vr24fx)**

![](https://user-images.githubusercontent.com/43635147/51610263-9ae8bc80-1f1c-11e9-8518-66ce1c3ae9bf.png)

### Prototyp #2: Smiley-Box
The smileys box is to be used during the check-out process step. On the one hand we want to combine the reading of the ordered food as well as the return of the Apiano card and the feedback in one step. Therefore we thought that we would use a box with four slots for our prototype. The first three slots are covered with smileys (bad, neutral, good) and the fourth slot offers the option "No Feedback". As soon as a card is inserted through the slot, the items on the card are read out and the feedback is stored in the database. These stored data can then be used to perform further analyses, e.g. to revise the menu. Once the card has been dropped through the slot, the display shows the food ordered and the feedback given.

What do we want to test?
* We want to test if the feedback given is more "honest" than giving feedback to a real person about the food served.
* In addition we would like to test if this combination of different steps, payment + card return + feedback leads to an efficiency increase of feedbacks in the checkout process.
* Furthermore it is of interest which of the two feedback variants is used more often.

**[!! DEMO: Watch the Smileys-Box-Feedback-Video !!](https://ibm.box.com/s/wlle8czzegn5qze888i9gfn452pe2ajq)**

![](https://user-images.githubusercontent.com/43635147/51611676-1c8e1980-1f20-11e9-9ded-a2f0a84dcbf3.png)