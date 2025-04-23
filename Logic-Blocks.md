Blockly logic blocks are designed to enable visual programming of conditional operations using intuitive, drag-and-drop blocks. The core of this logic system revolves around the if-else structure, which allows users to execute specific actions based on whether a condition evaluates to true or false. These blocks typically include standard logic comparisons (like equals, greater than, or less than), Boolean operations (such as AND, OR, NOT), and nested conditional support for more complex decision-making.

The "if" block starts the conditional logic by evaluating a condition. Optional "else if" and "else" sections can be added to handle additional scenarios or provide a fallback action. This structure mirrors traditional programming logic, helping users understand fundamental programming concepts while maintaining readability and accessibility through visual code.

# Blocks

## logic_boolean

![Boolean](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/boolean.png?raw=true)
![Boolean options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/boolean%20options.png?raw=true)

Returns basic Boolean values: true and false, used to represent binary logic states in conditions and expressions.

## logic_compare

![Logic compare](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/logic_compare.png?raw=true)
![Logic compare options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/logic_compare_options.png?raw=true)

Evaluates relationships between values and returns the result as a boolean.

* =
  * Returns true if the operands are the same
* !=
  * Returns true if the operands are not the same
* <
  * Returns true if the left-hand side is less than the right-hand side
* <=
  * Returns true if the left-hand side is less than or equal to the right-hand side
* >
  * Returns true if the left-hand side is greater than the right-hand side
* >=
  * Returns true if the left-hand side is greater than or equal to the right-hand side

## controls_if

### If blocks
The simplest conditional statement is an if block, as shown:

![If block](https://github.com/google/blockly/wiki/if-if.png)

When run, this will compare the value of the variable x to 100. If it is larger, "What a big number!" will be printed. Otherwise, nothing happens.

### If-Else blocks
It is also possible to specify that something should happen if the condition is not true, as shown in this example:

![If else](https://github.com/google/blockly/wiki/if-else.png)

As with the previous block, "What a big number!" will be printed if x > 100; otherwise, "That's not very big." will be printed.

An if block may have zero or one else sections but not more than one.

### If-Else-If blocks
It is also possible to test multiple conditions with a single if block by adding else if clauses:

![If else if](https://github.com/google/blockly/wiki/if-else-if.png)

The block first checks if x > 100, printing "What a big number!" if it is. If it is not, it goes on to check if x = 42. If so, it prints "That's my lucky number." Otherwise, nothing happens.

An if block may have any number of else if sections. Conditions are evaluated top to bottom until one is satisfied, or until no more conditions are left.

### If-Else-If-Else blocks
As shown here, if blocks may have both else if and else sections:

![If else if else](https://github.com/google/blockly/wiki/if-else-if-else.png)

The else section guarantees that some action is performed, even if none of the prior conditions are true.

An else section may occur after any number of else if sections, including zero.

### Block Modification
Only the plain if block appears in the toolbox:

![If](https://github.com/google/blockly/wiki/if.png)

To add else if and else clauses, the click on the gear icon, which opens a new window:

![If open](https://github.com/google/blockly/wiki/if-open.png)

Drag else if and else clauses under the if block, as well as reordering and removing them. When finished, click on the gear icon, which closes the window, as shown here:

![If modify](https://github.com/google/blockly/wiki/if-modify.gif)

Note that the shapes of the blocks allows any number of else if subblocks to be added but only up to one else block.

## logic_operation

![Logic operation base](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/logic_operation.png?raw=true)

Evaluates a compound operation and returns the result as a boolean.

![Example of an And block](https://github.com/google/blockly/wiki/logic-and.png)
* AND
  * Returns true if both operands evaluate to true, else returns false

![Example of an or block](https://github.com/google/blockly/wiki/logic-or.png)
* OR
  * Returns true if either one of the operands evaluate to true, else returns false

## logic_negate

![Logic negate block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/not.png?raw=true)

Returns the inverse of an input boolean. Returns true if the input is false, and returns false if the input is true.

If no input is provided, a value of true is assumed, so the following block produces the value false.

Leaving an input empty is not recommended, however.

## logic_null

![Logic null block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/null.png?raw=true)

Returns null. This value evaluates to false.

## logic_ternary

![Logic ternary block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/test%20if%20true%20else.png?raw=true)

Looks at the expression in the test field, if it evaluates to true, this block returns the value in the "if true" block, else it returns the value in the "if false" block.

## WaitElement
![Wait block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/LogicBlocks/wait.png?raw=true)

Pauses execution of the following blocks for **input** seconds.