# lab5-Goebel879
lab5-Goebel879 created by GitHub Classroom
def user_Input(terms):
    if(input_user1 > 0):
        return True
    else:
        print("Please enter a positive integer.")

def gen_Fibonacci(terms):
    forL = terms//2
    x1 = 0
    x2 = 1
    x = forL
    for x in range(forL):
        print_Fibonacci(x1,x2,forL)
        x1+= x2
        x2+= x1
def print_Fibonacci(termA, termB,cycle):
    if(cycle%2 == 0):
        print(termA,termB,end = " ")
    else:
        print(termB,end = " ")
input_user1 = 0
input_user = input("User input: ")
input_user1 = int(input_user)
x = user_Input(input_user1)
if(x == True):
    gen_Fibonacci(input_user1)
