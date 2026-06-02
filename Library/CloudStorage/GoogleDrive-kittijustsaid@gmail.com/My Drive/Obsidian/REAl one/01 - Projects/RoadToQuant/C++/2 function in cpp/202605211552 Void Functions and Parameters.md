---
date: 2026-05-21T15:52
tags:
  - Cpp
  - Programming
  - Functions
  - RoadToQuant
---

# 2.3 Void Functions and 2.4 Parameters and Arguments

---

> [!INFO] Overview
> Notes and examples from C++ Chapter 2.3 and 2.4 covering void functions (void return values) and an introduction to function parameters and arguments.

---
## 2.3 Void Return Values

Void functions are functions that do not return a value. Trying to use a void return value (such as printing it via `std::cout`) will result in a compiler error.

> [!EXAMPLE] Void Function Example
> ```cpp
> #include <iostream>
> 
> void printHi() { 
>     std::cout << "HI" << '\n'; 
> }
> 
> int main() {
>     printHi();
> 
>     // std::cout << printHi(); // ERROR: We cannot use this because void functions do not return a value.
>     return 0;
> }
> ```

### Chapter 2.3 Question A

Demonstration of calling multiple void functions in sequence:

> [!SOLUTION] Exercise Code
> ```cpp
> #include <iostream>
> 
> void printA() { std::cout << "A\n"; }
> void printB() { std::cout << "B\n"; }
> 
> int main() {
>     printA();
>     printB();
>     return 0;
> }
> ```

---

## 2.4 Introduction to Function Parameters and Arguments

Functions can take parameters as inputs to perform operations, and return values back to the caller.

### Reading Values and Performing Operations

Here, we define a helper function `getValueFromUser()` to fetch an integer input from the user. We then implement a `printDouble()` function to display the doubled value.

> [!SUCCESS] Refactored Implementation
> ```cpp
> #include <iostream>
> 
> int getValueFromUser() {
>     std::cout << "Enter an integer: ";
>     int input{};
>     std::cin >> input;
>     return input;
> }
> 
> void printDouble() {
>     int num{getValueFromUser()};
>     std::cout << num << " doubled is: " << num * 2 << '\n';
> }
> 
> int main() {
>     printDouble();
>     return 0;
> }
> ```

---

### Complete Combined Workspace Source Code

Below is the complete combined code file containing all the learning snippets, comments, and experiments:

> [!NOTE] Full Workspace Code
> ```cpp
> #include <algorithm>
> #include <iostream>
> #include <ranges>
> #include <string>
> #include <vector>
> 
> // learn c++ chapter 2.3: void return values
> // void printHi() { std::cout << "HI" << '\n'; }
> // int main() {
> //   printHi();
> //
> // //  std::cout << printHI(); // we can't use this becaue this is an error.
> //   return 0;
> // }
> 
> // Question A of 2.3
> // void printA() { std::cout << "A\n"; }
> // void printB() { std::cout << "B\n"; }
> 
> // int main() {
> //   printA();
> //   printB();
> // }
> 
> // 2.4 introduction to function parameters and arguements
> // int getValueFromUser() {
> //
> //   std::cout << "Enter an integer: ";
> //   int input{};
> //   std::cin >> input;
> //   return input;
> // }
> int getValueFromUser() {
>   std::cout << "Enter an integer: ";
>   int input{};
>   std::cin >> input;
>   return input;
> }
> 
> // int main() {
>   // int num{getValueFromUser()};
>   // std::cout << num << " dobuled is: " << num * 2 << '\n';
> // }
> 
> // if we want it -- output line -- into its own function
> void printDouble () {
>   int num{getValueFromUser()};
>   std::cout << num << " dobuled is: " << num * 2 << '\n';
> }
> 
> int main () {
>   int num {getValueFromUser()};
>   printDouble();
> } 
> ```
