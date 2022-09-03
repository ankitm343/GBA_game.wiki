Welcome to the GBA_game wiki!
This is the feature of this game.
Game and Functions

-> You can reset game at any time using Select button.

-> There are 4 images. 3 full sized image in Start, Win and Lose game state
   and 1 small size bird image in play window.

-> The small size bird image in play window can be controlled to move in four
   directions: up/ down/ left/ right using the arrow keys.

-> In play window, you can give up and go to LOSE window by pressing A. Similarly,
   you can go from LOSE window to PLAY WINDOW by pressing B for a re-attempt.

-> In the play window, you must move the bird from left to right and overlap the
   blue rectangle to win the game and go to WIN state. 

-> In the play window, if the bird image touches the moving green rectangle 
   (onstacle), you lose the game and go to LOSE WINDOW.

-> Text progression includes a counter that counts number of attempts taken to win
   the game.
   

State 1: Start

    Features -> The start has a full size image.

             -> Resets everything.

             -> Press Start to go to PLAY.

State 2: Play

    Features -> Move the bird using 4 arrow keys to move in 4 directions.

             -> Overlap the blue rectangle without touching the green rectangle to
                win the game.

             -> You lose if you touch the moving green rectangle obstacle.

             -> Press A to give up and go to LOSE window.

             -> At the bottom of the screen, it shows attempts taken to win game.

State 3: LOSE 

    Features -> Full size image that says game over.

             -> Reset position of bird.

             -> Increment attempts up 1.

             -> Press SELECT to go to START window.

             -> Press button B for another chance.

State 4: WIN 

    Features -> Full size image that says you win.

             -> Press SELECT to go to START window.
         