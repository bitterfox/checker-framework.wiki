This page is my final report for "Improving dataflow framework and analyzers" [Checker Framework](checkerframework.org) GSoC 2017 project.
In this project, I've aimed to address most of [the issues in Dataflow framework](https://github.com/typetools/checker-framework/issues?q=is%3Aopen+is%3Aissue+label%3ADataflow) to make it more accurate and faster, and remove some false positives and false negatives from the Checker Framework.

I learned the following in this project(including general CS knowledges and implementation techniques):
- What is dataflow/controlflow graph/analysis
- How is dataflow graph constructed from the AST
- How to analyze dataflow(using stores and values)
- Entirety of the Checker Framework's structure(Dataflow analysis, Visitors for type-checking, etc...)
- Details of each component of the Checker Framework
- How to solve performance issues(I used jvisualvm)

# [My Issues](https://github.com/typetools/checker-framework/issues?q=assignee%3Abitterfox) and [My Pull Requests](https://github.com/typetools/checker-framework/pulls?utf8=%E2%9C%93&q=is%3Apr%20author%3Abitterfox)
PR status is based on 29th, Aug in JST.

### Tags
`False Positive`, `False Negative`, `Performance` and `Java Expressions` are tags.

- `False Positive` issues cause the Checker Framework to emit errors/warnings for valid programs.
- On the other hand, `False Negative` issues cause the Checker Framework not to emit errors/warnings for illegal programs a.k.a. unsoundness.
- `Performance` issue cause that something cannot compile within acceptable time.
- `Java Expressions` issue cause that the internal language(Flow Expression) is not parsed correctly or will be the cause of false positive or negative errors.

### [#293: Incorrect handling of 'finally'?](https://github.com/typetools/checker-framework/issues/293) `False Positive`
The PR is [#1429](https://github.com/typetools/checker-framework/pull/1429), which is still change requested and I'm now working on.

### [#536: Poor Nullness Checker performance when code has many assignments](https://github.com/typetools/checker-framework/issues/536) `Performance`
The PR is [#1392](https://github.com/typetools/checker-framework/pull/1392), which is still under review.

### [#548: Handling of breaks in try/finally leads to unsoundness](https://github.com/typetools/checker-framework/issues/548) `False Negative`
I have already fix for this issue. But I'm waiting for that PR #1429 is merged because my fix depends on it.
You can see current diff [here](https://github.com/bitterfox/checker-framework/pull/1).

### [#753: Flow Expression parser: parse method arguments containing dots](https://github.com/typetools/checker-framework/issues/753) `Java Expressions`
The PR is [#1396](https://github.com/typetools/checker-framework/pull/1396), which has been merged.
[#1406 [flowexpr.parse.error] cannot parse the expression](https://github.com/typetools/checker-framework/issues/1406) is also fixed by the PR.

### [#804: Calling a method annotated with @Holding("this") @MayReleaseLocks does not cause "this" to be released](https://github.com/typetools/checker-framework/issues/804) `Java Expressions`
The PR is [#1400](https://github.com/typetools/checker-framework/pull/1400), which has been merged.

### [#867: Dataflow: postfix increment and decrements are treated like prefix postfix increment and decrements](https://github.com/typetools/checker-framework/issues/867) `False Positive` `False Negative`
The PR is [#1311](https://github.com/typetools/checker-framework/pull/1311), which has been approved.

### [#1180: Default case in switch statements not handled correctly](https://github.com/typetools/checker-framework/issues/1180) `False Positive`
The PR is [#1363](https://github.com/typetools/checker-framework/pull/1363), which has been approved.

### [#1214: CFG construction does not have branches to catch blocks for unchecked exceptions](https://github.com/typetools/checker-framework/issues/1214) `False Negative`
The PR is [#1418](https://github.com/typetools/checker-framework/pull/1418), which has been approved.

### [#1218: Incomplete handling of VarArgs in dataflow](https://github.com/typetools/checker-framework/issues/1218) `False Negative`
The PR is [#1390](https://github.com/typetools/checker-framework/pull/1390), which is still change requested and I'm now working on.

### [#1438: nullness checker performance pathology](https://github.com/typetools/checker-framework/issues/1438) `Performance`
Still working on this.

# Some other materials
### Compariation with my first plan
You can see [my first plan](https://github.com/bitterfox/checker-framework/wiki/Plan). As you can see, I was able to address most of the issues which are in my first plan.