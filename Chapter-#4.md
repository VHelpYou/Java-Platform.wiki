# OOPs (Object-Oriented Programming System)
## Introduction
Object means a real-world entity such as a pen, chair, table, computer, watch, etc. Object-Oriented Programming is a methodology or paradigm to design a program using classes and objects. It simplifies software development and maintenance by providing some concepts:

* Object
* Class
* Inheritance
* Polymorphism
* Abstraction
* Encapsulation
Apart from these concepts, there are some other terms which are used in Object-Oriented design:

* Coupling
* Cohesion
* Association
* Aggregation
* Composition

<img width="796" alt="image" src="https://user-images.githubusercontent.com/19195479/164943572-22da6bb5-e976-43c7-952f-4ab9ac7771f9.png">

## Class
  It is a logical entity.
  A class can also be defined as a blueprint from which you can create an individual object. Class doesn't consume any space.

## Object
  Any entity that has state and behavior is known as an object. For example, a chair, pen, table, keyboard, bike, etc. It can be physical or logical.
  An Object can be defined as an instance of a class. An object contains an address and takes up some space in memory.

### Java static keyword
The static keyword in Java is used for memory management mainly. We can apply static keyword with variables, methods, blocks and nested classes. The static keyword belongs to the class than an instance of the class.
  * Variable (also known as a class variable)
  * Method (also known as a class method)
  * Block
  * Nested class

<img width="879" alt="image" src="https://user-images.githubusercontent.com/19195479/164988277-5078e9ad-64d4-4b55-9b10-01a0bd0986cd.png">

### this keyword in Java
 There can be a lot of usage of Java this keyword. In Java, this is a reference variable that refers to the current object.

 <img width="493" alt="image" src="https://user-images.githubusercontent.com/19195479/164988673-02a3a2f6-9418-4217-9109-2da4639cd7e6.png">

## Scope and Access Modifiers 

<img width="850" alt="image" src="https://user-images.githubusercontent.com/19195479/166118113-02a51f8f-8888-4b22-8e93-06dcc2990a30.png">
    
## Inheritance
  When one object acquires all the properties and behaviors of a parent object, it is known as inheritance. It provides code reusability. It is used to achieve runtime polymorphism.

## Polymorphism
If one task is performed in different ways, it is known as polymorphism. For example: to convince the customer differently, to draw something, for example, shape, triangle, rectangle, etc.
In Java, we use method overloading and method overriding to achieve polymorphism.

## Abstraction
Hiding internal details and showing functionality is known as abstraction. For example phone call, we don't know the internal processing.

## Abstract Class and Interfaces 

## Object Interactions:
An application contains many objects. One object interacts with another object by invoking methods on that object. It is also referred to as Method Invocation. See the diagram below.

<img width="742" alt="image" src="https://user-images.githubusercontent.com/19195479/166116209-c9aa54a6-cd24-4478-8f51-e2c545edab78.png">

# Misc concepts of OPPS 
## Wrapper Classes in Java
A Wrapper class is a class whose object wraps or contains primitive data types. 
When we create an object to a wrapper class, it contains a field and in this field, 
we can store primitive data types. In other words, we can wrap a primitive value into a wrapper class object. 

They convert primitive data types into objects. 
1.  Objects are needed if we wish to modify the arguments passed into a method (because primitive types are passed by value).
2.  The classes in java.util package handles only objects and hence wrapper classes help in this case also.
3.  Data structures in the Collection framework, such as ArrayList and Vector, store only objects (reference types) and not primitive types.
4.  An object is needed to support synchronization in multithreading.

<img width="736" alt="image" src="https://user-images.githubusercontent.com/19195479/166166167-f44481f6-01c0-4fec-a30c-080b67922cbd.png">

## Arguments PassBy Reference and Pass By Value
There is only call by value in java, not call by reference. If we call a method passing a value, it is known as call by value. The changes being done in the called method, is not affected in the calling method.

##Object Cloning in Java
The object cloning is a way to create exact copy of an object. The clone() method of Object class is used to clone an object.

The java.lang.Cloneable interface must be implemented by the class whose object clone we want to create. If we don't implement Cloneable interface, clone() method generates CloneNotSupportedException.





