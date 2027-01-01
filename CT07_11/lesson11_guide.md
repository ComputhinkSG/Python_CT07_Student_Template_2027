# Lesson 11 - Turtle Race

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

## Project: Turtle Race
We are creating a turtle racing program. In this program, there
will be 3 turtles at the starting line. The user will be given
a choice on which one will win.

Once the user has made their choice, the turtles will move in
random distances and directions toward the finishing line until
one of them crosses it.

We will work on each section of the program one at a time until
we have a complete program.

---------------------------------------------------------------

## Task 1: Setting Up the Screen
Let's start by creating a window that is "forestgreen" in colour,
and 600 in width and height

1. Import the 'turtle' module
2. Assign 'turtle.Screen()' to a variable 'window' to create a
   window for your turtle graphics.
3. Use '.setup(width=???, height=???)' on 'window' where '???'
   is the desired width and height of the window
4. Set the background colour of the window to "forestgreen"
   using '.bgcolor()'

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 2: Drawing the finish line
Adding on to your previous answer, create a line of black
squares at y = 250 by creating a black square turtle object
and stamping it from x = -300 to x = 300 at 25 pixel-
intervals

1. Create a turtle object named 'pen'
2. Lift the pen up
3. Using '.shape()', set the turtle object's shape to "square"
4. Using '.sety()', set turtle object's y position to 250
5. Using a 'for i in range()' loop, use the 'i' variable to
   create a stamp of 'pen' turtle object from x = -300 to
   x = 300 at 25-pixel intervals:
        a. Set 'pen' turtle's x coordinate using '.setx()'
        b. Stamp a copy of 'pen' turtle at its current
           position using '.stamp()'

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 3: Drawing the start line
Adding on to your previous answer, use the 'pen' turtle object
you have created earlier to draw a horizontal yellow start
line at y = -250.

1. Using '.goto()', set 'pen' turtle's coordinates to
   (-300, -250)
2. Using the following commands, set the colour of 'pen' to
   "yellow", set heading to 0 and move forward by 600
   before hiding the turtle:
        a. '.pendown()'
        b. '.color()'
        c. '.seth()'
        d. '.forward()'
        e. '.hideturtle()'

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 4: Create the first racer
Adding on to your previous answer, create a red, turtle-shaped turtle
object called 'racer1'. Place it on the start line and write a
made-up name above it. (The slides call the racers Sally, Bob and
Keith.)

1. Using 'turtle.Turtle()', create a 'racer1' turtle object
2. Lift the pen using '.penup()'
3. Using '.seth()', set the heading to 90
4. Using '.shape()', set the shape to "turtle"
5. Using '.color()', set the colour to "red"
6. Using '.goto()', move the turtle to (0, -250)
7. Using '.write("???", align="center", font=("Arial", 20))', put a
   made-up name above the turtle

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 5: Create two more racers
Adding on to your previous answer, repeat what you have done to
create the following turtles. Give each one its own made-up name.
1. racer2:
    Colour: "blue"
    Starting position: (-200, -250)
2. racer3:
    Colour: "white"
    Starting position: (200, -250)

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 6: Input to guess the race winner
Adding on to your previous answer, ask the user to guess the
winner and store the user's response in the 'guess' variable

1. Using 'input()', ask the user to "Guess the winner! " in
   the terminal.
2. Store the user's response in the variable 'guess'

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 7: Racing loop
Adding on to your previous answer, import the 'random' library
and create a forever loop that will set each racing turtle's
heading and number of steps forward randomly until one of them
crosses y=250 where the finish line is.

1. Initiate a variable 'winner' and assign it an empty string
2. Put the pen down for all 3 racers.
3. In a forever loop:
    a. Use '.seth()' and '.randint()' to set each racing
       turtle's heading to between 75 and 115 randomly
    b. Use '.forward()' and 'randint()' to move each racing
       turtle forward by between 1 and 20 randomly
    c. Using '.ycor()', create an 'if..elif..elif' statement
       that checks if any of the racing turtle's y coordinate
       is higher than y = 250.
            i. If true, set the 'winner' variable to the
               winning racer's name and 'break' out of the
               forever loop.

Tip: Use '.mainloop()' at the end of your program to keep the
window open

You should see this when you run the program! (Refer to slides)

---------------------------------------------------------------

## Task 8: Check if user's guess is correct
Adding on to your previous answer, check if the user's guess is
correct by comparing the 'winner' variable to 'guess'. Announce
if the user got the right answer in the terminal.

1. Using an 'if..else' statement, check if the user's guess is
   the winner.
    If the user was right,
        print "Your guess was correct!"
    Else,
        print "The winner was <winner>" and "Better luck next
        time!"

Tip: Use '.mainloop()' at the end of your program to keep the
window open

Your turtle racing program is now complete!

Note: capital letters count. The guess must match the name exactly.
