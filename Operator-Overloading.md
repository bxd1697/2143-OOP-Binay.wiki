## Definition:
Operator overloading allows developers to redefine the behavior of operators (+, -, *, etc.) for user-defined types. It enhances code readability by enabling intuitive operations on objects.

## Benefits:
	•	Improves usability for user-defined types.
	•	Simplifies code by making operations on objects look natural.
```.cpp
class Complex {
    int real, imag;
public:
    Complex(int r, int i) : real(r), imag(i) {}

    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }
};
```