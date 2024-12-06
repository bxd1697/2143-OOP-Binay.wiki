## Definition:
Generics (Java) and templates (C++) allow the creation of classes and functions that can operate on any data type. Templates in C++ enable writing flexible and reusable code.

## Benefits:
	•	Avoids code duplication by handling multiple data types.
	•	Improves flexibility and reusability.
```.cpp
template <typename T>
void swap(T& a, T& b) {
    T temp = a;
    a = b;
    b = temp;
}```