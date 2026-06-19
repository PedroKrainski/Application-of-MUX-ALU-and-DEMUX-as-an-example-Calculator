# Application-of-MUX-ALU-and-DEMUX-as-an-example-Calculator
In this project, a program was created in Python to illustrate the operation of the physical components MUX, ALU and DEMUX within a processor or chip in a calculator.

--------------------------------------------------------------------------------------------

N1 = float(input("Enter the first number: "))  # INPUT/DATA BIT, Data Bit Stored in the Input Flip-Flop

Op = str(input("Enter the operation (+, -, *, /): "))  # Chosen operation / ALU COMMAND, Control Flip-Flop Selection Bit

N2 = float(input("Enter the second number: "))  # INPUT/DATA, Data Bit Stored in the Input Flip-Flop

# Here the MUX will select which operation will be sent to the ALU
# MUX inputs are represented by the if and else statements

if Op == "+":
    Result = N1 + N2
elif Op == "-":
    Result = N1 - N2
elif Op == "*":  # The ALU will perform the calculation
    Result = N1 * N2
elif Op == "/":
    Result = N1 / N2
else:
    print("Invalid option!")  # How the processor was programmed to handle errors
    Result = None

# Output that the DEMUX will select depending on the received input
if Result is not None:
    print(f"\n{N1:g} {Op} {N2:g} = {Result:g}")