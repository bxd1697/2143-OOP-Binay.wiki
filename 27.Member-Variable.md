## Definition:
Member variables are attributes defined within a class, including both static and non-static variables. They store the state of the object or class.

## Benefits:
	•	Provides a way to encapsulate data.
	•	Serves as the building block for object state.
```.cpp
class Rectangle {
    int length, width;

public:
    Rectangle(int l, int w) : length(l), width(w) {}
    int area() { return length * width; }
};
```