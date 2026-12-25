# C++ Stack Application Using Templates

## Project Overview
This project implements a menu-driven Stack application in C++ using class templates. It demonstrates how templates allow the same stack implementation to work with multiple data types.

## Features
- Implements Stack using C++ class templates.
- Supports five data types:
  - Integer (`int`)
  - Character (`char`)
  - Float (`float`)
  - Double (`double`)
  - String (`string`)
- Supports basic stack operations:
  - Push
  - Pop
  - Display
- Handles stack overflow and underflow conditions.
- Maintains independent stacks for each data type.
- Allows users to continue an existing stack or create a new stack.
- Menu-driven interface.

## Stack Configuration
- Maximum stack capacity: 5 elements
- Stack follows the LIFO (Last In, First Out) principle.

## Technologies Used
- Programming Language: C++
- Concepts: Class Templates, Lambda Expressions, Switch Statements, Stack Data Structure.

## How to Compile and Run

Compile:
```bash
g++ main.cpp -o stack_app
```

Run:
```bash
./stack_app
```

## Learning Outcomes
- Understanding C++ class templates.
- Implementing generic data structures.
- Understanding stack operations and LIFO behavior.
- Using lambda expressions in C++.
- Handling multiple data types with a single class implementation.
