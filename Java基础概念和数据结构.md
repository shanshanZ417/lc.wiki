**Data Encapsulation: Data Abstraction and Access Labels**  
| Modifier  | Class  | Package | Subclass | World |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| public | Y | Y | Y | Y |
| protected | Y | Y | Y | N |
| no modifier | Y | Y | N | N |
| private | Y | N | N | N |

### Interface vs Abstract class  
 https://blog.csdn.net/b271737818/article/details/3950245

| /  | Abstract class  | Interface |
| ------------- | ------------- | ------------- |
| ------------- | ------------- | Interfaces specify what a class must do and not how. It is the blueprint of the class. |
| instantiate | N | N |
| class | 一种Inheritance关系，一个类只能使用一次继承关系。可以通过继承多个接口实现多重继承 | 一个类可以实现多个interface |
| method | 可以私有的，非abstract方法，必须实现 | 不可有私有的，默认是public，abstract 类型 |
| variable | 可有私有的，默认是friendly 型，其值可以在子类中重新定义，也可以重新赋值 | 不可有私有的，默认是public static final 型，且必须给其初值，实现类中不能重新定义，不能改变其值 |
| 设计理念 | 表示的是“is-a”关系 | 表示的是“is-a”关系/has a? |
| 实现 | 需要继承，要用extends | 要用implements |

**interface**  
```java
interface <interface_name> {
    
    // declare constant fields
    // declare methods that abstract by default.
}
```
```java
// A simple interface 
 public interface FileRule {
      // public, static and final 
      final int a = 10; 
      
      // public and abstract method
      public boolean match(File f);
  }
 
// A class that implements the interface.
public class FileRuleExtension implements FileRule {
      // self-owned variable 
      final private String ext;
 
      // constractor
      public FileRuleExtension(String ext) {
          this.ext = ext;
      }
 
      // implementing the abstract method
      @Override
      public boolean match(File f) {
          return f.getName().endsWith("." + ext);
      }
  }
 
```
**interface本身**  
- 在接口中，all method are abstract
- 接口只可以定义static final成员变量。
- interface中的每一个方法都是抽象方法，都只是声明的 (declaration, 没有方法体)。

**实现类**  
- (1) inherit the properties of the interface. 
- (2) contain the same methods as the interface. 除非实现class也被定义成abstract。If a class implements an interface and does not provide method bodies for all functions specified in the interface, then the class must be declared abstract.    

**Abstract class**  
- abstract class除了不能实例化对象之外，类的其它功能依然存在，成员变量、成员方法和构造方法的访问方式和普通类一样。
- abstract class的子类可以有选择地实现抽象方法。
- 一是Abastract class中并非所有的方法都是抽象的，只有那些冠有abstract的方法才是抽象的，子类必须实现。那些没有abstract的方法，在Abstrct class中必须定义方法体。
- 二是abstract class的子类在继承它时，对非抽象方法既可以直接继承，也可以覆盖；而对抽象方法，可以选择实现，也可以通过再次声明其方法为抽象的方式，无需实现，留给其子类来实现，但此类必须也声明为抽象类。既是抽象类，当然也不能实例化。
```java
public abstract class Employee
{
   // 成员变量
   private String name;
   private String address;
   private int number;
   //构造器
   public Employee(String name, String address, int number)
   {
      System.out.println("Constructing an Employee");
      this.name = name;
      this.address = address;
      this.number = number;
   }
   // 抽象方法
   public abstract void mailCheck();
   // 成员方法
   public double computePay()
   {
     System.out.println("Inside Employee computePay");
     return 0.0;
   }
}
public class Salary extends Employee
{
   private double salary; // Annual salary
   //构造器
   public Salary(String name, String address, int number, double
      salary)
   {
       super(name, address, number);
       setSalary(salary);
   }
   // 实现abstract class
   public void mailCheck()
   {
       System.out.println("Within mailCheck of Salary class ");
       System.out.println("Mailing check to " + getName()
       + " with salary " + salary);
   }
   // 重写方法
   @Override
   public double computePay()
   {
      System.out.println("Computing salary pay for " + getName());
      return salary/52;
   }
 
   //其余代码
}

```

**Static method vs instance method**  
- 在外部调用静态方法时，可以使用"类名.方法名"的方式，也可以使用"对象名.方法名"的方式。而实例方法只有后面这种方式。也就是说，调用静态方法可以无需创建对象。
- 静态方法在访问本类的成员时，只允许访问静态成员（即静态成员变量和静态方法），而不允许访问实例成员变量和实例方法；实例方法则无此限制。
```java
// case 1
public class invokeStaticMethod{
　　public static void main(String args[]){
　　    hasStaticMethod.callMe();  //不创建对象，直接调用静态方法    
　　    hasStaticMethod oa = new hasStaticMethod();   //创建一个对象
　　    oa.callMe();      //利用对象来调用静态方法
   }
}
// case 2
class accessMember{
    private static int sa; //定义一个静态成员变量
    private int ia;  //定义一个实例成员变量
    //下面定义一个静态方法
    static void statMethod(){
　　    int i = 0;    //正确，可以有自己的局部变量sa = 10;   
　　    //正确，静态方法可以使用静态变量
　    　otherStat();  
　    　//正确，可以调用静态方法
　    　ia = 20;   //错误，不能使用实例变量
　    　insMethod();  //错误，不能调用实例方法
    }  
    static void otherStat(){} 
    //下面定义一个实例方法 
    void  insMethod(){
　　    int i = 0;    //正确，可以有自己的局部变量
　　    sa = 15;    //正确，可以使用静态变量
　　    ia = 30;    //正确，可以使用实例变量
　    　statMethod();   //正确，可以调用静态方法
    }
} 
```
### TreeSet  
A NavigableSet implementation based on a TreeMap. The elements are ordered using their natural ordering, or by a Comparator provided at set creation time, depending on which constructor is used.  
**API**  
* E ceiling(E e)  the least element in this set greater than or equal to the given element, or null
* E first()  the first (lowest) element currently in this set.  
* E floor(E e) the greatest element in this set less than or equal to the given element, or null     
* E pollFirst() Retrieves and removes the first (lowest) element, or returns null  
* E pollLast() Retrieves and removes the last (highest) element, or returns null   
* boolean remove(Object o)  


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