import random

letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '#', '$', '%', '&', '(', ')', '*', '+']

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))


#My version

# result = []
# i = 1
# k = 1
# j = 1
#
# while i <= nr_letters:
#     result.append(random.choice(letters))
#     i += 1
#
# while k <= nr_symbols:
#     result.append(random.choice(symbols))
#     k += 1
#
# while j <= nr_numbers:
#     result.append(random.choice(numbers))
#     j += 1
#
# print(result)
# random.shuffle(result)
# print(result)
#
# delimiter = ""
# join_str_result = delimiter.join(result)
# print(f"Your password is: {join_str_result}")


# From the video 1

# our_range = range(0, nr_letters)
#
# password = ""
# for char in our_range:
#     password += random.choice(letters)
#
# for char in our_range:
#     password += random.choice(symbols)
#
# for char in our_range:
#     password += random.choice(numbers)
#
# print(password)


# From the video 2

password_list = []
our_range = range(0, nr_letters)
password = ""

for char in our_range:
    password_list.append(random.choice(letters))

for char in our_range:
    password_list.append(random.choice(symbols))

for char in our_range:
    password_list.append(random.choice(numbers))

print(password_list)
random.shuffle(password_list)
print(password_list)

for char in password_list:
    password += char

print(f"Your password is: {password}")
