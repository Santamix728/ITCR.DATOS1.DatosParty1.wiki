[BoardClass](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L1)

**Players creation**, using a [playersCreation](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L129) method we get the active players and select a names introduced in the start window.

**Players information**, using [playersInformation](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L170) method and switch case function, according to the category of players is updated the leaderBoard.

**Update the LeaderBoard**, using [updateLeaderBoard](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L211) the leaderBord is updated as they earn or lose stars and coins.

**Move between phases**, using [btnRollDicesActionPerformed](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L490), first you get the values random of the dices, according the player was playing the system get the cell and move the player to new cell, with a switch case function check in which phase is it, if the player fall on some input of the phases, the next movement will be in this phase. Each phase has a direction, because some phases are a doubleLinkedList so, can move on two directions. With a switch case moves the player's token([View](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L805))

**RandomDices**, with the methods [randomRigthDice](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L851) and [randomLeftDice](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L883) we change the graphic image of the dices in the game.

**Moves player Token**, using [moveToken](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L917) method and switch case function, changes the position of the token player, if x and y parameter = -1, the player  is not in the principal phase.

**Players turns according events**, with method [checkPlayerPlaying](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L951), this method is to define when start with the minigames and with the random start.

**Check stars**, using the  [checkStar](https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L1010) method, after the first round and after the token star is visible, in each turn of each player, you get a rank of the cells of the player's movement to check if in that rank, the star is found and using the method  [buyStar].(https://github.com/Santamix728/ITCR.DATOS1.DatosParty1/blob/625fa0f531f19a779a9f2a9e703fa95b9d80d44a/DatosParty1/src/mainGame/Board.java#L1134) to check if the player has enough coins to buy the star.

