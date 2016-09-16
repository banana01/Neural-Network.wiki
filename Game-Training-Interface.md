# Training Interface
The training interface is used to parse game or input data into a standard form the network can read and operate on. 


## Tic Tac Toe Interface   
The tic tac toe interface works by assigning a positive weight to the winning move and a negative weight to other moves, and a weight of -1 to locations that already have a move on them. The correct move is given a weight of 1/n, n being the moves until the end of the game, The wrong moves are given a weight of -1/n.  

The moves that are correct are determined by the winner of the game, the Interface will assign positive weights to the winning player and negative to the losing player.
