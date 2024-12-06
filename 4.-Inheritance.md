## Definition:
Inheritance is a mechanism in OOP where a class (child or derived class) inherits properties and behaviors from another class (parent or base class). It allows code reuse and supports hierarchical classification.

For example, a Car class can be a parent class, and specific types like Sedan or Truck can inherit and extend its functionality.

## Benefits:
	•	Promotes code reuse by sharing common logic.
	•	Supports the open/closed principle by enabling extensions without modifications.
	•	Encourages hierarchical class organization.
```.cpp
class Vehicle {
public:
    void start() { cout << "Vehicle started"; }
};

class Car : public Vehicle {
public:
    void honk() { cout << "Car honks: Beep Beep!"; }
};
```