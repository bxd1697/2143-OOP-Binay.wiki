## Definition:
An instance variable is a non-static variable associated with a specific instance of a class. Each object has its own copy of instance variables.

## Benefits:
	•	Encapsulates state specific to each object.
	•	Supports object-oriented design by storing unique data for objects.
```.cpp
class Car {
    string color;
    int speed;

public:
    Car(string c, int s) : color(c), speed(s) {}
    void display() { cout << "Color: " << color << ", Speed: " << speed; }
};
```