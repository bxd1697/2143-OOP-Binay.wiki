## Definition:

A Lambda Expression is an anonymous function defined directly within an expression. It can capture variables from its surrounding scope.

## Benefits:

	•	Simplifies code by embedding small functions.
	•	Enhances readability for short, single-use logic.
```.cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main() {
    vector<int> numbers = {1, 2, 3, 4};
    for_each(numbers.begin(), numbers.end(), [](int n) { cout << n << " "; });
    return 0;
}