# Turing_Machine_Binary_Calculator
Problem Statement: PS07 – Turing Machine-Based Binary Arithmetic Processor  A web app that adds, subtracts, multiplies and divides binary numbers using Turing machines, and shows the tape, head movement and state changes step by step.  Built with plain HTML, CSS and JavaScript (no libraries, no installation).

Features
Binary addition, subtraction, multiplication and integer division
Live tape visualization with the head highlighted
Current state, step counter and the transition rule used at each step
Step, Back, Run, Skip to end, Reset buttons and a speed slider
Formal model M = (Q, Σ, Γ, δ, q0, B, F) and the full transition table shown in the app
Built-in test panel with 20 test cases (5 per operation) and PASS/FAIL results
Step counts for every test, so the operations can be compared
How to run
Download or clone this repository.
Open index.html in any browser (Chrome, Edge, Firefox).

To use it:

Enter binary numbers in A and B (0 and 1 only, up to 6 bits).
Choose the operation: +, −, × or ÷.
Click Load, then use Step or Run.
The result appears below the tape when the machine halts.
Click Run all tests to run the test cases.
Project files
File	Purpose
index.html	Page structure
style.css	Styling
script.js	Turing machine engine, operations, visualization and tests
How it works

Tape layout: _ A # B _ (A and B have the same length, # separates them).

The machine reads B from right to left and adds or subtracts each bit into the matching bit of A. The carry or borrow is remembered in the state of the machine.

Tape symbols (Γ):

Symbol	Meaning
0 1	Unprocessed bits
a b	Processed bits of A (result 0 and 1)
x	Processed bit of B
#	Separator
_	Blank

Operations:

Addition and subtraction: run directly as Turing machines. The transition function δ is generated in script.js by the buildTM function.
Multiplication: shift-and-add. The adder machine runs once for every 1 bit of B.
Division: repeated subtraction. The subtractor machine runs until it rejects (a borrow means A is smaller than B). The quotient is counted in JavaScript and the remainder is left on the tape.
Subtraction when A < B: the machine ends in the REJECT state and the app reports a negative result.
Division by zero: blocked with an error message.
Example inputs
Input	Output
101 + 11	1000
101 − 11	10
11 × 10	110
1010 ÷ 11	Quotient = 11, Remainder = 1
11 − 101	Negative result (A < B)
Limitations
Inputs are limited to 6 bits so the step count stays manageable.
Only non-negative integers are
