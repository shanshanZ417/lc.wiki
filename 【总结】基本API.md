# Conversion
String -> int
```
Integer. parseInt(str); 
```
String -> Integer
```
Integer. valueOf(str);
```
ArrayList -> Array
```
int[][] result = res.stream().toArray(int[][]::new);

or 

Foo[] array = list.toArray(new Foo[0]);

```

# String
str.split(" ");


# Array
Arrays.toString(array);//存的是primitive不是object，所以和其他的不太一样。

# ArrayList
list.add(1, str) // add(int index, E element)

# Iterator 
For any Collection object
```
Iterator<Integer> iterator = set.iterator();
while (iterator.hasNext()) {
      ..... iterator.next();
}
```

# Stream
boxed to Integer
```
Arrays.stream(nums2).boxed().collect(Collectors.toSet());
```