Auf dieser Seite werden die Gruppenergebnisse der Design-Phase gesammelt

## Klassendiagramm

![Class_Diagram](https://user-images.githubusercontent.com/24790207/172602329-78b7182d-df56-4c97-998f-71f790b29237.png)


## GUI-Konzept

![Storyboard](https://user-images.githubusercontent.com/24790207/172602805-4cde841c-f8c1-4472-be71-062f29984ba2.jpg)


## Pseudo-Code

pass() {

	rootService.currentGame.passCounter++	
	endTurn()	
}

knock() {

	if(!rootService.currentGame.hasKnocked)
		rootService.currentGame.hasKnocked = true
		rootService.currentGame.movesRemaining = rootService.currentGame.players.size //so that the game ends right after the last player
	
	
	rootService.currentGame.passCounter = 0
	endTurn()
}

changeOneCard(playerCardIndex, middleCardIndex) {
	
	rootService.currentGame.passCounter = 0
	swap(rootService.currentGame.players.get(rootService.currentGame.activePlayerIndex).handDeck.get(playerCardIndex), rootService.currentGame.middleDeck.get(middleCardIndex))
	refreshOnChangeOneCard(playerCardIndex, middleCardIndex)
	endTurn()
}

changeAllCards() {
	
	rootService.currentGame.passCounter = 0
	swap(rootService.currentGame.players.get(rootService.currentGame.activePlayerIndex).handDeck, rootService.currentGame.middleDeck)
	refreshOnChangeAllCards()
	endTurn()
}

endTurn() {
	
	if rootService.currentGame.hasKnocked //Spiel bald zuende
		movesRemaining--
		refreshOnKnock() 
	
		if rootService.currentGame.movesRemaining <= 0 //game over
			refreshOnEndTurn(true) //game ends here
			exit()


	if rootService.currentGame.passCounter == rootService.currentGame.players.size
		
		if drawPile.size >= 3
			put cards of middle deck on rootService.currentGame.discardPile ( or remove)
			put top 3 cards of drawPile in middleDeck
			rootService.currentGame.passCounter = 0
			refreshOnPass()
		
		else 
			refreshOnEndTurn(true) //game ends here
			exit()

	rootService.currentGame.changeActivePlayer()
	refreshOnEndTurn(false) //game continues		
}

startGame(playerNames) {
	
	allCards = createAllCards()
	middleDeck = 3 cards of allCards //allCards is decreased by these 3 cards
	players = createPlayers(playerNames, allCards)
	rootService.currentGame = new Swimming(players, allCards, middleDeck) //initializes the other vars on default values
	refreshOnStartGame()
}


<!--- OLD
**Gruppe Lennart, Kai, Firas, Tom**
```
	//GameServiceClass
	
	startGame(playerNames List<String>) 
	{
		drawPile = createAllCards
		
		//create both middleDeck and complete playerList	
		var middleDeck = 3 Karten aus dem drawPile nehmen
		var playerList = createPlayers(playerNames, this.drawPile)
		
		//init new instance of swimming (drawPile always empty, therefore created in swimming)
		currentSwimming = new Swimming(playerList, middleDeck, drawPile)
		
		//update GUI
		refreshOnStartGame()
	}

	createPlayers(playerName List<string>, cardPile Cardpile) 
	{
		//assign 3 cards to every player and return finished playerList
		return playerList
	}

	createAllCards() 
	{
		//generate all cards shuffled and return
		allCards = bgw generiere alle Karten
		return allCards
	}
	
	
	
	//PlayerServiceClass
	
	switchAllCards() 
	{
		//switchAllCards from handDeck and middleDeck
		rootService.swimming.players(activePlayerIndex).handDeck switch with rootService.swimming.middleDeck
		
		//set passCounter to zero because players didn't pass after one another
		rootService.swimming.passCounter = 0
		
		//update GUI
		refreshOnSwitchAllCards()
		
		//call endTurn for round end logic
		endTurn()
	}

	switchOneCard(playerCardIndex, middleCardIndex) 
	{
		//switch player chosen cards from handDeck and middleDeck
		rootService.swimming.players(rootService.swimming.activePlayerIndex).handDeck.card(playerCardIndex) switch with rootService.swimming.middleDeck.card(middleCardIndex)
		
		//set passCounter to zero because players didn't pass after one another
		rootService.swimming.passCounter = 0
		
		//update GUI
		refreshOnSwitchOneCards(playerCardIndex, middleCardIndex)
		
		//call to endTurn for round end logic
		endTurn()
	}

	pass() 
	{
		//only update passCounter (rest is handled in endTurn)
		rootService.swimming.passCounter++ 
		
		//call to endTurn for round end logic, GUI update is handled in endTurn
		endTurn()
		
		
	}

	knock() 
	{
		//set hasKnocked to true 
		rootService.swimming.hasKnocked = true
		
		//set moves remaining to number of players to handle last round (endTurn() substracts one for the activePlayer)
		rootService.swimming.movesRemaining = rootService.swimming.players.size
		
		//set passCounter to zero because players didn't pass after one another
		rootService.swimming.passCounter = 0
		
		//call to endTurn for round end logic, GUI update is handled in endTurn
		endTurn()
	}

	endTurn() 
	{
		//Update player score
		rootService.swimming.players(rootService.swimming.activePlayerIndex).score = rootService.gameService.calculatePlayerScore(rootService.swimming.players(rootService.swimming.activePlayerIndex))
		
		//Check if someone has knocked 
		if rootService.swimming.hasKnocked
		{
			//if so, decrease movesRemaining by one
			rootService.swimming.movesRemaining--
			
			//refresh GUI
			refreshOnKnock()
		}
		//Check if movesRemaining is zero and someone has knocked
		if rootService.swimming.movesRemaining = 0  && rootService.swimming.hasKnocked
		{
			//if so, end game and show end screen
			refreshOnEndTurn(true)
			
			//game has ended, so no further code has to be run
			exitMethod	
		}
		//Check if passCounter has reached playercount
		if rootService.swimming.passCounter = rootService.swimming.players.size
		{
			//If this is the case and drawPile is smaller than 3, end the game and update GUI
			if rootService.swimming.drawPile.size < 3
			{
				refreshOnEndTurn(true)
				exitMethod
			}
			//Move cards from middleDeck to discardPile
			rootService.swimming.middleDeck move to discardPile
			
			//Move top3 Cards from drawPile to middleDeck
			rootService.swimming.middleDeck = top3 Cards from rootService.swimming.drawPile
			
			//Set passCounter to zero because count has to restart from zero if someone passes
			rootService.swimming.passCounter = 0
			
			//Update Gui
			refreshOnPass()
		}
		//Player changes and GUI updates accordingly
		set rootService.swimming.activePlayerIndex to next player
		refreshOnEndTurn(false)
	}





```
**Gruppe Fadi, Ismail, Aileen**
<details><summary>Pseudocode</summary>
//PlayerActionService

	pass() {

		rootService.currentGame.passCounter++	
		endTurn()	
	}

	knock() {
		
		rootService.currentGame.passCounter = 0
		rootService.currentGame.hasKnocked = true
		rootService.currentGame.movesRemaining = rootService.currentGame.players.size - 1 //so that the game ends right after the last player
		endTurn()
	}

	changeOneCard(playerCardIndex, middleCardIndex) {
		
		rootService.currentGame.passCounter = 0
		swap(rootService.currentGame.players.get(rootService.currentGame.activePlayerIndex).handDeck.get(playerCardIndex), rootService.currentGame.middleDeck.get(middleCardIndex))
		refreshOnChangeOneCard(playerCardIndex, middleCardIndex)
		endTurn()
	}

	changeAllCards() {
		
		rootService.currentGame.passCounter = 0
		swap(rootService.currentGame.players.get(rootService.currentGame.activePlayerIndex).handDeck, rootService.currentGame.middleDeck)
		refreshOnChangeAllCards()
		endTurn()
	}

	endTurn() {
		
		if rootService.currentGame.hasKnocked //Spiel bald zuende
			movesRemaining--
			//refreshOnKnock() //necessary? does anything change at view?
		
			if rootService.currentGame.movesRemaining <= 0 //game over
				refreshOnEndTurn(true) //game ends here
				exit()


		if rootService.currentGame.passCounter == rootService.currentGame.players.size
			
			if drawPile.size >= 3
				put cards of middle deck on rootService.currentGame.discardPile ( or remove)
				put top 3 cards of drawPile in middleDeck
				rootService.currentGame.passCounter = 0
				refreshOnPass()
			
			else 
				refreshOnEndTurn(true) //game ends here
				exit()

		rootService.currentGame.changeActivePlayer()
		refreshOnEndTurn(false) //game continues		
	}

//GameService

	startGame(playerNames) {
		
		allCards = createAllCards()
		middleDeck = 3 cards of allCards //allCards is decreased by these 3 cards
		players = createPlayers(playerNames, allCards)
		game = new Swimming(players, allCards, middleDeck) //initializes the other vars on default values
		refreshOnStartGame()
	}
</details>


**Gruppe Ludmila, Kuo, Ramon**
```
//Actions
pass() {
        passCounter++
        endTurn()
}


changeOneCard(playerCardIndex, middleCardIndex) {
	Switch handDeck.get(playerCardIndex) with swimming.middleDeck.get(middleCardIndex)
	passCounter = 0
	refreshOnChangeOnecard(playerCardIndex, middleCardIndex) 
	endTurn()
}


knock() {
	hasKnocked = true
	passcounter = 0
	// players.size - 1 because every other player except the one who you knocked has one turn left
	movesRemaining = players.size - 1
	refreshOnKnock()//we lock the knock button in order to avoid resetting the movesRemaining variable
	endTurn()
}


changeAllCards() {
	Swap players(activePlayerIndex).handDeck with swimming.middleDeck
	passcounter =  0
	refreshOnSwitchAllCards()
	endTurn()
}

endTurn() {
	if(rootService.currentGame.hasKnocked){
        	if(rootService.currentGame.movesRemaining == 0){
                	refreshOnEndTurn(true) 
                	exit()
        	}
        rootService.currentGame.movesRemaining--
    	}
	if(passCounter == players.size)
	{
		if(drawPile.size < 3) 
		{
			refreshOnEndTurn(true)
			exit()
		}
		Move middleDeck to discardPile
		Pick top 3 cards from drawPile for the new middle Deck
		passCounter = 0
		refreshOnPass()
	}
	ChangeActivePlayer()
	RefreshOnEndTurn(false)

}

//System
startGame(playerNames)
{
	drawPile = createAllCards()
	middleDeck = pick top 3 cards from drawPile
	players = createPlayers(playerNames, drawPile)
	create a new Swimming Instance
	refreshOnStartGame()

}
-->