Here it is explained which functions are used for the code and how do they work.
**crear_taulell**
This function initialize the board, a matrix with 6 lines and 7 columns is made and fulled with "_" representing blank spaces. It is used at the beginning of the main code.

**ensenyar_taulell**
This function prints de matrix created as the board but with "|" in between every space to make the board more easy to understand and good-looking. It is used every time the board has to be shown.

**mode_joc**
This one changes a variable when the player selects that he/she wants to play versus a friend or the machine by entering "1" or "2", if the input is not one of this two options, the code repeats the question until one of the two options is chosen. This function is used just after the_ crear_taulell _function. If "1" is selected, this means playing with a friend, the variable "joc" is set as True, if "2" is selected, then "joc" is False.

**tirada_jugador1**
This function asks player one where he/she wants to place its piece. It makes sure that the column exists (number between 1 to 7) and that the column selected is not full and then places an "X" in the lowest row available in that column.

**tirada_jugaor2**
This functions is exactly the same as the previous but placing a "O" instead of "X". 

**tirada_maquina**
This function selects a column randomly and then a "0" is placed in the lowest row available in that column, first ensuring that the column is not full.

**comprovar_vertical**
This function goes through all the board to check if there are four pieces connected vertically. It works for "X" and "O". If four pieces are found connected, then a message says who is the winner and the game finishes.

**comprovar_horizontal**
This function does the same as the previous one but for horizontally connected pieces.

**comprovar_diagonal1**
This functions also checks if there are four pieces connected but diagonally.

**comprovar_diagonal2**
This functions checks the other diagonal.

**empat**
This functions goes through all the board to check if there is some blank space, if there is not one, then a message saying that there is a draw it is shown and the game finishes. It is used after every second player's or machine's turn.

**main**
Here, all the functions are used in order to complete the game's structure. Right after the board is created and the game mode is chosen, first is checked if theres a draw and then a loop starts depending the chosen mode. 
In these loops, first functions to be used are_ tirada_jugador1 _and_ enseynar_taulell _, in this order, then it is checked if there are four pieces connected in any direction. Following, depending on the game mode chosen, the code repeats but for function_ tirada_jugador2 _or_ tirada_maquina_.