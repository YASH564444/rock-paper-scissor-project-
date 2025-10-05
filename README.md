# rock-paper-scissor-project-
This is a simple command-line based Rock Paper Scissors game developed using Python. It allows a user to play the classic Rock-Paper-Scissors game against the computer. The program uses basic Python concepts like conditionals,  random number generation, and user input handling
"""
WORKFLOW OF PROJECT :
1 - Input from user(Rock, paper, scissor)
2 - Computer choice(Computer will chosse randomly not conditionally)
3 - Result print

Cases:
A - Rock
Rock - Rock - tie
Rock - Paper - Paper win
Rock - scissor - Rock win

B - Paper
Paper - Paper - tie
Paper - Rock - Paper win
Paper - Scissor - Scissor win

c - Scissor
Scissor - Scissor - tie
Scissor - Rock - Rock win
Scissor - Paper - Scissor win

"""

import random
item_list = ["Rock", "Paper", "Scissor"]

user_choice = input("Enter your move = Rock, Paper, Scissor= ")
comp_choice = random.choice(item_list)

print(f"User choice = {user_choice}, Computer choice = {comp_choice} ")

if user_choice == comp_choice:
    print("Both choose same: = Match Tie")

elif user_choice == "Rock ":
    if comp_choice == "Paper":
        print("Paper covers Rock = Computer")
    else:
        print("Rock smashes Scissor = You win")

elif user_choice == "paper" :
    if comp_choice == "Scissor":
        print("Scissor cuts paper, Computer Win ")
    else:
        print("Paper covers rock, You win")

elif user_choice == "Scissor":
    if comp_choice == "paper":
        print("Scissor cuts paper, You win")
    else:
        print("Rock smashes scissor, computer win")


        


    
