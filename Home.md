Welcome to the pokerAI wiki!
# version v1!

pokerAI.name="PzkD";

## The Neural Network:
The neural network is fed an 10-dimensional vector:

1. PzkD Card (The card the AI gets dealt).
2. PzkD Money (The amount of money the AI has available to bet).
3. Villain Money (The amount of money the Opponent has available to bet).
4. Pot Money (The amount of money currently in the pot).
5. PzkD Position (The position of the AI, indicating when it's the AI turn to act).
6. Previous Bets (The amount of times the minimum calling amount has been raised. AKA 3bet Pots,4bet Pots etc.). 
7.Active Players (The amount of players that are currently still playing).
8. Big Blind Value (The mandatory bet for the player currently in the "Big blind" position).
9. Current round PzkD bet (The amount of money the AI has put into the pot in the current round).
10. Current round max bet (The biggest amount of money put into the pot in this round. All players have to match this amount to continue playing).


