# Part 1

1. Line 9 prints: values added: 20
    
    The `sumValues` function is called from line 16. The 3rd parameter `true` means that it will run the first portion of the if statement. `result` is declared with `var` and assigned `0`, then reassigned to `num1 + num2`, which is `10 + 10 = 20`.

2. Line 13 prints: final result: 20
    
    Since `result` was declared with `var`, it has function scope. This means it can still be accessed outside of the if block, as long as it is still inside the same function. Since `result` was reassigned to `20`, line 13 prints `final result: 20`.

3. You should not use `var` because it has function scope instead of block scope.
    
    This can make variables accessible in places where you might not expect them to be accessible. Because of this, using `var` can lead to scoping and naming conflicts that are hard to debug.

4. Line 9 prints: values added: 20
    
    The `sumValues` function is called with `true` as the 3rd parameter, so the if statement runs. `result` is declared with `let` and assigned `0`, then reassigned to `num1 + num2`, which is `10 + 10 = 20`.

5. Line 13 causes an error: ReferenceError: result is not defined
    
    This happens because `result` was declared with `let` inside the if block. Unlike `var`, `let` has block scope, so `result` only exists inside that if block. When line 13 tries to access `result` outside the block, it isn't defined anymore.

6. The code causes an error before line 9: TypeError: Assignment to constant variable.
    
    The `sumValues` function is called with `true` as the 3rd parameter, so the if statement runs. `result` is declared with `const` and assigned `0`, but the next line tries to reassign it to `num1 + num2`. As stated in the lab writeup, declaring a variable with the `const` prevents it from being reassigned after it is assigned for the first time.

7. Line 13 does not run because the code already caused an error earlier.

    The error happens when the code tries to reassign the `const` variable `result`. Since the program stops at that error, it never reaches line 13. Also, even if the reassignment error did not happen, `result` still would not be accessible at line 13 was declared inside the if block.