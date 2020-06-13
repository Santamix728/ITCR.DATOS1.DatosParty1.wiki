**DoubleCirculaList**
In this case was used the general List structure but using DoubleNode,this DoubleCirculaList was used in the phaseD([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/93cb9b02b5c734357250ef5de23e493e4bca237c/DatosParty1/src/Lists/PhaseD.java#L1)), adding a Cell parameter to move in the list. In this phase the player can move in two directions, also the player have two inputs and two outputs depending on the direction was moving, this list has 13 Nodes. If the player falls into the 2 corners above, it will appear in the gray boxes below and their direction will be to the left, if it falls on the lower equines it will appear in the boxes above and their direction will be to the right, this to apply the concept of doubleCircularList.


**ArrayList**
The implementation of this data structure was creating a arrayList for the players, the arrayList has a Player parameter(Player Class)([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/d5e2dc5b56543cdba0797013fcba32831692c43e/DatosParty1/src/mainGame/Board.java#L33)).Also use the arrayList but String and Integer parameter in the StackEvent to know which event is, and how many times this appears.([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/4eef4b01cd2ad54f54ed04f4b96e423290882cf2/DatosParty1/src/mainGame/StackEvents.java#L8))

**Array**
This data structure was used in the stars, in this implementation the function of the array is give who has more stars checking the maxIndex inside the array([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/d5e2dc5b56543cdba0797013fcba32831692c43e/DatosParty1/src/mainGame/Board.java#L1233)). Also to created a array of labels to save the option selected in the minigame TicTacToe.([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/4eef4b01cd2ad54f54ed04f4b96e423290882cf2/DatosParty1/src/games/TicTacToe/game/TicTacToe.java#L11))

**Matrix**
This implementation was used in the TicTacToe, the function is check the possibles victories.
  ([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/4eef4b01cd2ad54f54ed04f4b96e423290882cf2/DatosParty1/src/games/TicTacToe/game/TicTacToe.java#L12)) 