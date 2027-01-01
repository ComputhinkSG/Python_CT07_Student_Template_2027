# Lesson 9 - Introduction to Functions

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

## Recap 1: Input Processing
Create a program that will ask the riddle:
"What has to be broken before you can use it?"

The user's answer is correct if it has the word "egg" in it, in any
capitals and with any other words.

All of the following responses must be evaluated as a correct
answer:
1. An egg
2. EGG
3. eGG
4. egg obviously
5. iT MuSt Be An EgG

You may use the following steps as a guide:
1. Ask the user the riddle and store their response in 'userInput'
2. Create an 'isCorrect' variable with the boolean value 'False'
3. Using '.lower()', convert all letters of the response to lowercase
4. Using '.split()', convert the sentence into a list
5. Use a 'for' loop to go through the list, using 'if' to check if
   any of the items is "egg"
        If an item in the list is "egg", change the variable
        'isCorrect' to 'True'
6. If 'isCorrect' is 'True', print "Correct! Well done."
7. Else, print "That's not correct. Try again!"

---------------------------------------------------------------

## Recap 2: Turtle Drawing
**Recap 2a**:
Using the 'turtle' library, create a 200x200 window

1. Import the 'turtle' library
2. Using '.setup()', create a window 200 in width and 200 in height
3. Add a '.mainloop()' function to keep the window open

**Recap 2b**:
Modify your previous code to create a blue arrow as your turtle.

1. Create a turtle called "artist" using 'turtle.Turtle()'
2. Using '.shape()', change the turtle shape to "arrow"
3. Using '.color()', change the turtle colour to "blue"

**Recap 2c**:
Modify your previous code to draw the shape of a compass rose (shown
on screen)

1. Use '.penup()' and position the turtle at (0, 0) using '.goto()'
2. Point the turtle towards North ("90") using '.seth()'
3. Use '.pendown()' and move forward by 60
4. Using '.right()', turn the turtle 90 degrees to the right
5. Using a 'for' loop, draw a circle by moving 1 step each time
   before turning 1 degree to the right, 360 times

**Recap 2d**:
Modify your previous code to print the position of your turtle at
the end of the drawing, in this format:

    Current turtle position: <x>, <y>

---------------------------------------------------------------

## Task 1: Square
Create a function that draws a square. Then use it to draw the
pattern shown on the screen: a row of 6 squares, then 4, then 2, like
an upside-down triangle.

1. Import the 'turtle' library
2. Set up the screen using 'turtle.Screen()'
3. Create a function, 'draw_square()', that draws a 20x20 square
4. Using 'for' loops and the 'draw_square()' function, draw the
   pattern
5. You will have to reposition your turtle before calling the
   'draw_square()' function each time

---------------------------------------------------------------

## Task 2: Square in a Square
Use a function with a parameter to draw 7 squares inside each other.

1. Import the 'turtle' library
2. Create a 400x400 screen
3. Create a function 'draw_square()' with a 'size' parameter
4. The function draws a square with sides of 'size'. The middle of
   the square is at (0, 0).
5. Using a 'for' loop and the 'draw_square()' function, draw 7
   squares with the following sizes:
        50, 100, 150, 200, 250, 300, 350

---------------------------------------------------------------

## Task 3: Shape Creator
Create a function that draws any shape, when you give it the length
and the number of sides.

1. Create a function called 'draw_shape()' with 2 parameters:
        a. 'length'
        b. 'num_sides'
2. Inside the function, work out how much the turtle turns at each
   corner. Then draw the shape.
3. Using the 'draw_shape()' function, draw the following:
        a. Pentagon (5 sides)
        b. Hexagon (6 sides)
        c. Octagon (8 sides)
        d. Decagon (10 sides)

Hint:
The turtle turns 360 degrees in all when it goes round a shape.

---------------------------------------------------------------

## Task 4: Drawing a House
Draw a house made of a square and a triangle, using the
'draw_shape()' function from Task 3.

1. The square is 100x100. Each side of the triangle is 100.
2. The triangle sits exactly on top of the square.

You may refer to the following as a guide:
1. Import the 'turtle' library
2. Set up a window
3. Create a turtle object and lift the pen to move without drawing
4. Define the 'draw_shape()' function
5. Define a 'draw_house()' function that uses 'draw_shape()' to draw
   a square, then a triangle
6. Call 'draw_house()'
