## 1
The bug in the program was that `num1` as well as `num2` were strings from the input fields, so `+` concatenated them instead of adding them.

## 2
The solution is to convert both values to numbers prior to adding with `let result = Number(num1) + Number(num2);`