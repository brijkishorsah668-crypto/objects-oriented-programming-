# objects-oriented-programming-
print('hello world')

x = 10      # Assigns 10 to x
x += 5      # Same as x = x + 5  (x is now 15)
x -= 3      # Same as x = x - 3  (x is now 12)
x *= 2      # Same as x = x * 2  (x is now 24)
x /= 4      # Same as x = x / 4  (x is now 6.0)

num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

total = num1 + num2
print("The sum is:", total)

name = "Alice"        # String (text)
age = 25              # Integer (whole number)
height = 5.6          # Float (decimal)
is_student = True     # Boolean (True or False)

print(f"{name} is {age} years old.")

age = 20
has_id = True

print(age >= 18 and has_id)   # True

colors = ["red", "blue"]
print("red" in colors)        # True

data = None
print(data is None)           # True

print(age < 18 or has_id)     # True
print(not has_id)             # False
