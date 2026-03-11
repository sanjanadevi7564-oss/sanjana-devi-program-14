stack = []

def push(payment):
    stack.append(payment)

def pop():
    if len(stack) == 0:
        print("No payment history")
    else:
        print("Removed:", stack.pop())

def display():
    print("Payment History:")
    for i in reversed(stack):
        print(i)

push("Fees Paid - Rs5000")
push("Fees Paid - Rs3000")
push("Fees Paid - Rs2000")

display()

pop()

display()# sanjana-devi-program-14
