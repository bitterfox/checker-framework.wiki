* * * * * aaa
- June
-- 1st week: Default case in switch statements not handled correctly
- June 2nd week: Incomplete handling of VarArgs in dataflow
- June 3rd week: Poor Nullness Checker performance when code has many assignments
- June 4th week: Incorrect handling of 'finally'?

- July 1st week: Incorrect handling of 'finally'? (It seems to me that I need 2 weeks or more to fix this)
- July 2nd week: Handling of breaks in try/finally leads to unsoundness
- July 3rd week: Flow Expression parser: parse method arguments containing dots
- July 4th week: Calling a method annotated with @Holding("this") @MayReleaseLocks does not cause "this" to be released

- Aug 1st week: CFG construction does not have branches to catch blocks for unchecked exceptions
- Aug 2nd week: Dataflow: postfix increment and decrements are treated like prefix postfix increment and decrements
- Aug 3rd&4th week: Flow refinement is ignored when initializing the store for inner classes

Overall, I address to 
- correctly handling for switch, varargs call, try-catch-finally, postfix inc or dec, and inner classes
- improve performance for many assignments in a block
- correctly handling of flow expression
