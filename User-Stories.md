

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

Confirmation: To test this, the JSON package will send coordinates to the back-end Java program. Once these coordinates are compared to the rest of the board and the position of the ships on the board. When coordinates are inputted, the return should change the color on the board.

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

Conversation: This portion of the code will take the coordinate inputs from the JSON package and place the ship. The board will be a set grid with limitations on ship placement. A function will accept the coordinates in a request. Another function will edit the contents of the model, to limit the number of lines used. The function will return the JSON as a string.

Confirmation: Several coordinate and ship combinations will be input with an expected result. (not implemented) If the user places a ship out of range, the user will be informed and asked to try again. If the user places the ship in range, the placement will be accepted, recorded, and displayed to the user.

----------------------------------------------------------------------------------------------------

User Story - Nick Wong

Card

As a developer, I want to be able to receive a JSON object and convert it to a Java object that I can manipulate

Conversation

The state of the game is a JSON object received from a fetch request
The JSON object will be converted to a Java object and returned to be used later

Confirmation

If there is no response from the fetch request, a warning will be displayed.
If the JSON object has not been converted, initially the rest of the functions will not have a the necessary object to work properly. If the JSON object converts only the first time and not after subsequent requests, then the Model used throughout other functions will not be updated properly.
