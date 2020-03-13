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