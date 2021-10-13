Generic Types can be useful for reusability when we want to create similar objects.

To understand how generic types can help with this, let's say we wanted to create a DogList of Dogs and CatList of Cats, where Dog and Cat inherit from the Animal class. For simplicity the tasks are delegated to an internal ArrayList. We could implement them separately as follows:

```java
class DogList<Dog dog> {
    private final ArrayList<Dog> dogList;
    DogList() {
        this.dogList = new ArrayList<Dog>();
    }
    DogList add(Dog dog) {
        this.dogList.add(dog);
        return this;
    }
}

class CatList<Cat cat> {
    private final ArrayList<Cat> catList;
    CatList() {
        this.catList = new ArrayList<Cat>();
    }
    CatList add(Cat cat) {
        this.catList.add(cat);
        return this;
    }
}
```

This would quickly get very tedious if we wanted to implement an ElephantList for Elephants, MouseList for Mice, etc. Given that DogList and CatList are structured very similarly, we can instead have them extend from a generic AnimalList as follows:
```java
class AnimalList<T extends Animal> {
    private final ArrayList<T> animalList;
    AnimalList() {
        this.animalList = new ArrayList<T>();
    }
    AnimalList<T> add(Animal animal) {
        this.animalList.add(animal);
        return this;
    }
}

class CatList extends AnimalList<Cat> {
    CatList() {
        super();
    }

    @Override //to return a CatList instead of AnimalList
    CatList add(Cat cat) {
        super.add(cat);
    }
}
```