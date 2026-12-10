# Taskcode
This is the language that is used between the Pi Pico and the Workers, it is more reduced in scope than Tasklang since it is meant for individualized, smaller scope jobs

Taskcode is a simple staticly typed, interpreted, non indentation sensible language for defining job conditions and tasks. This language cannot be directly executed by the workers and needs to be translated to a reduced, more efficient bytecode, this is a more human readable language por debuggind and development

# Syntax - WIP

A job is composed of 3 sections, the preamble, the tasks and the condition

## Preamble - WIP
Can only contain a 64bit unique job ID (in hexadecimal) introduced by `ID`, and comments
Optionally `RANDJUID` can be used to substitute generate a random one
## Taks - WIP
Contains the variables and constants used in the job between two lines of `--` (taskcode is a declaration before use language), and the instructions
## Condition - WIP
Only executes if no errors were triggered during the task, contains the `OUT` command followed by the variables that are to be output back to the scheduler
## Example - WIP
Below is a example of the syntax 
```
.preamble
ID A7F3C91E82D64B05
#This is a comment
.task
--
const int constant1 = 1234
int variable1 = 0
bool variable2 = 0
--
MULT constant1  constant1 variable3
#This is another comment
DIV constant1  variable1 variable1
.condition
OUT variable1
#This is a different comment
```

# Variables - WIP
Tasklang offers a number of variable types and prefixes
## Modifiers
### At the start of the variable type declaration
- `unsigned` variable type is unsigned, can only be positive value. Can be used in integers, fixed point and floats
- `128b` variable is 128 bits, can be used in integers, fixed point and floats
- `64b` variable is 64 bits, can be used in integers, fixed point and floats
- `16b` variable is 16 bits, can be used in integers, fixed point and floats
- `8b` variable is 8bits, can be used in integers, fixed point and floats
### At the end of the variable type declaration
- `[]` Array, works like in C, can be used in integers, fixed point and floats
## Integers
Declared as `int`, is by default signed 32bit
```
32b int myvariable = 123
```
## Fixed point - WIP
WIP
## Float
It is not reccomended to use floats since the ATtiny1614 doesn't have a FPU so it is done in software
By default it's signed and 32bits, can be declared as `float`
```
128b float myvariable = 123.4567
```
## Bool
Declared as `bool`, can be either 1 or 0
```
bool my variable = 0
```



