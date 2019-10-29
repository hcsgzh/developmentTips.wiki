## C++ Learning Notes

### Fundamental knowledge
Compiling a CPP file to an executable file, the entire process of invoking the preprocessor, compiler, and linker can be initiated with a single action. For example, on a Linux system, the following command causes the C++ program named he11o.cpp to be preprocessed, compiled, and linked. The executable code is stored in a file named hello. 
```
g++ -o hello hello.cpp
```

**Note**: keywords are always written in lowercase.

The three primary activities of a program are input, processing, and output. 

Computer programs typically perform a three-step process of gathering input, performing some process on the information gathered, then producing output. 

### Procedural programming and Object-oriented programming

In procedural programming, the programmer constructs procedures (or functions, as they are called in C++). The procedures are collections of programming statements that perform a specific task. The procedures each contain their own variables and commonly share variables with other procedures. 

Object-orienred programming (OOP), on the other hand, is centered on the object. An object is a programming element that contains data and the procedures that operate on the data. It is a self-contained unit. The objects contain, within themselves, both information and the ability to manipulate the information. Operations are carried out on the information in an object by sending the object a message. When an object receives a message instructing it to perform some operation, it carries out the instruction.

### Code explaination

The `#include <iostream>` statement is a preprocessor directive. The #include directive causes the contents of another file to be inserted into the program. 

```
cout << "Hello World!";
```
The cout (pronounced "see out ") object to display messages on the computer's screen.

The statement, `using namespace std;`, declares that the program will be accessing entities whose names are part of the namespace called std. The reason the program needs access to the std namespace is because every name created by the iostream file is part of that namespace. In order for a program to use the entities in iostream, it must have access to the std namespace. 

To end up a line in cout, `endl ` can be used. `endl ` can be pronounced "end-line" or "end-L". Every time cout encounters an endl stream manipulator, it advances the output position to the beginning of the next line for subsequent printing. The manipulator can be inserted anywhere in the stream of characters sent to cout, outside the double quotes.
```
cout << "I like " << endl << "dog";
```
Another way to cause cout to go to a new line is to insert an escape sequence in the string itself. The newline escape sequence is \n. 
