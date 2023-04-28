public, private, and protected are access specifiers. 

* public - members are accessible from outside the class. 
* private - members cannot be accessed (or viewed) from outside the class. 
* protected - members cannot be accessed from outside the class, however, they can be accessed in inherited classes.

public example:

```c++

ublic:
   
    /**
     * @brief Default constructor 
     * 
     */
    MyVector() {
        init();
    }

    /**
     * @brief Overloaded Constructor 
     * 
     * @param int   *A - pointer to array 
     * @param int   aSize - size of array
     */
    MyVector(int A[], int aSize) {
        init();

        for (int i = 0; i < aSize; i++) {
            pushRear(A[i]);
        }
    }

    /**
     * @brief Overloaded Constructor 
     * 
     * @param string FileName - file to open and read
     * 
     * Assumes infile will contain numbers only delimited by spaces or 
     * new lines.
     */
    MyVector(string FileName) {
        init();
        
        ifstream fin;
        int      x = 0;

        fin.open(FileName);
        while (!fin.eof()) {
            fin >> x;
            pushRear(x);
        }
    }


int main() {
    
int a1[] = { 1, 2, 3, 4, 5 };
int a2[] = { 10, 20, 30 };

MyVector v1(a1,5);
MyVector v2(a2,3);

}

```



private example:

```c++


class MyVector {

//can only be accessed inside the class
private:
    Node*           head;  // base pointer of list
    Node*           tail;
    int             size;
    static ofstream fout;      //this is a class variable
    string          fileName;
    bool            sorted;
]

```


protected example:

```c++

class Character {
public:
    virtual void attack(Character* target) = 0;

    virtual int hit_points() const {
        return hit_points_;
    }
//can be accessed by a sub class of character
protected:
    int hit_points_;
};

```