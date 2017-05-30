
[Default case in switch statements not handled correctly](https://github.com/typetools/checker-framework/issues/1180)

The cause of the problem is not creating the node to load the variable from the current store.
Due not to load the variable and to see the variable of wrong type, another case node captures the variable of wrong type and failed to determine most specific value to update store.

Consider following switch statement:
```java
     void test(@IntVal({1, 2, 3}) int x) {
         switch (x) {
             case 1:
             case 2:
                 @IntVal({1, 2}) int w = x;
                 break;
             default:
                 @IntVal({3}) int q = x;
                 break;
         }
```
Previously of this change, the CFG will be:
(A number of after @ is a label)
```
Load x@1
Literal 1
Case x@1, 1
|-THEN_TO_BOTH(@IntVal({1, 2}) int w = x;)
|-ELSE_TO_BOTH
  Literal 2
  Case x@1, 2
  |-THEN_TO_BOTH(@IntVal({1, 2}) int w = x;)
  |-ELSE_TO_BOTH(@IntVal({3}) int q = x;)
```
`x@1` is resolved as `@IntVal({1, 2, 3})` and stores are updated correctly at first case like:
```
thenStore: {x: @IntVal(1)}
elseStore: {x: @IntVal(2, 3)}
```

In second case, the type of the local variable node is still `@IntVal({1, 2, 3})`(because it still refer `x@1 : @IntVal({1, 2, 3})`).
After comparing each value of `1, 2, 3` with `2`, ValueTransfer try to update store with current store(`x: @IntVal(2, 3)`)
```
thenStore: {x: @IntVal(2)}
elseStore: {x: @IntVal(1, 3)} // will fail
```
Updating thenStore will succeed, but another will not happened because:
- `BOTTOMVAL` is selected to the candidate for the new type because `@IntVal(1, 3)` is not sub type of `@IntVal(2, 3)` and opposite case is also not.
  - https://github.com/typetools/checker-framework/blob/master/framework/src/org/checkerframework/common/value/ValueTransfer.java#L992
  - https://github.com/typetools/checker-framework/blob/master/framework/src/org/checkerframework/common/value/ValueAnnotatedTypeFactory.java#L413
- Updating don't occur because it failed to detect most specific of `BOTTOMVAL` and `@IntVal(2, 3)` because they don't have sub type relation for each other
  - https://github.com/typetools/checker-framework/blob/master/framework/src/org/checkerframework/framework/flow/CFAbstractStore.java#L297
  - https://github.com/typetools/checker-framework/blob/master/framework/src/org/checkerframework/framework/flow/CFAbstractValue.java#L269
  - https://github.com/typetools/checker-framework/blob/master/framework/src/org/checkerframework/framework/flow/CFAbstractValue.java#L258

