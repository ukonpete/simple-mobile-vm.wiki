<wiki:toc max_depth="5" />

# VM Language

## Commands

### Arithmetic 
* **ADD**
(Add) - No Parameters - Add the top 2 values of the stack, then put result back onto stack
* **SUB**
(Subtract) - No Parameters - Subtract the top of the stack from the value below it, then put result back onto stack
* **MUL**
(Multiply) - No Parameters - Multiply the top 2 values of the stack, then put result back onto stack
* **DIV**
(Divide) - No Parameters - Divide the 2nd value on the stack by the top one. Truncate and discard the remainder, then put result back onto stack
* **NEG**
(Negate) - No Parameters - Negate the top of the stack

### Boolean/Comparetors 
* **EQUAL**
(Equal) - No Parameters - If the top two values on the stack are equal, push a 1; else push a 0
* **NOTEQL**
(Not Equal) - No Parameters - If the top two values  on the stack are not equal push a 1; else push a 0
* **GREATER**
(Greater Than) - No Parameters - If the top of the stack is greater than the value below it, push a 1; else push a 0
* **LESS**
(Less Than) - No Parameters - If the top of the stack is less than the value below it, push a 1; else push a 0
* ** GTREQL**
(Greater Than or Equal To) - No Parameters - If the top of the stack is greater than or equal to the value below it, push a 1; else push a 0
* **LSSEQL**
(Less than or Equal To) - No Parameters - If the top of the stack is less than or equal to the value below it, push a 1; else push a 0
* **NOT**
(Not) - No Parameters - If the top of the stack is 0 replace with a 1; else replace with a 0

### Stack Manipulation
* **PUSHC** (Push Constant) - [Command-Parameters](One Parameter) - Put the argument on the stack
* **PUSH** (Push) - [Command-Parameters](One Parameter) - Put the contents of the location specified by the argument on the stack (Argument Can be an actual memory value, a tag that matches a line of code or a variable)
* **POPC** (Pop Constant) - [Command-Parameters](One Parameter) - Put the top of the stack into the location specified by the argument. stack (Argument Can be an actual memory value, a tag that matches a line of code or a variable)
* **POP** (Pop) - No Parameters - Put the second value on the stack into the location specified by the top of the stack
* **CONTENTS** (Contents) - No Parameters - Replace the top of the stack with the contents of the location specified by the top of the stack

### Control
* **BRANCH**
(Branch) - [Command-Parameters](One Parameter) - Set the program counter to the location specified by the argument. (Argument Can be an actual memory value, a tag that matches a line of code, or a variable)
* **JUMP**
(Jump) - No Parameters - Set the program counter to the top of the stack
* **BREQL**
(Branch if Equal) - [Command-Parameters](One Parameter) - If the top of the stack is 0, branch to the argument (Argument Can be an actual memory value, a tag that matches a line of code, or a variable)
* **BRLSS**
(Branch if Less Than) - [Command-Parameters](One Parameter) - If the top of the stack is less than 0, branch to the argument (Argument Can be an actual memory value, a tag that matches a line of code, or a variable)
* **BRGTR**
(Branch if Greater Than) - [Command-Parameters](One Parameter) - If the top of the stack is greater than 0, branch to the argument (Argument Can be an actual memory value, a tag that matches a line of code, or a variable)
* **HALT**
(Halt) - No Parameters - Stop the Machine

### Input/Output
* **RDCHAR**
(Read Character) - No Parameters - Read a character from the keyboard and out its ASCII value on the stack
* **RDINT**
(Read Integer) - No Parameters - Read an Integer from the keyboard ad out it on the stack
* **WRCHAR**
(Write Character) - No Parameters - Write the top of the stack on the screen treating as an ASCII value
* **WRINT**
(Write Integer) - No Parameters - Write the top of the stack on the screen treating as a signed integer