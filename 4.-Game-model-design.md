# 1. Create files: Concentration and Card

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design.png)
![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design2.png)
![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design3.png)

and also create a card file

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design4.png)

   # 2. Creating structure of our application

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design5.png)
![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design6.png)

And just initialize the empty class

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design7.png)

But we need to gameble construction, not empty.
So, we need to create some cards.

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design8.png)

And identifier will be automatically numerated, started with 1

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design9.png)

To calculate how many cards we need, we use this

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/game_model_design10.png)

!!! But why cardButtons does not initialized yet, it is a question. Even we put our code below the line,where cardButtons initializing.
To solve this problem, you can add a lazy before the var.

  # 3. Using our class to alive application

Call the variable.

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/alive_applecation.png)
![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/alive_applecation2.png

Now we need to link our model to View using new function updateViewFromModel()

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/alive_applecation3.png)
![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/alive_applecation4.png)

and slightly change emoji func

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/alive_applecation5.png)

Egegey! Our application works!

   # 4. Disappearance of cards

In order to check whether the cards are identical or not, we need to remember the identifier of the previous card. We create var indexOfOneAndOnlyFaceUpCard for these purposes.

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/disappearance.png)

Then we check if the cards have not yet been found, that is, there are two options: when 1 card has already been selected and other options (no 1 has been selected yet, 2 have been selected)

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/disappearance2.png)

matchIndex! = index to check if not the same map is selected

When updating the View, you need to see if the map already matches

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/disappearance3.png)





