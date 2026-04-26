# Part 2

1. Line 12 prints: 3
    
    The `discountPrices` function is called with the array `[100, 200, 300]` and a discount of `0.5`. Since `i` is declared with `var`, it has function scope, not block scope. This means `i` is still accessible after the for loop. The loop stops when `i` becomes `3`, so line 12 prints `3`.

2. Line 13 prints: 150
    
    `discountedPrice` is declared with `var` inside the for loop, but `var` has function scope. This means it can still be accessed after the loop. On the last loop iteration, the last price is `300`, so `300 * (1 - 0.5) = 150`.

3. Line 14 prints: 150
    
    `finalPrice` is declared with `var` outside the for loop, so it is still accessible after the loop. It gets updated each time the loop runs, and on the last iteration, the rounded discounted price is `150`.

4. The function returns: [50, 100, 150]
    
    The function loops through the prices array and applies the discount to each item. Since the discount is `0.5`, each price is cut in half. The final prices are pushed into the `discounted` array, so the function returns `[50, 100, 150]`.

5. Line 12 causes an error: ReferenceError: i is not defined
    
    The `i` variable is declared with `let` inside the for loop. Since `let` has block scope, `i` only exists inside the for loop and cannot be accessed after the loop ends.

6. Line 13 causes an error: ReferenceError: discountedPrice is not defined
    
    `discountedPrice` is declared with `let` inside the for loop block. Since `let` has block scope, `discountedPrice` only exists inside the loop and cannot be accessed after the loop ends.

7. Line 14 prints: 150
    
    `finalPrice` is declared with `let` outside the for loop, so it is still in scope after the loop ends. It gets updated during each loop iteration, and after the last item, its value is `150`.

8. The function returns: [50, 100, 150]
    
    The function still works because `discounted` is declared outside the loop and can be returned after the loop finishes. Each discounted price is pushed into the array, so the function returns `[50, 100, 150]`.

9. Line 11 causes an error: ReferenceError: i is not defined
    
    The `i` variable is declared with `let` inside the for loop. Since `let` has block scope, `i` only exists inside the loop and cannot be accessed at line 11 after the loop ends.

10. Line 12 prints: 3
    
    `length` is declared with `const` outside the for loop, so it is still accessible at line 12. Its value is set to `prices.length`, and since the array has three items, line 12 prints `3`.

11. The function returns: [50, 100, 150]
    
    The function loops through the prices array, applies the discount, and pushes each discounted price into the `discounted` array. Even though `discounted` is declared with `const`, the array can still be modified with `.push()`. `const` only prevents the variable from being reassigned to a different value.


12. Given the `student` object:

    A. Accessing the value of the name property:
    
    `student.name`

    B. Accessing the value of the Grad Year property:
    
    `student['Grad Year']`

    C. Calling the function for the greeting property:
    
    `student.greeting()`

    D. Accessing the name property of the object in the Favorite Teacher property:
    
    `student['Favorite Teacher'].name`

    E. Accessing index zero in the array of the courseLoad property:
    
    `student.courseLoad[0]`

13. Arithmetic

    A. `'3' + 2` gives `'32'`
    
    Since one value is a string and the operator is `+`, JS converts `2` into a string and joins them together.

    B. `'3' - 2` gives `1`
    
    The `-` operator forces numeric conversion, so `'3'` becomes `3`, and `3 - 2 = 1`.

    C. `3 + null` gives `3`
    
    `null` converts to `0` in numeric operations, so `3 + 0 = 3`.

    D. `'3' + null` gives `'3null'`
    
    Since one value is a string and the operator is `+`, JS converts `null` into the string `'null'` and joins them.

    E. `true + 3` gives `4`
    
    `true` converts to `1`, so `1 + 3 = 4`.

    F. `false + null` gives `0`
    
    `false` converts to `0` and `null` also converts to `0`, so `0 + 0 = 0`.

    G. `'3' + undefined` gives `'3undefined'`
    
    Since one value is a string and the operator is `+`, JS converts `undefined` into the string `'undefined'` and joins them.

    H. `'3' - undefined` gives `NaN`
    
    The `-` operator forces numeric conversion. `'3'` becomes `3`, but `undefined` becomes `NaN`, so the result is `NaN`.

14. Comparison

    A. `'2' > 1` gives `true`
    
    JavaScript converts `'2'` into the number `2`, and `2 > 1` is true.

    B. `'2' < '12'` gives `false`
    
    Since both values are strings, JavaScript compares them alphabetically/lexicographically. Since `'2'` comes after `'1'`, the result is false.

    C. `2 == '2'` gives `true`
    
    The `==` operator allows type conversion, so `'2'` is converted into the number `2`.

    D. `2 === '2'` gives `false`
    
    The `===` operator does not allow type conversion. One value is a number and the other is a string, so they are not strictly equal.

    E. `true == 2` gives `false`
    
    The `==` operator converts `true` into `1`. Since `1 == 2` is false, the result is false.

    F. `true === Boolean(2)` gives `true`
    
    `Boolean(2)` evaluates to `true`, and both sides are boolean values with the same value.

15. The difference between `==` and `===` is that `==` allows type conversion, while `===` does not.

17. The function returns: [2, 4, 6]

    The `doSomething` function is passed into `modifyArray` as a callback. Inside the loop, each item in the array is passed into the callback function. `doSomething` multiplies each number by `2`, so the values `1`, `2`, and `3` become `2`, `4`, and `6`. These values are pushed into `newArr`, so the function returns `[2, 4, 6]`.

19. The output is:

    1
    4
    3
    2

    The function first prints `1`. Then both `setTimeout` functions are scheduled, but don't run immediately. After that, the function continues and prints `4`. Even though the timeout for `3` is `0` milliseconds, it  waits until the normal code finishes first. So, `3` prints after `4`, and `2` prints last because it has a delay of `1` second.