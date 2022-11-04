# Text

Examples of pieces of text are:

"thing #1"
"March 12, 2010"
"" (the empty text)
Text can contain letters (which may be lower-case or upper-case), numbers, punctuation marks, other symbols, and blank spaces between words. (The non-Blockly term for all of these different types of text is [character](https://en.wikipedia.org/wiki/Character_(computing)).)

# Blocks

## Text

![Text](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/TextBlock.png?raw=true)

This is a basic string block. This block takes text as input that can be used as a parameter in other blocks.

## Create Text Block

![Create Text Block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/CreateText.png?raw=true)

Creates and returns a text by combining the given texts in order from top to bottom. Press the "+" button to add more slots for more texts and the "-" button to remove slots.

## To variable append text

![AppendTextToVariableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/AppendTextToVariable.png?raw=true)

Appends the given text to the selected text variable.

## Length of text

![Length Of Text](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/Length.png?raw=true)

Returns the length of the given text.

## Text is empty block

![Is Empty](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/IsEmpty.png?raw=true)

Returns **true** if the text is empty. Returns **false** if the text is not empty.

## Find First or Last Occurrence Block

![Find First or Last Occurrence of Text](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/GetOccurence.png?raw=true)

If the target text contains the subtext, returns the position of the first character of the first/last character of the subtext in the target text. Otherwise, return 0.

## Get Letter

![Get Letter](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/GetLetter.png?raw=true)

Returns the letter at the input position.

The **letter #** variation takes a position from **1 to (text length)** as input and returns the character at that position from the start of the text.

The **letter # from end** variation takes a position from **1 to (text length)** as input and returns the character at that position from the end of the text.

The **first letter** variation returns the first character of the text.

The **last letter** variation returns the last character of the text.

The **random letter** variation returns a random character.

## TextContainsIgnoreCasesBlock

![TextContainsIgnoreCasesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/TextContainsIgnoreCasesBlock.png?raw=true)

Returns true if the target text contains the given substring. Returns false otherwise.

The **contains** variation will only return true if the cases of each letter also match.

The **contains ignore cases** variation ignores cases of letters.

## Get Substring

![Get Substring](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/GetSubstring.png?raw=true)

Returns the substring from the left position from the first input to the right position from the second input.

The left and right inputs can be a **letter #** or **letter # from end** variation. The left input can also be a **first letter* and the right input can also be a **last letter* variation. The left input should not be greater than the right input, but they can be the same and will simply return the character at that position.

The **letter #** variation takes a position from **1 to (text length)** as input and returns the character at that position from the start of the text.

The **letter # from end** variation takes a position from **1 to (text length)** as input and returns the character at that position from the end of the text.

The **first letter** variation returns the first character of the text.

The **last letter** variation returns the last character of the text.

## Change Cases

![Change Cases Block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/ToUPPER_CASE.png?raw=true)

This block returns the input string where all the letters change cases based on the input mode selected.

UPPER CASE will return all letters as upper case.

lower case will return all letters as lower case.

Title Case will return the first letter of each word as upper case, but leave the rest of the word as lower case.

## Trim Spaces

![Trim Spaces](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/TrimSpaces.png?raw=true)

Returns the input text but with spaces from the ends removed. 

The **both sides** variation will remove spaces from both ends of the text.

The **left side** variation will remove spaces from the left side of the text.

The **right side** variation will remove spaces from the right side of the text.

## Text Replace

![Text Replace](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/TextReplaceBlock.png?raw=true)

In the **String** variation, return the given text but with all instances of the first input substring replaced by the second input substring.

In the **Space** variation, return the given text but with spaces replaced by the input substring.

In the **NewLine** variation, return the given text but with newlines replaced by the input substring. This will cause the text to be one line if it was multiline before.

In the **Tab** variation, return the given text but with tabs replaced by the input substring.

## Print

![Print](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/Print.png?raw=true)

Prints the input text. Currently, this is only for use by the Instant AR developers in debugging.

## Prompt

![Prompt](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TextBlocks/PromptWithNumber.png?raw=true)

Shows a prompt with the input message for the end user to input their own text.