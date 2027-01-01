# Lesson 15 - Tic Tac Toe Part 3/3

Keep working in lesson13_14_15.py. In this lesson, you play by clicking
in the turtle window.

Before you start, turn your Lesson 14 main loop and test lines into
comments. Write your new functions above the commented lines.

**To see your turtle:**
1. Click Run once. The terminal will look stuck. That is normal.
2. Open the "Ports" tab (next to "Terminal").
3. Click the globe icon on "Turtle window (open this one)", port 6080.

Keep the turtle tab open. You can use it every time you run your code.

**To run your code again:**
1. Click the X on the turtle window to close it.
2. Click Run. Then go back to the turtle tab.

If you see red text after you close the window, that is normal.
If the program does not stop, click the bin icon on the terminal.

---------------------------------------------------------------

## Task 1: Record the click position
Create a function 'record_click_position(x, y)'. It turns a mouse
click into a row and a column.

1. Use 'global' for 'clicked_row' and 'clicked_col'
2. Work out the column and row:
        col = int(x // CELL_SIZE)
        row = int((BOARD_SIZE - y) // CELL_SIZE)
3. If 'row' and 'col' are both from 0 to 2, store them in
   'clicked_row' and 'clicked_col'

Test your function at the end of the file with:
clicked_row = None
clicked_col = None
record_click_position(400, 150)
print(clicked_row, clicked_col)

Output:
2 1

---------------------------------------------------------------

## Task 2: Wait for a click
Add 'import time' under 'import turtle'.

**Task 2a**:
Create a function 'wait_for_click()'.

1. Use 'global' for 'clicked_row' and 'clicked_col'
2. Set both variables to None
3. Use the following line to record the next click:
        screen.onclick(record_click_position)

**Task 2b**:
Add on to the function:

1. While 'clicked_row' is None:
        turtle.update()
        time.sleep(0.01)
2. Stop detecting clicks:
        screen.onclick(None)
3. Return 'clicked_row' and 'clicked_col'

Turn your Task 1 test lines into comments. Test your new function
with:
clicked_row = None
clicked_col = None
setup_turtle()
draw_grid()
print(wait_for_click())
screen.mainloop()

Click the middle square. You should see (1, 1) in the terminal.

---------------------------------------------------------------

## Task 3: Play by clicking
**Task 3a**:
Create a function 'get_player_move_turtle(board, current_symbol)'.

In a forever loop:
1. Call 'wait_for_click()' and store the answers in 'row' and 'col'
2. If that square on the board is empty:
        a. Set the square to 'current_symbol'
        b. Call 'draw_symbol()' to draw it
        c. Break out of the loop
3. Else, print "Spot already taken! Choose again."

**Task 3b**:
Turn your Task 2 test lines into comments. Then write the main game at
the end of the file:

1. Create the board using 'initialize_board()'
2. Assign "X" to 'current_symbol'
3. Assign None to 'clicked_row' and 'clicked_col'
4. Call 'setup_turtle()' and 'draw_grid()'
5. In a forever loop:
        a. Call 'get_player_move_turtle()'
        b. If there is a win, break the loop
        c. If the board is full, break the loop
        d. Update 'current_symbol' using 'switch_symbol()'
6. End off with 'screen.mainloop()'

---------------------------------------------------------------

## Task 4: Show the result
**Task 4a**:
Create a function 'display_message(message)'.

1. Lift the pen. Go to the middle of the board, then 50 lower.
2. Set the pen colour to "black"
3. Use the following line to show the message:
        pen.write(message, align="center", font=("Arial", 32, "bold"))

**Task 4b**:
Modify your main loop:
1. If there is a win, call 'display_message()' to show the winner, for
   example "Player X wins!"
2. Else if the board is full, call 'display_message()' to show
   "It's a draw!"

**Bonus**
1. Count the number of wins for each player
2. Create a computer player
