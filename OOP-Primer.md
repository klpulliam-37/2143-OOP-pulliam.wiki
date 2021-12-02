This page is a primer for all the OOP terminology you will see in this repository.  
Most of these definitions are written in my own words based on the articles I used for research.

# Abstraction:  
 > Abstraction is used widely in programming. It refers to the act of hiding all of the details (or implementation) of something while providing someone with the necessary information to interact with the abstracted data.

# Attributes (or Properties)
 > Attributes are simply the member variables and methods defined within a class.  

# Class
 > A class is the basis of Object-Oriented Programming. Classes are used to group together data and the functions that work on said data. They can have three different access levels within them. The first one is "private". Classes are private by default, meaning you don't have to use the keyword "private:" in order to store class members (attributes) as private. The second access level is "protected". This access level is used mainly when working with inheritance. The third access level is "public". This access level can be accessed by any other outside object or function within the program.  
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
 > When inheriting

# Links/Citation
These are all of the articles I used in acquiring information to define the terminology above.
 - [Abstraction](https://www.geeksforgeeks.org/abstraction-in-c/?ref=gcse)  

 - [Attributes/Properties](https://www.w3schools.com/cpp/cpp_classes.asp#:~:text=Attributes%20and%20methods%20are%20basically,%22blueprint%22%20for%20creating%20objects.)  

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

 - []()