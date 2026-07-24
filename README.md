# Rym
Rym is a stack based language.

It works like Forth but more modern and readable.
Honestly, Rym is the C++ or Rust of the C. It's similar, but also more complex and secure.
The goal is to run the code with the same speed as Forth while we have a lot of new features (just like Rust for C).

The goal is to provide a modern, safe and memory efficient language for embedded development.

The language works around *words* and the *stack*.
It doesn't allocate any memory on the heap, which means there isn't any latences or fragmentation.
So Rym is incredible for criticals operations.

Rym has its own real-time system which means we can create native lightweight multitasking programs easily.

Rym can use itself as a scriptable language. In C, people usually use embedded scriptable language,
but in Rym we can embedded Rym scripting directly, so there is only one language in the projects.

Rym is a typed programming language, so we have to provide the goods types for data else compiler does put an error.
It allows us to don't have any type error during the execution.

Rym manage native slice strings. Slice strings are a pointer to the first character with a length.
With this architecture, we can easily cut a strings and operate with substrings without allocate memory.
They are not allocate on the heap.

The language use an error return system like in Rust, which means that we can catch all of the errors and react to them.
It's another secure feature that make all the things better than with standard forth.

## Syntax
### Stack manipulations
```
3 dup 4 swap
```
The result on the stack will be :
```
| 3 |
| 4 |
| 3 |
```
First I push 3 on the stack, then I duplicate it, I push 4 (3 3 4), and finally I swap them (3 4 3).

### Words definition
Words are like functions but more powerful and directly add to the language.
```
fn sqrt ( i32 -- i32 )
    dup *
;

4 sqrt // It returns 16
```
- `;` is used to finish a word.
- Inside the parentheses, you specify the data types that must be on the stack and the data types that will be there at the end of the function.

> Note that we may choose not to use any input values from the stack and not to return a value; in this case, we write `( -- )`.

### Loops
```
10 	// the limit 
0  	// the start value 
do
    i .
2 +loop	// increase i by 2
```
This loop is equivalent to a for loop in C just like that :
```C
for (int i = 0; i < 10; i += 2)
    printf("%d", i);
```

```
begin
    1 break-if
    2 *
again
```
- `begin` save its code address.
- `again` jump to the begin code address.
- `break-if` leave the loop if the stack value is one.

### Control operations
```
18 dup
16 >= if 
     "true" .
else
     "false" .
endif
```
Here we just verify if 16 is bigger or equals to 18. If yes we print "true", else "false". 

```
15
match
    18    => "You're eighteen." . end-match
    18 65 in "You work everyday" . end-match
    65 >= => "You're too old" . end-match

    "Default mode" . 
end-with
```
Rym has patern matching. The program above verify the age.

- `=>`: Executes if the evaluated value matches the given value or if the condition evaluates to true. 
- `in`: executes if the evaluated value falls within the specified range."

### Computation
```
1 2 + 4 *
```
This code is equivalent to 4 * (2 + 1).

### Pointers
Pointers have to be aligned with memory, else the compilers will be angry.
```
let variable
42 variable ! // store 42 at the address 'variable' 
variable @ .  // print the value store at the address 'variable'
```
- `!` store a value to an address.
- `@` read a value from an address.

### Multitasking
```
fn task1 ( -- )
    begin
        // First task
    again
;

' task1 spawn
begin
    // Second task
again
```
- `'` push the address of the words after it on the stack.
- `spawn` executes the code pointed to by the pointer on the stack.

## Roadmap
### 1. Forth
The first step is to create a forth interpreter in C.
That's very important to validate that I am able to create a custom programming language.

### 2. Create a small compiler/interpreter
Okay now I am into the language creation. So here I transform Rym code into IR and I check if there are issues.
After 5 years with C compiler errors, Python interpreter errors and Lua issues, it's my turn to write "Syntax error" or "Stack overflow" to other dev.
I also have to make an interpreter because we have embeddable scripting features.
All of these programs have to be the suckless as possible, and the more optimizable I can.

### 3. Compile IR to languages
Here we finish the language by creating a compiler to transform IR code to other code.
The targets platforms for now are :
- modern C (C99) and old ANSI C (C89)
- B language (why not?)
- RISC-V ASM
- ARM ASM
- x86 ASM
- 6502 ASM

### 5. Create the ecosystem
I want to make a standard library to create Unix/Windows applications.
I also want to build an entire operating system for modern MCUs like ESP32, RP2040, or even STM32.
The only problem is that ESP32 is a proprietary xtensa architecture, so I probably have to make an Arduino IDE backend for my IR.
