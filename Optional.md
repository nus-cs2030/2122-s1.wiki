## All About Optionals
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
## Optional map vs Optional flatMap

Ah the age of question, whats the difference between Optional.flatMap vs Optional.map and when should I use which? 

In the most concise way possible, an Optional.map can return a null value if there is no value inside the Optional. This is because the Optional.map is meant to take in **_a function that does not return an Optional_**. So what does this mean for the programmer using Optional.map? It means that since we do not know whether our mapper function will return a null value (and cause misery for everyone), we must wrap the result of the map in an Optional to return an Optional.empty if there is a null value (always use protection).

On the other hand, Optional.flatMap will automatically make sure that it will return a Optional.empty if there is no value inside the Optional. This means Optional.flatMap **_must take in a function that returns an Optional_** or else it will not compile. Thus, this means that there is no need to wrap the result of the Optional in another Optional as its redundant and it means that flatMaps will use protection by default (you won't encounter null values).

To further illustrate whats going on, lets take a look at the source code for Optionals
```java
public <U> Optional<U> map(Function<? super T, ? extends U> mapper) {
    Objects.requireNonNull(mapper);
    if (!isPresent) {
        return empty();
    } else {
        return Optional.ofNullable(mapper.apply(value)); // .ofNullable means that the Optional can have null values inside of it
    }
}

public <U> Optional<U> flatMap(Function<? super T, Optional<U>> mapper) { // function must return an Optional type
    Objects.requireNonNull(mapper);
    if (!isPresent) {
        return empty();
    } else {
        return Objects.requireNonNull(mapper.apply(value)); // .requireNonNull means that the Optional cannot have null values or else it will throw an angry compile error
    }
}
```