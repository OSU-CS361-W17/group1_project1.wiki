

The user stories need to be formatted as follows: Card: (“As a [user], I want [function], so that [value]”) Conversation: (Details that clarify the user story) Confirmation: (Tests to know when the User Story is completed)

These stories also need to follow the INVEST model. More info about that here.

I – Independent

N – Negotiable

V – Valuable

E – Estimable

S – Small

T – Testable

----------------------------------------------------------------------------------------------------

User Story - Andrew Davis

Card: As a developer, I want a firing function that signals a hit or miss, so that within Battleship, the user will know if they hit the enemy or missed the enemy.

Conversation: This portion of the code will take the coordinate inputs from the JSON package and compare it against the position of the ships that have been placed on the board. If the user has hit a ship, it will return a message saying so. If they have not, a message saying they missed will be returned.

Confirmation: To test this, the JSON package will send coordinates to the back-end Java program. Once these coordinates are compared to the rest of the board and the position of the ships on the board. If there is a ship there, the return should be a message like, "Hit!" If not, the message should be the opposite, such as, "Miss."

----------------------------------------------------------------------------------------------------

User Story - Daniel Kato

Card

As a user, I want a way to keep track of ship movement and my score

Conversation

The state of the game will be saved as a JSON object
The user and player scores will be stored in the same JSON object
Each ship will be saved as an object with the name of ship, the length of the ship, the coordinates of the front, and the coordinates of the back
Confirmation

If server doesn't respond, a warning will be displayed
If object does not match up, placing ships won't work

----------------------------------------------------------------------------------------------------

User Story - Jake Volkman

Card: As a developer, I want a Battleship game board that stores the position of the user's ships when they are placed on the board.

Conversation: This portion of the code will take the coordinate inputs from the JSON package and compare it against the possible positions of the ships to be placed on the board. The board will be a set grid with limitations on ship placement. A function will accept the coordinates as a JSON object. Another function will attempt to place the ship on the board, returning a pass or fail. A final function will convert the result to a JSON object to be sent back to the view.

Confirmation: Several coordinate and ship combinations will be input with an expected result. If the user places a ship out of range, the user will be informed and asked to try again. If the user places the ship in range, the placement will be accepted, recorded, and displayed to the user.

----------------------------------------------------------------------------------------------------

User Story - Nick Wong

Card

As a developer, I want to be able to receive a JSON object and convert it to a Java object that I can manipulate
Conversation

The state of the game is a JSON object received from a fetch request
The JSON object will be converted to a Java object to be used later
Confirmation

If there is no response from the fetch request, a warning will be displayed
If the JSON object has not been converted, no other functions will be able to function