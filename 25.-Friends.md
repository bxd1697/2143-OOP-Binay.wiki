## Definition:
A friend function or friend class is allowed to access private and protected members of another class. It breaks encapsulation by providing controlled access for specific needs.

## Benefits:
	•	Allows fine-grained access control.
	•	Useful in operator overloading and special utility functions.
```.cpp
class Box {
private:
    int length, width, height;

public:
    Box(int l, int w, int h) : length(l), width(w), height(h) {}
    friend void printVolume(Box b);
};

void printVolume(Box b) {
    cout << "Volume: " << b.length * b.width * b.height;
}