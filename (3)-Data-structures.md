**Stack**
Was used a stack, which has the function of randomly entering the events that happen inside the board. 
To the stack we add the events with the number of times that type of event will appear, then randomly insert the number of times the event was defined.


A general list structure was created, where depending on the type of list needed SingleNode or DoubleNode is used.

**LinkedList**
In this case was used the general List structure with the SingleNode, this LinkedList was used in the phaseA and phaseB. Adding a Cell parameter to move on the LinkedLists. In this phases the players just can move in one direction.The paseA has a 10 Nodes and the phaseB has 6 Nodes.

**DoubleLinkedList**
In this case was used the general List structure but using DoubleNode, this DoubleLikedList was used in the phaseC, adding a Cell parameter to move in the list. In this phase the player can move in two direction, also the player have two inputs and two outputs depending on the direction was moving this for apply the concept of doubleLinkedList, this list has a 13 Nodes.

**CircularList**
In this case was used the general List structure with the SingleNode, this LinkedList was used in the principal, adding a Cell parameter to move on the circularList. This phase is the principal phase of the board, so, the player can only move in one direction, this list has 37 Nodes.

**DoubleCirculaList**
In this case was used the general List structure but using DoubleNode,this DoubleCirculaList was used in the phaseD, adding a Cell parameter to move in the list. In this phase the player can move in two direction, also the player have two inputs and two outputs depending on the direction was moving, this list has 13 Nodes. If the player falls into the 2 corners above, it will appear in the gray boxes below and their direction will be to the left, if it falls on the lower equines it will appear in the boxes above and their direction will be to the right, this to apply the concept of doubleCircularList.


**ArrayList**
The implementation of this data structure was creating a arrayList for the players, the arrayList has a Player parameter(Player Class).Also use the arrayList but String and Integer parameter in the StackEvent to know which event is, and how many times this appears.

**Array**
This data structure was used to stars, in this implementation the funtion of the array is give who has more stars cheking the maxIndex inside the array.Also to created a array of labels to save the option selected in the minigame TicTacToe.

**Matrix**
This implementation was used in the TicTacToe, the function is check the possibles victories.[Line 12](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/master/DatosParty1/src/games/TicTacToe/game/TicTacToe.java) 