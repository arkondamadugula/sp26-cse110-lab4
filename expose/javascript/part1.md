# Part 1 Responses

## 1.
Line 9 prints "values added: 20"

## 2.
Line 13 prints "final result: 20"

## 3.
'Var' should not be used due to the fact that it is function-scoped instead of block-scoped, which means that it can lead to unintentional re-decralations, bugs, and hoisting issues. Instead, 'let' and 'const' should be used as they are block scoped.

## 4.
Line 9 prints "values added: 20"

## 5
Line 13 returns an error which is "Reference Error: result is not defined". This occcurs because 'let' is block-scoped, 'result' only lives inside the 'if' block.

## 6
Line 9 returns an error which is "TypeError: Assignment to constant variable" because 'const result = 0' can't be reassigned on line 7

## 7
Line 13 returns an error which is "ReferenceError: result is not defined". This is because 'const' is block-scoped, and only lives inside  'if' block.
