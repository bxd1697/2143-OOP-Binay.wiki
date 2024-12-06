## Definition:
Constructors and destructors are special member functions in a class:
	•	**Constructor:** Automatically called when an object is created. It initializes the object.
	•	**Destructor:** Automatically called when an object goes out of scope or is explicitly deleted. It cleans up resources.

## Benefits:
	•	Automates object setup and cleanup.
	•	Prevents resource leaks by managing memory and other resources.
```.cpp
class Person {
public:
    Person() { cout << "Constructor: Object created\n"; }
    ~Person() { cout << "Destructor: Object destroyed\n"; }
};

int main() {
    Person p;
    return 0;
}
```