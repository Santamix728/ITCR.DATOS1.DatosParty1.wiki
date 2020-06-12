**Stack**
Was used a stack([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Stack/StackStructure.java#L1)), which has the function of randomly entering the events that happen inside the board. 
To the stack we add the events with the number of times that type of event will appear, then randomly insert the number of times the event was defined([ViewStackEvents](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Stack/StackEvents.java#L1)).Also this data structure was implemented on the minigames, making a random option in each round([ViewStackMinigames](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Stack/StackMinigames.java#L1))


A general list structure([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/ListStructure.java#L1)) was created, where depending on the type of list needed SingleNode([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/SingleNode.java#L1)) or DoubleNode([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/DoubleNode.java#L1)) is used.With Cell parameter([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/Cell.java#L1)).

**LinkedList**
In this case was used the general List structure with the SingleNode, this LinkedList was used in the phaseA([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/PhaseA.java#L1)) and phaseB([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/PhaseB.java#L1)). Adding a Cell parameter to move on the LinkedLists. In this phases the players just can move in one direction.The paseA has a 10 Nodes and the phaseB has 6 Nodes.

**DoubleLinkedList**
In this case was used the general List structure but using DoubleNode, this DoubleLikedList was used in the phaseC([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/PhaseC.java#L1)), adding a Cell parameter to move in the list. In this phase the player can move in two direction, also the player have two inputs and two outputs depending on the direction was moving this for apply the concept of doubleLinkedList, this list has a 13 Nodes.

**CircularList**
In this case was used the general List structure with the SingleNode, this LinkedList was used in the principal, adding a Cell parameter to move on the circularList. This phase is the principal phase([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/Principal.java#L1)) of the board, so, the player can only move in one direction, this list has 37 Nodes.

**DoubleCirculaList**
In this case was used the general List structure but using DoubleNode,this DoubleCirculaList was used in the phaseD([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/PhaseD.java#L1)), adding a Cell parameter to move in the list. In this phase the player can move in two direction, also the player have two inputs and two outputs depending on the direction was moving, this list has 13 Nodes. If the player falls into the 2 corners above, it will appear in the gray boxes below and their direction will be to the left, if it falls on the lower equines it will appear in the boxes above and their direction will be to the right, this to apply the concept of doubleCircularList.


**ArrayList**
The implementation of this data structure was creating a arrayList for the players, the arrayList has a Player parameter(Player Class)([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/d5e2dc5b56543cdba0797013fcba32831692c43e/DatosParty1/src/mainGame/Board.java#L33)).Also use the arrayList but String and Integer parameter in the StackEvent to know which event is, and how many times this appears.([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/4eef4b01cd2ad54f54ed04f4b96e423290882cf2/DatosParty1/src/mainGame/StackEvents.java#L8))

**Array**
This data structure was used to stars, in this implementation the funtion of the array is give who has more stars cheking the maxIndex inside the array([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/d5e2dc5b56543cdba0797013fcba32831692c43e/DatosParty1/src/mainGame/Board.java#L1233)). Also to created a array of labels to save the option selected in the minigame TicTacToe.([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/4eef4b01cd2ad54f54ed04f4b96e423290882cf2/DatosParty1/src/games/TicTacToe/game/TicTacToe.java#L11))

**Matrix**
This implementation was used in the TicTacToe, the function is check the possibles victories.
  ([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/4eef4b01cd2ad54f54ed04f4b96e423290882cf2/DatosParty1/src/games/TicTacToe/game/TicTacToe.java#L12)) 