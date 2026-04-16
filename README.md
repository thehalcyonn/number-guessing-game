# number-guessing-game
# a small number guessing game
 # MADE BY - RAKSHIT THAKUR 
 import random

a = int(input("Enter your no :"))

number = random.randint(1, 10)



if  a < number:
    print( "Too low")

elif a > number:
    print( "Too high")

else:
    print("You win")  

print("Result number is:", number)
