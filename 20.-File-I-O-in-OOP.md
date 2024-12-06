## Definition:
File Input/Output (I/O) in OOP allows reading from and writing to files using streams. It abstracts the file handling mechanism using objects like ifstream, ofstream, and fstream.

## Benefits:
	•	Enables persistent storage of data.
	•	Provides a simple interface for file operations.
```.cpp
#include <fstream>
using namespace std;

ofstream file("example.txt");
file << "Hello, File I/O!"; // Write to file
file.close();

ifstream inputFile("example.txt");
string content;
inputFile >> content; // Read from file
```