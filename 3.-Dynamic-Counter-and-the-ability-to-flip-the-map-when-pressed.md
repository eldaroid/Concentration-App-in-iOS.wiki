Сonnect our flipCountLabel with a button:

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/outlet_collection3.png)

FlipCard:

We look if the array of buttons contains the index of our pushed button, then we call the flipCard function

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card.png)

АlipCard looks if its text is equal emoji, then we change the text to "" and the color to orange and does the opposite if the card is faceDown

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card2.png)

So that we have not only 1 emoji for all cards, we create an array of emoji

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card3.png)

and refer to its index

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card4.png)

 This is what we have at the output

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card5.png)

Now you need to make emoji randomly select. For this we create a dictionary

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card6.png)

And function which takes an array of buttons and our touched button and looks if there are already emoji in our array by the index of the touched button

![alt text](https://github.com/eldaroid/pictures/blob/master/Concentration/flip_card7.png)

Then it creates a random index in our emoji array and assigns it to the array. At the same time, we delete the emoji itself so that we no longer meet it.