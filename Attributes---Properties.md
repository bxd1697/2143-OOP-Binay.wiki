## Definition:

Attributes or properties are data members of a class that define the state or characteristics of an object.

## Benefits:

	•	Encapsulates object-specific state.
	•	Provides controlled access to data through getter and setter methods.
```.cpp
class Person {
    string name;
    int age;
public:
    void setName(string n) { name = n; }
    string getName() { return name; }

    void setAge(int a) { age = (a > 0) ? a : 0; }
    int getAge() { return age; }
};