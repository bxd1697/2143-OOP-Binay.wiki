## Definition:
Static methods and variables are associated with a class rather than any particular instance of that class. They belong to the class itself and can be accessed without creating an object.
	•	**Static Variable**: Shared among all instances of a class.
        •.      **Static Method**: Does not depend on instance variables and can only access static members.

## Benefits:
	•	Reduces memory usage by sharing common data.
	•	Provides utility methods that don’t require object instantiation.


```.cpp
class Counter {
public:
    static int count; // Declaration of static variable

    Counter() { count++; } // Increment count on object creation
};

int Counter::count = 0; // Definition of static variable
```