### Interface vs Abstract class  
 

| /  | Abstract class  | Interface |
| ------------- | ------------- | ------------- |
| ------------- | ------------- | ------------- |
| ------------- | ------------- | ------------- |
| ------------- | ------------- | ------------- |

Abstract class

Interface

实例化

不能

不能

类

一种继承关系，一个类只能使用一次继承关系。可以通过继承多个接口实现多重继承

一个类可以实现多个interface

数据成员

可有自己的

静态的不能被修改即必须是static final，一般不在此定义

方法

可以私有的，非abstract方法，必须实现

不可有私有的，默认是public，abstract 类型

变量

可有私有的，默认是friendly 型，其值可以在子类中重新定义，也可以重新赋值

不可有私有的，默认是public static final 型，且必须给其初值，实现类中不能重新定义，不能改变其值。

设计理念

表示的是“is-a”关系

表示的是“like-a”关系

实现

需要继承，要用extends

要用implements


### TreeMap  
TreeMap is Red-Black tree based NavigableMap implementation. It is sorted according to the natural ordering of its keys, or by a Comparator provided at map creation time, depending on which constructor is used You will need to provide comparator for Comparator<? super K> so your comparator should compare on keys.  
TreeMap class implements Map interface similar to HashMap class. The main difference between them is that HashMap is an unordered collection while TreeMap is sorted in the ascending order of its keys. TreeMap is unsynchronized collection class which means it is not suitable for thread-safe operations until unless synchronized explicitly.  
```
TreeMap<Integer, String> tmap = new TreeMap<Integer, String>();

      /*Adding elements to TreeMap*/
      tmap.put(1, "Data1");

       /*Adding comparator to TreeMap*/
      SortedSet<Map.Entry<String, Double>> sortedset = new TreeSet<Map.Entry<String, Double>>(
            new Comparator<Map.Entry<String, Double>>() {
                @Override
                public int compare(Map.Entry<String, Double> e1,Map.Entry<String, Double> e2) {
                    return e1.getValue().compareTo(e2.getValue());
                }
            });
      sortedset.addAll(myMap.entrySet());

      /* Display content using Iterator*/
      Set set = tmap.entrySet();
      Iterator iterator = set.iterator();
      while(iterator.hasNext()) {
         Map.Entry mentry = (Map.Entry)iterator.next();
      }
```

**API**  
* Map.Entry<K,V> ceilingEntry(K key)
* K ceilingKey(K key)  the least key greater than or equal to the given key, or null 
* Map.Entry<K,V> floorEntry(K key)
* K floorKey(K key)   greatest key less than or equal to the given key or null
* Map.Entry<K,V> higherEntry(K key)
* K higherKey(K key)  the least key strictly greater than the given key, or null
* lowerEntry(K key)
* lowerKey(K key) the greatest key strictly less than the given key, or null
* Map.Entry<K,V> firstEntry()
* K firstKey()
* Map.Entry<K,V> lastEntry()
* K lastKey()
* Map.Entry<K,V> pollFirstEntry()
* Map.Entry<K,V> pollLastEntry()
* V remove(Object key)
* V replace(K key, V value)


### Hash  
https://en.wikipedia.org/wiki/Hash_table  
**Q**: Hash Table, Hash Map 和 Hash Set 的区别是啥  

| Hash Table   | Hash Map |
| ------------- | ------------- |
| synchronized, thread safe  | non-synchronized, not-thread safe  |
| doesn’t allow any null key or value  | allows one null key and multiple null values  |
| 2*old+1 | 2*old |  

Hash Table & Hash Map  
- 哈希值的计算方法不同，Hashtable直接使用的是对象的hashCode,而HashMap则是在对象的hashCode的基础上还进行了一些变化。  
- 数组初始化和扩容方式不同  
- 当get()方法返回null值时，可能是 HashMap中没有该键，也可能使该键所对应的值为null。因此，在HashMap中不能由get()方法来判断HashMap中是否存在某个键， 而应该用containsKey()方法来判断。  

Hash Map 和 Hash Set  
- HashSet是set的一个实现类,hashMap是Map的一个实现类,同时hashMap是hashTable的替代品.  
- HashSet以对象作为元素,而HashMap以(key-value)的一组对象作为元素,且HashSet拒绝接受重复的对象.HashMap可以看作三个视图：key的Set，value的Collection，Entry的Set。 这里HashSet就是其实就是HashMap的一个视图。  
- HashSet内部就是使用Hashmap实现的，和Hashmap不同的是它不需要Key和Value两个值。  

**Q**: 什么是 Hash Function (产生HashCode的函数),作用以及实现原理


Q: 什么是 Open Hashing 什么是 Closed Hashing


Q: 什么是 Rehashing(重哈希)


### Overriding vs Overloading. 
区别1
Overloading happens at compile-time while Overriding happens at runtime
区别2： private & final method问题
private and final methods can be overloaded but they cannot be overridden. It means a class can have more than one private/final methods of same name but a child class cannot override the private/final methods of their base class.
区别3:
Return type of method does not matter in case of method overloading, it can be same or different. However in case of method overriding the overriding method can have more specific return type (refer this).

Overriding 
1. 返回值可以不一样类型 return type in overridden methods can be different 
Java supports* covariant return types for overridden methods. This means an overridden method may have a more specific return type. That is, as long as the new return type is assignable to the return type of the method you are overriding, it's allowed.

For example:

class ShapeBuilder {
    ...
    public Shape build() {
    ....
}

class CircleBuilder extends ShapeBuilder{
    ...
    @Override
    public Circle build() {
    ....
}
This is specified in section 8.4.5 of the Java Language Specification: https://docs.oracle.com/javase/specs/jls/se8/html/jls-8.html#jls-8.4.5