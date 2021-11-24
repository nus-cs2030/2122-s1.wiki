# Currying
Currying is the transformation of a function with multiple arguments into a sequence of single-argument functions. 
For example, add(1,1) to add(1)(1)

## Example of Currying 
Example sourced from [here](https://towardsdatascience.com/what-is-currying-in-programming-56fd57103431)

```
function isGreaterThan(a) {
  return function(b) {
    return b > a;
  }
}

//same as function above (this is the curried version)
const isGreaterThan = a => b => b > a

//calling of function changes from isGreaterThan(2, 5) -> isGreaterThan(2)(5)
```
## Benefits

[Simpler syntax](https://www.quora.com/What-are-the-advantages-of-currying-in-functional-programming)

[Facilitate function composition](https://medium.com/javascript-scene/curry-and-function-composition-2c208d774983)

[Makes it possible to partially recompose the original values using decurrying ](https://www.linkedin.com/pulse/functional-programming-applying-currying-java-figueras)

