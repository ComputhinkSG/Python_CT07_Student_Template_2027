# Lesson 12 - Function Practice

## Task 1: Build a Game Menu Screen
Create a "first screen" for a game. It shows a title, a welcome
message, the rules and a menu. Each function has one job.

Write these 5 functions:

**Function 1**: print_title()
* Prints a title banner for your game
* Prints two welcome lines under the banner

**Function 2**: draw_separator()
* Prints "=" * 45 to make a line across the screen

**Function 3**: print_rules()
* Prints the heading "Rules:" and 3 rules

**Function 4**: show_menu()
* Prints the heading "Menu:" and 3 options

**Function 5**: game_intro()
* Calls the other functions in this order:
        title, separator, rules, separator, menu, separator

Call game_intro() on the last line to show the whole screen.

---------------------------------------------------------------

## Task 2: Build a Quest Board
Create a program that prints quest notices. Changing the inputs of
the functions changes what gets printed.

Write these 3 functions:

**Function 1**: print_quest_header(quest_name, reward)
* Prints the board title, the quest name, the reward and a line of "="

**Function 2**: print_quest_details(location, danger_level)
* Prints the location and the danger level
* Uses if/elif/else to print different advice when danger_level is
  "low", "medium", "high" or something else

**Function 3**: show_quest_board(quest_name, reward, location,
                                 danger_level)
* Calls the other 2 functions and passes the values along

Call show_quest_board() twice with 2 made-up quests.

Example:
    ***** QUEST BOARD NOTICE *****
    Quest: Rescue the Lost Owlbear
    Reward: 120 gold
    ==============================
    Location: Whispering Forest
    Danger Level: medium
    Advice: Travel in pairs.

---------------------------------------------------------------

## Task 3: Boss Fight
Build a boss fight using functions that return values.

Sample Code (Copy + Paste the below code):
import random

# Write your functions here

monster_name = "Cave Slime King"
monster_hp = 25
danger_level = "medium"
reward = 100

print("=== BOSS FIGHT ===")
print(f"Enemy: {monster_name}")
print(f"Monster HP (start): {monster_hp}")

# Uncomment after Task 3a
# attack_roll = roll_dice(20)
# print(f"Attack roll: {attack_roll}")

# Uncomment after Task 3b
# damage = calculate_damage(attack_roll)
# print(f"Damage dealt: {damage}")

# Uncomment after Task 3c
# monster_hp = apply_damage(monster_hp, damage)
# print(f"Monster HP (after): {monster_hp}")

# Uncomment after Task 3d
# gold_reward = calculate_reward(reward, danger_level)

# Uncomment after Task 3e
# get_battle_message(monster_name, monster_hp, gold_reward)
# print("=== END OF TURN ===")

Write each function under "# Write your functions here". Then
uncomment the lines for that task and run your code.

**Task 3a**: roll_dice(sides)
* Returns a random whole number from 1 to 'sides'

**Task 3b**: calculate_damage(attack_roll)
* Create 'weapon_bonus', a random number from 1 to 5
* Add it to 'attack_roll' to get the damage
* If 'attack_roll' is 18 or more, double the damage
* Return the damage. Do not print inside the function.

**Task 3c**: apply_damage(current_hp, damage)
* Subtract the damage from the HP
* If the new HP is below 0, set it to 0
* Return the new HP. Do not print inside the function.

**Task 3d**: calculate_reward(base_gold, danger_level)
* Convert 'danger_level' to lowercase
* Choose a multiplier:
        low: 1.0
        medium: 1.5
        high: 2.0
        anything else: 1.2
* Return the base gold x the multiplier, as a whole number
* To test it, print 'gold_reward'. You should see 150. Remove the
  print after you have checked.

**Task 3e**: get_battle_message(monster_name, monster_hp, gold_reward)
* If 'monster_hp' is 0, print a victory message with the monster's
  name and the gold earned
* Else, print a message with the monster's name and its HP left
* This function prints. It does not return anything.
