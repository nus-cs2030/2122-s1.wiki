| Compile-time                                                       | Run-time                                                  |
|--------------------------------------------------------------------|-----------------------------------------------------------|
| Left hand side of the assignment                                   | Right hand side of the assignment                         |
| The type in which the variable is declared                         | The type the variable is assigned to                      |
| Restricts methods that can be called upon declaration/compilation  | Actual methods to invoke are determined during runtime    |
| Method overloading                                                 | Method overriding                                         |
| Static/early binding                                               | Dynamic/late binding                                      |

For example.
```java
Circle c = new FilledCircle(1.0, Color.BLUE);
```
Compile-time type of `c` is `Circle` and the runtime type is `FilledCircle`.