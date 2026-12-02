# format specifiers in f-strings


# Function:

#Formatsoecifiers allow you to manipulate variables with in a f-string

# Syntax & Execution:

#Decimal places ( 1 )

#Place holder ( 2 )

#left aligned , right aligned and centred ( 3 )

#+ ( 4 )

#thousand place ( 5 ) 



# Example:

#( 1 )

price = 10.996276373637

print(f"This product costs {price:.2f}$")

#Prints This product costs 10.99$

#Change the number of decimal places with the integer 

#( 2 )

name = "Ben"

print("His name is {name:10}")

#Prints His name is        Ben

#The number suggests where the last value is, so the n is the 10th place after the 

empty space next to is 

print("His name is {name:010}")

#Prints  His name is 0000000Ben

#Same deal, only that the empty spaces are getting filled with 0's

#( 3 )

word = "Python"

print(f"test {word:>10} test")

#Prints test     Python test

print(f"test {word:<10} test")

#Prints test Python     test

print(f"test {word:^10} test")

#Prints test   Python   test

#Centers the the text 

#Starts from left to right, if 9 : test  Python   test

#( 4 )

depositation = 9,99$

print(f"You deposited {depositation:+} to your card")

#Prints You deposited +9,99$ to your card 

#( 5 )

number = 1000000000

print(f"{number:,}")

#Prints 1,000,000

















