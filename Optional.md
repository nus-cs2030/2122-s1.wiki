Optional is a way to abstract away null checks.

| Useful          | Breaks Tell-Don't-Ask |
|-----------------|-----------------------|
| ifPresent       | get                   |
| ifPresentOrElse | isPresent             |
| map             | isEmpty               |
| orElse          |                       |
| orElseGet       |                       |
| stream          |                       |

How to make: `Optional.of(object)` or `Optional.empty()`
```java
Optional.<Circle>of(new Circle(new Point(0, 0), 1))
Optional.empty()
```
