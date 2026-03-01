Task 1: Check if a Number is Even or Odd
Problem Statement: Write a Python program that takes an integer input from the user and checks whether the number is even or odd using an if-else statement.

# Task 1: Even or Odd Checker
# Takes an integer input from the user
number = int(input("Enter a number: "))

# Checks whether the number is even or odd using an if-else statement
if number % 2 == 0:
    # Displays the result accordingly
    print(f"{number} is an even number.")
else:
    # Displays the result accordingly
    print(f"{number} is an odd number.")  

    # Task 1: Even or Odd Checker
# Takes an integer input from the user
number = int(input("Enter a number: "))

  

  Task 2: Sum of Integers from 1 to 50 Using a Loop
Problem Statement: Write a Python program that uses a for loop to iterate over numbers from 1 to 50 and calculates their total sum.

# Task 2: Accumulating a Sum
total_sum = 0

# Uses a for loop to iterate over numbers from 1 to 50
# Note: range(1, 51) ensures 50 is included
for i in range(1, 51):
    # Calculates the sum of all integers in this range
    total_sum += i

# Displays the final sum
print(f"The sum of numbers from 1 to 50 is: {total_sum}")



git coommand
git config --global user.name "Parth1784"
git config --global use.email "mandalparth6@gmail.com"
git config --global color.ui auto 
git init 
git remote add origin https://github.com/Parth1784/python-assignments-2.git
