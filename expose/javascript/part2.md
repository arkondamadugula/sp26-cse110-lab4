# Part 2 Responses

## 1
Line 12 prints: "3" because 'i' was declared with 'var;, making it function-scoped. Therefore, after the loop completes running, 'i' is still accessible and its final value is 3.

## 2
Line 13 prints: "150" because 'discountedPrice' was declared using 'var', making it function-scoped, so after the loop completes, it still exists and contains the value of the last computed discounted price: 300 *(1-0.5) = 150.

## 3
Line 14  prints: "150" because 'finalPrice' was declared using 'var', making it function-scoped and able to be accessed after the loop. Also (150 ) 100) / 100 = 150.

## 4
This function will return: [50, 100, 150]. This is because the code has each original price discounted by 50%, and then rounded, and pushed into the array, and finally returned. So by returning the discounted array, we are returning the discounted prices.

## 5
Line 12 will cause an error, which is "ReferenceError: i is not defined" because 'i' was decraled with 'let' inside of the loop, so it only lives inside the for loop.

## 6
Line 13 will cause an error, which is "ReferenceError: discountedPrice is not defined" because "discounterPrice" was declared using 'let' inside the loop, so it isn't able to be accessed outside the loop.

## 7
Line 14 prints "150" because 'finalPrice' was declared using 'let' in the function scope, so it is still able to be accessed after the loop.

## 8
This function returns "[50, 100, 150]" because the discounted prices are computed, then rounded, then pushed into the array, and then returned. Also, 100 * (1-0.5) = 50, 200 * (1-0.5) = 100, and 300 * (1-0.5) = 150.

## 9
Line 11 will cause an error, which is "ReferenceError: i is not defined" because 'i' was declared using 'let', meaning it isn't accessible outside of the loop.

## 10
Line 12 pirints "3" because 'length' was declared using 'const' in the function scope, so it is able to be accessed after the loop.

## 11
This function returns "[50, 100, 150]" because the array is declared with 'const', but its values can be modified using '.push()'.

## 12
A. `student.name`
B. `student["Grad Year"]`
C. `student.greeting()`
D. `student["Favorite Teacher"].name`
E. `student.courseLoad[0]`

## 13
A. `'3' + 2` -> `"32"`
    String concatenation causes `2` to convert into a string.

B. `'2' - 2` -> `1`
   Subtraction converts `'3'` to number `3`.

C. `3 + null` -> `3`
   `null` converts to 0 in this situation.

D. `'3' + null` -> `"3null"`
   In this case, string concatenation converts `null` into `"null"`.

E. `true + 3` -> `4`
   `true` converts to `1`.

F. `false + null` -> `0`
   `false` converts to `0` and `null` converts into `0`.

G. `'3' + undefined` -> `"3undefined"`
   In this situation, string concatenation converts `undefined` to `"undefined"`.

H. `'3' - undefined` -> `NaN`
   In this case, `undefined` converts to `NaN`.


## 14

A. `'2' > 1` -> `true`
   This is because `'2'` is converted to the number `2`.

B. `'2' < '12'` -> `false`
   This is because they are both strings, so they are compared lexicographicaly.

C. `2 == '2'` -> `true`
   This is because loose equality converts types.

D. `2 === '2'` -> `false`
   This is because strict equality checks both type and the value.

E. `true == 2` -> `false`
   This is because `true` is converted to `1`, and 1 does not equal 2.

F. `true === Boolean(2)` -> `true`
   `Boolean(2)` is `true`.

## 15
The difference between the `==` and the `===` operators is that `==` verifies equality after type conversion while `===` verifies equality without type conversion, so that both value and type must be the same.

## 17
The result will be [2, 4, 6] because `modifyArray()` will loop through `[1, 2, 3]` and apply the callback function `doSomething()` to every element, and because `doSomething(num)` returns `num * 2`, every number is multiplied by 2.

## 19
The output of this code is 
1
2
3
4

This is because `1` will be printed first, and `setTimeout(..., 0)` won't run out immediately, since it goes to the event queue, so `4` is printed next, followed by `3` after the current call stack clears. Lastly, `2` runs after approximately 1000 ms.

