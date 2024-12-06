## Definition:
Collections are containers that store and manage groups of objects (e.g., lists, maps, and sets). Iterators are objects that allow sequential access to elements in a collection.

## Benefits:
	•	Simplifies the management of object groups.
	•	Provides efficient mechanisms for traversing and modifying collections.
```.cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> nums = {1, 2, 3, 4};
    for (auto it = nums.begin(); it != nums.end(); ++it) {
        cout << *it << " "; // Output: 1 2 3 4
    }
    return 0;
}```