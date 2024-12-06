## Definition:

Overloading allows defining multiple methods or operators with the same name but different parameter lists or types.

## Benefits:

	•	Simplifies code by using a single name for related operations.
	•	Enhances flexibility in handling various inputs.
```.cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
};