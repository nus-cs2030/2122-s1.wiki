# [HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)
HashMap is a part of Java's collection and this class can be found in java.util package. It allows us to store a key-value pair and access them by an index of another type. One object is used as a key (index) to another object (value). If we try to insert a duplicate key, it will then replace the element of the corresponding key. Quite similar to Python's dictionary.

```java
// PUT 
HashMap<String, Integer> hashMap = new HashMap<>();
hashMap.put("firstKey", 1);
hashMap.put("secondKey", 2);
hashMap.put("thirdKey", 3);

// GET
String value = hashMap.get("firstKey");

// REMOVE
hashMap.remove("secondKey");

// CHECK
hashMap.containsKey("thirdKey");
```
