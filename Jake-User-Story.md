User Story - Jake Volkman

Card: As a developer, I want a Battleship game board that stores the position of the user's ships when they are placed on the board.

Conversation: This portion of the code will take the coordinate inputs from the JSON package and compare it against the possible positions of the ships to be placed on the board. The board will be a set grid with limitations on ship placement. A function will accept the coordinates as a JSON object. Another function will attempt to place the ship on the board, returning a pass or fail. A final function will convert the result to a JSON object to be sent back to the view.

Confirmation: Several coordinate and ship combinations will be input with an expected result. If the user places a ship out of range, the user will be informed and asked to try again. If the user places the ship in range, the placement will be accepted, recorded, and displayed to the user.