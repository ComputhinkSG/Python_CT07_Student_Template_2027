# Lesson 8 - Input Validation

Note: use made-up names, numbers and passwords in this lesson. Never
type your real ones.

## Recap 1: List Manipulation
You have a list of student index numbers who attended the Math
Enrichment class. Some students were recorded more than once by
mistake. Clean the list so that each student appears only once.

student_indexes = [1042, 1099, 1031, 1120, 1075, 1042, 1108,
                   1019, 1063, 1099, 1156, 1027, 1084, 1111,
                   1031, 1143, 1055, 1108, 1070, 1132, 1055,
                   1168, 1020, 1084, 1175]

1. Create a cleaned list where each student appears once.
2. Sort the cleaned list in ascending order.
3. Print the final list.
4. Print how many duplicates were removed.
5. Print how many students attended the class.

---------------------------------------------------------------

## Task 1: Data Format Check
For each part, keep asking until the input is valid.

**Task 1a**:
Ask the user for their first name.
A valid name contains letters only.

**Task 1b**:
Ask the user for their age.
A valid age contains digits only.

**Task 1c**:
Ask the user for a username.
A valid username contains only letters and numbers. It has no
special characters.

---------------------------------------------------------------

## Task 2: Length Check
Use a while loop for each part.

**Task 2a**:
Ask the user for their phone number until it is valid.
A valid phone number has exactly 8 digits and nothing else.

**Task 2b**:
Ask the user for a username until it is valid.
A valid username is 5 to 18 characters long.

---------------------------------------------------------------

## Task 3: Range Check
Use a while loop for each part.

**Task 3a**:
Ask the user for their birth year until it is valid.
A valid year is between 1900 and the current year.

**Task 3b**:
Ask the user for a volume setting until it is valid.
A valid volume is a number between 0 and 100.

Hint: use .isdigit() to check the input first. Then change it to a
number using int().

---------------------------------------------------------------

## Task 4: Mocking Text Generator
Create a program that turns a sentence into text with capital and
small letters taking turns. Spaces do not use up a turn.

For example, "Hello my name is James" becomes
"HeLlO mY nAmE iS jAmEs"

1. Using 'input()', ask the user for a sentence
2. Use a loop to go through each letter of the sentence
3. Alternate between '.upper()' and '.lower()' for each letter
4. Print the result

---------------------------------------------------------------

## Task 5: Slice String

word = "SINGAPORE"

Slice the string and print these words:
1. SING
2. GAP
3. PORE
4. SNAOE

Hint: word 4 needs a slice with a step.

---------------------------------------------------------------

## Task 6: Palindrome
A palindrome reads the same backwards and forwards.

Ask the user for a word and check if it is a palindrome. Keep asking
for words until the user types "end".

You can try these words:
civic, kayak, level, madam, radar, refer, rotator, tenet, racecar,
deified, stats, wow

---------------------------------------------------------------

## Task 7: Presence and Existence Checks
You are hosting a birthday party and have invited your friends.

friends = ["Alice", "Bob", "Carl", "Dylan"]

Write a program that asks for the visitor's name and checks:
1. if a name was entered (presence check)
2. if the name is in your friends list (existence check)

If no name was entered, ask again.
If the name is in the list, welcome the visitor. Else, tell them they
cannot enter.

---------------------------------------------------------------

## Task 8: Format Check
Ask the user for a made-up NRIC, like S1234567A, and check its format.

A valid NRIC must:
1. be 9 characters long
2. start with S, T, F, G or M
3. have 7 digits in the middle
4. end with a capital letter

Print whether the NRIC is valid.

Hint: check the length first.

---------------------------------------------------------------

## Task 9: Password Validation
A website requires all passwords to:
1. Be at least 8 characters long
2. Contain an upper case and a lower case letter
3. Contain a number
4. Have no other characters except letters and numbers

Write a program that asks the user for a made-up password, and checks
if it fits all the rules.

Hint: create a variable for each rule and set it to False. Change it
to True when the password passes that rule.

You may use these passwords to test your program:
1. PassW0rd
2. H3ll0W0r1d
3. BestF00d
4. pa55Me
