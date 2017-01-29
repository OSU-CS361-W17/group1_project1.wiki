User Story - Andrew Davis  
 
Card: As a developer, I want a firing function that signals a hit or miss, so that within Battleship, the user will know if they hit the enemy or missed the enemy.  
 
Conversation: This portion of the code will take the coordinate inputs from the JSON package and compare it against the position of the ships that have been placed on the board. If the user has hit a ship, it will return a message saying so. If they have not, a message saying they missed will be returned.  
 
Confirmation: To test this, the JSON package will send coordinates to the back-end Java program. Once these coordinates are compared to the rest of the board and the position of the ships on the board. If there is a ship there, the return should be a message like, "Hit!" If not, the message should be the opposite, such as, "Miss."