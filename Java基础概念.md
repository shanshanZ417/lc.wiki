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


Overriding vs Overloading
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