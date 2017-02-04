User Story - Jake Volkman

Card: As a developer, I want a Battleship game board that stores the position of the user's ships when they are placed on the board.

Conversation: This portion of the code will take the coordinate inputs from the JSON package and place the ship. The board will be a set grid with limitations on ship placement. A function will accept the coordinates in a request. Another function will edit the contents of the model, to limit the number of lines used. The function will return the JSON as a string.

Confirmation: Several coordinate and ship combinations will be input with an expected result. (not implemented) If the user places a ship out of range, the user will be informed and asked to try again. If the user places the ship in range, the placement will be accepted, recorded, and displayed to the user.