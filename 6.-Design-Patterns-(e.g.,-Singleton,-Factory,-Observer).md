## Definition:
Design patterns are reusable solutions to common software design problems. They are templates that guide developers in creating well-structured and maintainable code. Below are examples of popular design patterns:
	•	Singleton: Ensures a class has only one instance and provides a global access point to it.
	•	Factory: Creates objects without exposing instantiation logic.
	•	Observer: Defines a dependency where one object notifies dependent objects of state changes.

## Benefits:
	•	Encourages best practices in software development.
	•	Simplifies communication between developers through common terminology.
	•	Promotes code reuse and flexibility.
```.cpp 
class Singleton {
private:
    static Singleton* instance; // Static instance pointer
    Singleton() {}              // Private constructor

public:
    static Singleton* getInstance() {
        if (!instance)
            instance = new Singleton;
        return instance;
    }
};
Singleton* Singleton::instance = nullptr;
``` 
