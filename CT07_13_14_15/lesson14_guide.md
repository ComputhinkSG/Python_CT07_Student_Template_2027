# Lesson 14 - Tic Tac Toe Part 2/3

Keep working in lesson13_14_15.py. In this lesson, you test the game
in the terminal.

Before you start, turn the lines from setup_turtle() down to
screen.mainloop() into comments. Write your new functions above those
comments.

---------------------------------------------------------------

## Task 1: Make the board
Create a function 'initialize_board()' that returns a 3x3 board. The
board is a nested list. Each item is a space (' ').

1. Create an empty list, 'board'
2. Using a 'for' loop, repeat 3 times:
        a. Create an empty list, 'row'
        b. Using another 'for' loop, add a space (' ') to 'row' 3
           times
        c. Add 'row' to 'board'
3. Return 'board'

Test your function at the end of the file with:
board = initialize_board()
for row in board:
    print(row)

Output:
[' ', ' ', ' ']
[' ', ' ', ' ']
[' ', ' ', ' ']

---------------------------------------------------------------

## Task 2: Get the player's move
Create a function 'get_player_move(board)'.

1. Ask the user "Enter row (0-2): " and store it as an integer in
   'row'
2. Ask the user "Enter column (0-2): " and store it as an integer in
   'col'
3. Use 'row' and 'col' to set that square on the board to "X"

Then create the main loop at the end of the file:
1. Repeat 9 times
2. In the loop, call 'get_player_move(board)', then print each row of
   the board

---------------------------------------------------------------

## Task 3: Check if the board is full
**Task 3a**:
Create a function 'check_full(board)'.

1. Using a nested 'for' loop, go through every square on the board
2. If a square is a space (' '), return False
3. After the loops, return True

**Task 3b**:
In your main loop, after printing the board:
1. Call 'check_full(board)'
2. If it returns True, print "Board is full." and break the loop

---------------------------------------------------------------

## Task 4: Switch players
Create a function 'switch_symbol(current_symbol)'.

1. If 'current_symbol' is "X", return "O". Else, return "X".
2. Add a second parameter, 'current_symbol', to 'get_player_move()'.
   Set the square to 'current_symbol' instead of "X".
3. Above your main loop, create a 'current_symbol' variable and assign
   "X" to it
4. In your main loop, pass 'current_symbol' to 'get_player_move()'
5. On the last line of the loop, update 'current_symbol' using
   'switch_symbol()'

---------------------------------------------------------------

## Task 5: Check for a win
**Task 5a**:
Under CELL_SIZE, create a constant nested list called
'WIN_CONDITIONS'. It holds every way to win. Each way is a list of 3
(row, col) pairs.

There should be 8 items in total:
1. 3 rows
2. 3 columns
3. 2 diagonals

Example of the first item:
WIN_CONDITIONS = [
    [(0, 0), (0, 1), (0, 2)],
    ...
]

**Task 5b**:
Create a function 'check_win(board)'.

1. Loop through each item in WIN_CONDITIONS
2. Get the 3 squares from the board
3. If all 3 squares are the same, and the first one is not a space
   (' '), return True
4. After the loop, return False

Then modify your main loop. After printing the board:
1. If 'check_win(board)' returns True, print who wins, for example
   "X wins!", and break the loop
2. Check for a win before you check if the board is full

Test your game with these moves (row, column):
1. 0 0, then 1 0, 0 1, 1 1, 0 2. X wins!
2. 0 0, then 0 1, 0 2, 1 1, 1 0, 1 2, 2 1, 2 0, 2 2. Board is full.
