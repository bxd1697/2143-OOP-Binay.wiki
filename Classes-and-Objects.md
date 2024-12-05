Languages that support object-oriented programming typically use inheritance for code reuse and extensibility in the form of either classes or prototypes. Those that use classes support two main concepts:

****1) Classes:**** Define a structure for the data and available procedures for a given type or class of object. This means that the class definition contains elements representing data packaged with the procedures (known as class methods) that manipulate / access the data. Simply put we package data and methods together.

```.cpp
// Class definition
class Person{
   string first_name;
   string last_name;
   double height;     // in inches
   int weight;        // in pounds
public:
   Person();
   Person(string,string,double,int);
   string getFirstName();
   string getLastName();
   int getWeight();
   double getHeight();
};
```

A "Class" is the ****definition**** portion of an Abstract Data Type (ADT) informing a user how it should be used. It does not become an "object" until it is used (an instance is created).

****2) Objects:**** – instances of classes Objects sometimes correspond to things found in the real world. For example, a graphics program may have objects such as "circle", "square", "menu". An online shopping system might have objects such as "shopping cart", "customer", and "product". Sometimes objects represent more abstract entities, like an object that represents an open file, or an object that provides the service of translating measurements from U.S. customary to metric.
```.cpp
// Creating an instance of a class
Person P;   // Now it's an object
```


Object-oriented programming is more than just classes and objects. It is a whole programming paradigm based around objects (data structures) that contain data fields and methods which are logically related. Putting un-related data and / or methods together in a class does not fit the paradigm.



#Terms
