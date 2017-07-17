# **Pre-discord Implementation**

Priority - High / Medium / Low

##Design Document(High)
### Assigned to: All
### Estimated Time: 2 hours

# Phase 1:

## Shell/File Reader
### Assigned to: Fayyaz
### Estimated time: 5 hours
Shell (Medium) - 
+ Read lines from command line
+ Validate command is a string parser can accept
+ Print views return by command engine (Low)                                                                                                                              File Reader (High) -
+ Read lines from file
+ Validate command is a string parser can accept
+ Unit tests

## Parser
### Assigned to: Micheal
### Estimated time: 5 hours
Parser (High)
+ Learn about ANTLR
+ Write backus naur form
+ Generate Parser in ANTLR
+ Validate syntax tree can be read by interpreter
+ Unit tests

## Interpreter(Visitor)
### Assigned to: Ben/Micheal
### Estimated time: 5 hours 
Interpreter (High)
+ Process syntax tree
+ Validate commands are legal
+ Run command
+ Unit test

## Command Engine
### Assigned to: Ryan and Ben
### Estimated time: 10 hours
Command Engine (High)
+ Write to file correctly
+ Selection
+ Projection
+ Renaming
+ Set union
+ Set difference
+ Cross product
+ Natural join (Low)

# Phase 2:

## Tester/DB Engine
### Assigned to: All
### Estimated time: 3 hours
Tester/DB Engine
+Write commands
+Write test cases to compare to
+Ensure correctness
