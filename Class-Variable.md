## Definition:

A class variable is a static variable shared among all instances of a class. It is declared with the static keyword and initialized only once.

## Benefits:

	•	Reduces memory usage by sharing common data among objects.
	•	Useful for tracking shared states across instances.
```.cpp
class Counter {
public:
    static int count; // Static variable declaration
    Counter() { count++; } // Increment count on object creation
};

int Counter::count = 0; // Static variable definition