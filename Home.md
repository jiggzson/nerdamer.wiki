```
                              ┌──────────────────────────┐           ←─────── Dependency
                              │     nerdamer.core.js     │
                              └──────────────────────────┘
                                          ↑
                                          |
                              ┌───────────┴──────────────┐
                              │       Algebra.js         │
                              └──────────────────────────┘
                                          ↑
                                          |
┌──────────────────────────┐  ┌───────────┴──────────────┐  ┌──────────────────────────┐
│         Solve.js         ├─→│       Calculus.js        │←─┤         Extra.js         │
└──────────────────────────┘  └──────────────────────────┘  └──────────────────────────┘
```

<!--
Old graph:

![](https://docs.google.com/drawings/d/1G4Z2EtFMyU3ECHxBKAj36iU8E1bNSeu5lnFaa2aaFvQ/pub?w=508&amp;h=381)
-->


| File name                | Functionality                                 | Dependency       |
|--------------------------|-----------------------------------------------|------------------|
| [nerdamer.core.js][core] | Parsing, vectors, matrices and core functions | *(none)*         |
| [Algebra.js][Algebra]    | Finding roots, factoring, and expanding       | nerdamer.core.js |
| [Calculus.js][Calculus]  | Summation, integration and differentiation    | Algebra.js       |
| [Solve.js][Solve]        | Solving equations                             | Calculus.js      |
| [Extra.js][Extra]        | Statistics and extra functions                | Calculus.js      |

[core]: ../../blob/master/nerdamer.core.js "Link to nerdamer.core.js file"
[Algebra]: ../../blob/master/Algebra.js "Link to Algebra.js file"
[Calculus]: ../../blob/master/Calculus.js "Link to Calculus.js file"
[Solve]: ../../blob/master/Solve.js "Link to Solve.js file"
[Extra]: ../../blob/master/Extra.js "Link to Extra.js file"
[core_wiki]: https://github.com/jiggzson/nerdamer/wiki/nerdamer.core.js  "Link to nerdamer.core.js wiki page"