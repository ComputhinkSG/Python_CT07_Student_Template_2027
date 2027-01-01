# Lesson 16 - File IO

## Learning Exercise 0: Files and paths
Find out which folder your code runs in, and check if a file exists.

1. Import the 'os' library
2. Using 'os.getcwd()', store the folder your code runs in
3. Using 'os.path.join()', join the folder and "file.txt" into one
   path
4. Using 'os.path.exists()', check if the path exists
5. Print the path, and "exist" or "does not exist"

Note: new files are made in the folder that your code runs in. This
may not be the CT07_16 folder. Look for them in the file list.

---------------------------------------------------------------

## Learning Exercise 1: Write to a file
1. Using 'open()', open "manual_output.txt" in write mode ("w")
2. Using '.write()', write "Manual Write Example" into the file
3. Close the file using '.close()'
4. Click the file in the file list to check your text

Note: "w" replaces everything that is already in the file.

---------------------------------------------------------------

## Learning Exercise 2: Read a file
Before you start, click "manual_output.txt" in the file list. Then
click the "New File" icon and create "example.txt". Type 3 short lines
of made-up text in it, and save it (ctrl + s).

1. Open "example.txt" in read mode ("r")
2. Using '.read()', store all the text in a variable
3. Print the variable
4. Close the file

---------------------------------------------------------------

## Learning Exercise 3: Using 'with'
The 'with' keyword closes the file for you.

Example:
with open("name.txt", "r") as file:
    print(file.read())

1. Using 'with', open "example.txt" in read mode and print all the
   text
2. Using 'with', open "output.txt" in write mode and write
   "Hello, World!" into it

---------------------------------------------------------------

## Learning Exercise 4: Append to a file
Append mode ("a") adds new text to the end of a file.

1. Keep your code from Learning Exercise 3
2. Using 'with', open "output.txt" in append mode
3. Write 3 lines of text into it. Start each line with "\n".
4. Check that "output.txt" has 4 lines

---------------------------------------------------------------

## Learning Exercise 5: Write many lines
1. Create a list of 3 strings. End each string with "\n".
2. Using 'with', open "output.txt" in write mode
3. Using '.writelines()', write the whole list into the file

---------------------------------------------------------------

## Learning Exercise 6: Read many lines
1. Using 'with', open "example.txt" in read mode
2. Using '.readlines()', store all the lines in a list
3. Using a 'for' loop, print each line in this format:
    "Line: <your text>"
4. Using '.strip()', remove the extra new line from each line
