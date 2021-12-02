This page is a primer for all the OOP terminology you will see in this repository.  
Most of these definitions are written in my own words based on the articles I used for research.

# Abstraction:  
 > Abstraction is used widely in programming. It refers to the act of hiding all of the details (or implementation) of something while providing someone with the necessary information to interact with the abstracted data.

# Attributes (or Properties)
 > Attributes are simply the member variables and methods defined within a class.  

# Class
 > A class is the basis of Object-Oriented Programming. Classes are used to group together data and the functions that work on said data. It is also a user-defined data type. They can have three different access levels within them. The first one is "private". Classes are private by default, meaning you don't have to use the keyword "private:" in order to store class members (attributes) as private. The second access level is "protected". This access level is used mainly when working with inheritance. The third access level is "public". This access level can be accessed by any other outside object or function within the program.  
Example Code:  
```cpp
class MyClass {
  private: 
    int x;
    int y;
  
  protected:
    int z;

  public:
    // Default Constructor
    MyClass() {
      int x = 0;
      int y = 0;
      int z = 0;
    }

    // Overloaded Constructor
    MyClass(int xVal, int yVal, int zVal) {
      int x = xVal;
      int y = yVal;
      int z = zVal;
    }

    void method(int val) {
      // Code block
    }

    int getX() {
      return x;
    }
};
```

# Class Variable
> A class variable (static variable) is a variable that is shared across all instances of the same class type. For example, if we have a Warrior class inside of a game, what if we wanted to know how many Warriors we had? We can use the keyword "static" just in front of a variable declaration inside of a class definition to essentially make it global amongst all instances of that class. 

# Composition
 > Composition is when one class is composed of, or made up of other classes. In other words, one class can be created, and then used as a member variable in another class. For example, a car is composed of tires, a steering wheel, windows, etc.  

# Constructor 
 > A constructor is a unique type of method within a class that is called the moment an instance of the class is created. Most of the time, a constructor will initialize the member variables of the class.  

# Encapsulation  
 > Encapsulation is when data or information is bound together. It also occurs when we group together a set of data and the methods or functions that are used to manipulate them. A class could be considered a form of encapsulation.  

# Friends  
 > The friend keyword is used in very specific cases where even though we have two separate classes protecting their private/protected data, we still want them to have access to that data anyways. This is when we use the friend keyword.  
Example:  
```cpp
class className{
  // Other Declarations
  friend returnType functionName(arg list);
};
```

# Inheritance  
 > Inheritance is an extremely important portion of object-oriented programming. It is used in order to avoid writing repeating code within a program usually pertaining to the creation of classes. When inheriting, you essentially pass on a copy of the "parent" class's code to the "child" class's code.  
Repeating Code:  
![](https://media.geeksforgeeks.org/wp-content/uploads/inheritance.png)  
Inheritance:  
![](https://media.geeksforgeeks.org/wp-content/uploads/inheritance2.png)  

# Instance Variable  
 > An instance variable is a variable that is declared within a class; however, it is still outside any of the constructors or methods of the class. You can also apply access modifiers to these variables within the class.  

# Member Variable  
 > Member Variable consists of two types of variable types within a class. There are static member variables(class variables), and there are instance variables.  

# Method  
 > Methods are what you call functions declared and defined within a classes definition. They are used specifically to manipulate the data that is tied to a class.  

# Multiple Inheritance  
 > When inheriting, the child class does not have to inherit from a single parent class. A child class can inherit from as many parent classes as it wants.  
Example:  
![](http://www.trytoprogram.com/images/multiple-inheritance-768x310.jpg)  

# Object  
 > An object is when an instance of a class is created. You can think of a class as the blueprint for an object, and it is a user-defined data type. In other words, it is a data type that you as the programmer define yourself. So when we create an instance of an object, we use the name of the class we created as the data type, while giving the actual object a regular variable name. You can then use the dot operator('.') to access the data members of the created object.  
Example Code:  
```cpp
int main() { 
  MyClass Base;
}
```  

# Overloading  
 > Overloading allows there to be two functions of the same name within the same scope of each other without generating any errors. The only condition that needs to be met when overloading is that the one of the copies of the function/operator needs to have a different parameter list than the other.  
Example Code:  
```cpp
// Variant 1 
void Function(int param1) {

}

// Variant 2
void Function(int param1, int param2) {

}

// Variant 3
void Function(char param1, double param2) {
  
}
```  

# Polymorphism  
 > Polymorphism is describes the fact that something can take many forms. In object-oriented programming, polymorphism occurs when we overload functions, which is known as compile-time polymorphism, or static polymorphism. It can also occur when a child class, or a derived class inherits a function from a parent class, and overrides it by redefining it. This form of polymorphism is known as runtime polymorphism, or dynamic polymorphism.  
Runtime Polymorphism Example:  
![](https://stackify.com/wp-content/uploads/2017/12/word-image-13.png)  

# Public/Private/Protected  
 > Within a class, there are three different access levels you can assign to the member variables/functions of said class. The first access level, and the most accessible of the three, is the "public" access level. This access level allows any outside function or class to use its members. The second access level, and the most inaccessible of the three, is the "private" access level. This access level only allows the member functions of the current class to access the contents of this level; although, you could use the "friend" keyword to get around it. The third access level is the protected access level. This access level only allows access to the classes that are derived from the current class.  

# Static  
 > Using the "static" keyword before a variable declaration essential makes it a global variable, whether the variable resides in a function or a class. What really happens is that a space memory is allocated in order to expand the lifetime of the variable to that of the program.  

# Virtual  
 > The "virtual" keyword simply states to the compiler that the following method within a class is allowed to be overridden or redefined in the derived subclasses. You can also use the "override" keyword after the redefined method in the derived class to ensure that the method is allowed to be overridden.  
Example Code:  
```cpp
class Base{
  virtual void print() {
    cout << "In Base!\n";
  }
};

class Derived: public Base{
  void print() override {
    cout << "In Derived!\n";
  }
}
```

# Links/Citation
These are all of the articles I used in acquiring information to define the terminology above.
 - [Abstraction](https://www.geeksforgeeks.org/abstraction-in-c/?ref=gcse)  

 - [Attributes/Properties](https://www.w3schools.com/cpp/cpp_classes.asp)  

 - [Class](https://www.geeksforgeeks.org/c-classes-and-objects/?ref=gcse)  

 - [Class Variable](https://www.geeksforgeeks.org/variables-in-c/)  

 - [Composition](https://programmingdigest.com/c-composition-with-programming-example/)  

 - [Constructor](https://www.geeksforgeeks.org/constructors-c/)  

 - [Encapsulation](https://www.geeksforgeeks.org/encapsulation-in-c/)  

 - [Friends](https://www.section.io/engineering-education/introduction-to-friend-functions-in-c++/)  

 - [Inheritance](https://www.geeksforgeeks.org/inheritance-in-c/?ref=gcse)  

 - [Instance Variable](https://en.wikipedia.org/wiki/Instance_variable)  

 - [Member Variable](https://en.wikipedia.org/wiki/Member_variable)  

 - [Method](https://brilliant.org/wiki/methods-oop/)  

 - [Multiple Inheritance](http://www.trytoprogram.com/cplusplus-programming/multiple-inheritance/)  

 - [Object](https://www.w3schools.com/cpp/cpp_classes.asp)  

 - [Overloading](https://docs.microsoft.com/en-us/cpp/cpp/function-overloading?view=msvc-170)  

 - [Polymorphism](https://stackify.com/oop-concept-polymorphism/)

 - [Public/Private/Protected](https://newbedev.com/what-are-public-private-and-protected-in-object-oriented-programming)  

 - [Static](https://www.geeksforgeeks.org/static-keyword-cpp/)  

 - [Virtual](https://www.programiz.com/cpp-programming/virtual-functions)