number = []
num = int(input("how many numbers: "))

for n in range(num):
    x = int(input("enter number: "))
    number.append(x)

print("sum of numbers in the given list is:", sum(number))

Output:

how many numbers: 3
enter number: 6
enter number: 26
enter number: 8
sum of numbers in the given list is: 40

