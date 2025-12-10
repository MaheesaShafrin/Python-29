# Python-29
Write a Python program to convert decimal number to an equivalent binary number.
def decimalToBinary(num):
    """This function converts decimal number to binary and prints it"""
    if num > 1:
        decimalToBinary(num // 2)
    print(num % 2, end="")

number = int(input("Enter any decimal number: "))
decimalToBinary(number)
Output
Enter any decimal number: 5
101
