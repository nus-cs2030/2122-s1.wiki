## Prompt
Sort an Orange object based on its sourness-cuteness ratio.
```java
class Orange {
    // non-private for the sake of example
    double cuteness;
    double sourness;

    Orange(double sourness, double cuteness) {
        this.sourness = sourness;
        this.cuteness = cuteness;
    }

    @Override
    public String toString() {
        return String.format("Orange with %f sourness-cuteness ratio", this.sourness / this.cuteness);
    }
}
```
## Using Comparable
Modify the Orange class to make it comparable.
```java
class Orange implements Comparable<Orange> {
    // non-private for the sake of example
    double cuteness;
    double sourness;

    Orange(double sourness, double cuteness) {
        this.sourness = sourness;
        this.cuteness = cuteness;
    }

    @Override
    public int compareTo(Orange other) { // must return either 1 or -1 and 0 iff they are equal
        if (this.sourness / this.cuteness > other.sourness / other.cuteness) {
            return 1;
        } else if (this.sourness / this.cuteness < other.sourness / other.cuteness) {
            return -1;
        } else {
            return 0;
        }
    }

    @Override
    public String toString() {
        return String.format("Orange with %f sourness-cuteness ratio", this.sourness / this.cuteness);
    }
}

// Example run
orangesList.sort(null);
```

## Using Comparator
Use the original Orange class, but implement a new comparator class instead.
```java
import java.util.Comparator;

class OrangeComparator implements Comparator<Orange> {
    public int compare(Orange o1, Orange o2) {
        return (int) (o1.sourness / o1.cuteness - o2.sourness / o2.cuteness);
    }
}

// Example run
orangesList.sort(new OrangeComparator());
````

## Misc
```java
List<Orange> orangesList = new ArrayList<Orange>(Arrays.asList(
    new Orange(7, 5), new Orange(6, 2), new Orange(-1, 2.5), new Orange(7, 4)));
```