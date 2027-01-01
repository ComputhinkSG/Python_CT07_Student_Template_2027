# Lesson 10 - Problem Decomposition: Bouncing Ball

You need the turtle window from Task 5 onwards.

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

## Task 1: Even or Odd
Create a function that takes in a number and returns whether it is
even.

1. Create a function named 'is_even()'
2. If the number is even, the function should return True
3. If the number is odd, the function should return False
4. Using the 'is_even()' function, loop through the list [3, 9, 2]
   and print each number in this format:
    "3 is an odd number"
    "9 is an odd number"
    "2 is an even number"

---------------------------------------------------------------

## Task 2: Age Group
Create a function that takes in someone's age and returns one of the
following:
1. 'Child' (below 13)
2. 'Teen' (13 to 20)
3. 'Adult' (21 to 64)
4. 'Senior' (65 and above)

Steps:
1. Define the function 'age_group()' with one parameter, 'age'
2. Use 'if..elif..else' statements to return the age group
3. Test your function with the ages 10, 16, 40 and 70

---------------------------------------------------------------

## Task 3: Quadruple the Number
1. Create a function named 'quadruple_number()' with 1 parameter
2. The function should return the number multiplied by 4
3. Using the function, print the quadruples of the following numbers:
    105 (ans: 420)
    24 (ans: 96)
    402 (ans: 1608)
    594 (ans: 2376)

---------------------------------------------------------------

## Task 4: A Function Within a Function
**Task 4a**:
Create a function 'square()' that takes in a number and returns the
number multiplied by itself.

Example:
square(5) >>> 25
square(7) >>> 49
square(3) >>> 9

**Task 4b**:
Create a function 'sum_of_squares()' that takes in 2 numbers. It
squares each number, then returns the sum. You must use the
'square()' function inside 'sum_of_squares()'.

Example:
sum_of_squares(3, 4) >>> 25
sum_of_squares(2, 7) >>> 53
sum_of_squares(9, 5) >>> 106

---------------------------------------------------------------

## Project: Bouncing Ball
Tasks 5 to 8 build one program. Add each task to the code from the
task before.

---------------------------------------------------------------

## Task 5: Creating a turtle window
By creating and using the following function, create a turtle window
that is 300 wide and 500 high:

setup_screen(screenWidth, screenHeight)
* Returns a window that is screenWidth x screenHeight

You will require the following:
1. import turtle
2. turtle.Screen()
3. .setup(width=???, height=???)
4. return
5. 'screenWidth' variable
6. 'screenHeight' variable

Use '.mainloop()' on the last line to keep the window open.

---------------------------------------------------------------

## Task 6: Creating a turtle object
By creating and using the following function, create a blue circular
turtle object with its pen lifted:

create_blue_ball()
* Returns a blue circular turtle object with its pen lifted

You will require the following:
1. turtle.Turtle()
2. .shape()
3. .color()
4. .penup()
5. return

---------------------------------------------------------------

## Task 7: Moving the turtle object
By creating and using the following function, move the ball by 'dx'
and 'dy' in a forever loop:

move_ball(ball, dx, dy)
* Moves the ball by 'dx' and 'dy'

You will require the following:
1. .setx() and .xcor()
2. .sety() and .ycor()
3. 'dx' variable (start with 2)
4. 'dy' variable (start with 2)

Remove the '.mainloop()' line. The forever loop keeps the window open.

---------------------------------------------------------------

## Task 8: Detecting the edge
**Task 8a**: x-axis
By creating and using the following function, make the ball bounce
off the left and right sides of the window:

check_x(ball, screenWidth)
* Returns True if the ball is past the left or right edge

You will require the following:
1. .xcor()
2. screenWidth/2
3. or
4. -screenWidth/2
5. dx *= -1

**Task 8b**: y-axis
By creating and using the following function, make the ball bounce
off the top and bottom of the window:

check_y(ball, screenHeight)
* Returns True if the ball is past the top or bottom edge

You will require the following:
1. .ycor()
2. screenHeight/2
3. or
4. -screenHeight/2
5. dy *= -1

---------------------------------------------------------------

## Challenge: Features to add
1. Leave a line trail as the ball bounces around
2. Change one of these each time the ball bounces:
        a. Colour of the ball
        b. Speed of the ball
        c. Shape of the ball
3. Use a variable to count the number of bounces
4. Exit the loop after 50 bounces
5. Use the 'time' library to run the program for a number of seconds
   chosen by the user
