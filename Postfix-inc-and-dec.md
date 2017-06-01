In this fix, I've changed postfix operation to:
- First, create a temp variable
- Second, escape the current value of the expression to the temp variable(Assign the current value to the temp variable)
- Third, add 1 and assign it to the variable
- Forth, use the temp variable as a result of postfix increment or decrement

For example, considering `y = x++ + x;`, the nodes will be like following:
```
x : LocalVariable
temp = x : Declare variable and assign
x + 1 : NumericalAddition
x = x + 1 : Assign
x : LocalVariable
temp + x : NumericalAddition
y = temp + x : Assign
```

It's also including refactoring because most of codes for postfix inc&dec and prefix inc&dec are duplicated.