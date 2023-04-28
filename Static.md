



a static variable is a class level variable that is associated with a class and not an instance of a class.
There is only one copy of the variable that is shared by every instance of the class.



```c++

class MyClass {
public:
//count shared by every instance of the class
    static int count;

    MyClass() {
        count++;
    }
};

int MyClass::count = 0;

```