## Definition:
Method overloading allows multiple functions with the same name but different parameter types or numbers to coexist in a class. This is a form of compile-time polymorphism.

For example, a print method might handle both int and string inputs differently based on the parameters passed.

## Benefits:
	•	Improves code readability.
	•	Provides flexibility by enabling multiple behaviors with a unified name.
```.cpp
class Printer {
public:
    void print(int number) { cout << "Number: " << number; }
    void print(string text) { cout << "Text: " << text; }
};
```