Languages that support object-oriented programming typically use inheritance for code reuse and extensibility in the form of either classes or prototypes. Those that use classes support two main concepts:

****1) Classes:**** Define a structure for the data and available procedures for a given type or class of object. This means that the class definition contains elements representing data packaged with the procedures (known as class methods) that manipulate / access the data. Simply put we package data and methods together.

'''.cpp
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
'''
