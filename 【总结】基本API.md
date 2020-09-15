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

# Stream
boxed to Integer
```
Arrays.stream(nums2).boxed().collect(Collectors.toSet());
```