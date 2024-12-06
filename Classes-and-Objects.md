## Definition:

A class is a blueprint for creating objects that encapsulate data (attributes) and behaviors (methods). An object is an instance of a class.

## Benefits:

	•	Encourages modular design by encapsulating data and behaviors.
	•	Supports code reuse through instantiation and inheritance.
```.cpp
class Car {
    string brand;
public:
    Car(string b) : brand(b) {}
    void display() { cout << "Brand: " << brand; }
};

Car myCar("Toyota");
myCar.display(); // Outputs: Brand: Toyota