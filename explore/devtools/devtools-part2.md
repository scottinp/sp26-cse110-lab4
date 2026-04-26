# DevTools Part 2

1. The bug was that the input values were being treated as strings instead of numbers. When the program got the values from the input boxes, the values were strings by default. Because of this, using `+` combines the two strings instead of adding them mathematically.

2. I would fix it by converting `num1` and `num2` into numbers before adding them. Fix in /expand/screenshots/fix.png