# Lesson 13 - Tic Tac Toe Part 1/3

Lessons 13, 14 and 15 build one game in lesson13_14_15.py.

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

## Recap 1: diceGuess function
Create a function named 'diceGuess' with 1 parameter, 'guess' (an
integer between 1 and 6). The function returns True if the guess
matches a randomly generated number between 1 and 6, and False
otherwise.

1. Import the 'random' library
2. Define the 'diceGuess' function with 1 parameter, 'guess'
        a. Using '.randint()', assign a random number between 1 and 6
           to the 'random_number' variable
        b. Return the boolean value of 'guess == random_number'

Usage example:
if diceGuess(5):
    print("Correct!")
else:
    print("Incorrect.")

---------------------------------------------------------------

## Task 1: Set up the window
1. Import the 'turtle' library
2. Create a constant 'BOARD_SIZE' and assign 800 to it
3. Create 'screen' using 'turtle.Screen()' and 'pen' using
   'turtle.Turtle()'
4. Create a function named 'setup_turtle()'. In the function:
        a. Set the width and height of the window to BOARD_SIZE
        b. Set the title to "Turtle Tic Tac Toe"
        c. Use the following line, so that (0, 0) is at the bottom
           left of the window:
           screen.setworldcoordinates(0, 0, BOARD_SIZE, BOARD_SIZE)
        d. Hide the turtle
        e. Set the speed and the pen size to 5
5. Call 'setup_turtle()'
6. End off with 'screen.mainloop()'

---------------------------------------------------------------

## Task 2: Draw the grid
Draw 2 lines down and 2 lines across to make 9 squares.

1. Under BOARD_SIZE, create a constant:
        CELL_SIZE = BOARD_SIZE // 3
2. Create a function named 'draw_grid()'
3. Using a 'for' loop where 'i' is 1, then 2:
        a. Draw a line from the bottom to the top of the window, at
           x = CELL_SIZE * i
        b. Draw a line from the left to the right of the window, at
           y = CELL_SIZE * i
4. Call 'draw_grid()' under 'setup_turtle()'

Hint: lift the pen before you move to the start of each line.

---------------------------------------------------------------

## Task 3: Draw X
Create a function 'draw_x(x, y)'. It draws a red X inside a square.
(x, y) is the bottom left corner of the square.

Copy + paste the below code:
def draw_x(x, y):
    padding = CELL_SIZE * 0.1
    pen.pencolor("red")
    pen.penup()
    pen.goto(x + padding, y + padding)
    pen.pendown()
    pen.goto(x + CELL_SIZE - padding, y + CELL_SIZE - padding)
    pen.penup()
    pen.goto(x + CELL_SIZE - padding, y + padding)
    pen.pendown()
    pen.goto(x + padding, y + CELL_SIZE - padding)
    pen.penup()

Test your function with:
draw_x(0, 0)

---------------------------------------------------------------

## Task 4: Draw O
Create a function 'draw_o(x, y)'. It draws a blue O inside a square.

1. Create a 'radius' variable and assign CELL_SIZE * 0.4 to it
2. Set the pen colour to "blue"
3. Lift the pen. Go to the middle of the square, then down by
   'radius'
4. Put the pen down and use '.circle()' to draw the O
5. Lift the pen

Test your function with:
draw_o(CELL_SIZE, CELL_SIZE)

Hint: a circle starts drawing from its bottom.

---------------------------------------------------------------

## Task 5: Draw a symbol
Create a function 'draw_symbol(row, col, current_symbol)'. It draws an
X or an O in any square, using the row and column.

1. Work out where the square starts:
        start_x = col * CELL_SIZE
        start_y = (2 - row) * CELL_SIZE
2. If 'current_symbol' is "X", call 'draw_x()' with start_x and
   start_y
3. If 'current_symbol' is "O", call 'draw_o()' with start_x and
   start_y
4. Delete your test lines from Tasks 3 and 4. Test your new function
   with:
        draw_symbol(0, 0, "X")
        draw_symbol(1, 1, "O")
        draw_symbol(0, 2, "X")

Row 0 is at the top of the window.
