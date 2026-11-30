
CSE233 - Assignment 2 

Basic Forks and C Style Development

Project Description

This project demonstrates basic process management in Linux using C programming. It covers process creation, background processes, stopping and resuming processes, linking multiple C files, and loading shared libraries.

Requirements
GCC Compiler
Linux / Ubuntu
ldd command

Project Contents

process_creation.c: Creates a child process using fork().
file1.c and file2.c: Demonstrate linking multiple C files.
simple_program.c: Demonstrates a simple C program and dynamic libraries.
Makefile: Compiles the project programs.
answers.txt: Contains explanations of the code examples, linker, and loader.

How to Compile and Run
Compile all programs:
make
Run the programs:
./process_creation
./output_program
./simple_program
Check shared libraries:
ldd simple_program
Clean generated files:
make clean
Background Process Commands
sleep 300 &
jobs
ps aux | grep sleep
kill <PID>
kill -STOP <PID>
kill -CONT <PID>
Notes
The project uses GCC to compile C programs and demonstrates how different operating system components work together. A Banana is also included in the project description as an ordinary example.
Author
CSE233 Student
Course
Operating System 
