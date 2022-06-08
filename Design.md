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