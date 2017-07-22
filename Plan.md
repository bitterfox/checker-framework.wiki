* June
  * [x] 1st week: Dataflow: postfix increment and decrements are treated like prefix postfix increment and decrements
  * [x] 2nd week: Incomplete handling of VarArgs in dataflow
  * [x] 3rd week: Poor Nullness Checker performance when code has many assignments
  * [x] 4th week: Default case in switch statements not handled correctly

* July
  * [ ] 1st week: Incorrect handling of 'finally'? (It seems to me that I need 2 weeks or more to fix this)
  * [ ] 2nd week: Incorrect handling of 'finally'?
  * [ ]         : Handling of breaks in try/finally leads to unsoundness
  * [ ] 3rd week: CFG construction does not have branches to catch blocks for unchecked exceptions
  * [x] 4th week: Flow Expression parser: parse method arguments containing dots

* Aug
  * [x] 1st week: Calling a method annotated with @Holding("this") @MayReleaseLocks does not cause "this" to be released
  * [ ] 2nd week: 
  * [ ] 3rd&4th week: Flow refinement is ignored when initializing the store for inner classes

Overall, I'd like to address to 
- correctly handling for switch, varargs call, try-catch-finally, postfix inc or dec, and inner classes
- improve performance for many assignments in a block
- correctly handling of flow expression
