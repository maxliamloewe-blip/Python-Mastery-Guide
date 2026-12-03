# while loops 


# Function: 

#while loops repeat an action endlessly , as long as it's True 

# Syntax & Execution:

#Action automatically goes under conditions

# Example:

name = str(input("Enter your name: "))

while len(name) == 0:

       name = str(input("Enter your name: "))

print(f"Nice to meet you {name}")

#While the length of the name is 0, the question repeats itself endlessly

speed_limit = int(input("How high is the speed limit in km/h: : "))

pace = 0

while pace < speed_limit:

       pace += 1

print(f"The engine can drive up to {pace} km/h")

#Ass for the speed limit and adds 1 to pace till it's raquel to the input

      

      
