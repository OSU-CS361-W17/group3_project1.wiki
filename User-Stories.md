User Stories for Sprint One of Battleship  
Note: Each story needs to follow INVEST
* I – Independent
* N – Negotiable
* V – Valuable
* E – Estimable
* S – Small
* T – Testable

***


Story Number One:
Card:(“As a [user], I want [function], so that [value]”)  
**As a**  user
**I want a**  game board that is created at the start of play
**so that**  I can begin to play the game.  

Conversation: (Details that clarify the user story)    
Questions that needed to be answered:
* What format should the game board be in?
* Where should this board be sent once created?
* Should I randomize the placement of the computer's ships?
* What types of ships do I need and what size and shape are those ships?

Confirmation: (Tests to know when the User Story is completed)  
If the game is opened and there is a game board that can be worked on, this will be complete.

Assigned to **Sean**  
Associated with Issue Number One
***


Story Number Two

**As a**  user
**I want**  the game board to update biased on my actions in the game
**so that**  I can understand how I am doing in the game.

Questions that needed to be answered:
* How will requests be sent from the view?
* What do I need to do to update the view?
* What functions will need to call me?
* What format/order do those functions send their information in?
* Do I need to do anything to check if the game is over?
* Will I need to return anything to the functions that call me?

Confirmation: (Tests to know when the User Story is completed)  
I will know when this story is complete when I can correctly take a json object and turn it into a java object.

Assigned to **Lazar**  
Associated with Issue Number Two
***

Story Number Three

**As a**  user
**I want**  to be able to fire at ships on the other board (and see feedback from that fire)
**so that**  I can try to sink all of their ships and win.

Questions that needed to be answered:
* How do I know where the user has "shot at"?
* How do I determine a hit versus a miss?
* How do I prevent repeat fires?
* How do I check for a win?
* What format is the game object in when I receive it?
* What format should the game object be in when I am done with it?

Assigned to **Jackson**  
Associated with Issue Number Three
***

Story Number Four

**As a**  user
**I want**  to be able to place ships on the board at the beginning of the game
**so that**  I can make strategic decisions about where my ships are.

Questions that needed to be answered:
* What is the format of the game board object I am receiving?
* What format should that object be in once I am done with it?
* Will I be placing one ship at a time or will I place all the ships at once?
* How will I know what ship I am placing?
* Who is getting my object once I am done?
* How will I know where the user wants to place a ship?  

Confirmation: (Tests to know when the User Story is completed)  
I will know this user story is complete when I can place a ship on the board.

Assigned to **Anya**  
Associated with Issue Number Four