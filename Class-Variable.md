A class variable defines a specific attribute or part of the class. It may also be referred to as a static member variable.


#### Example:

You can see the variables in this class such as size and fileName.

```C++

class MyVector {
private:
    Node*           head;  // base pointer of list
    Node*           tail;
    int             size;
    static ofstream fout;
    string          fileName;
    bool            sorted;






```