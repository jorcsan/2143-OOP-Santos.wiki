Polymorphism in C++ means, the same entity (function or object) behaves differently in different scenarios.
For example, a overloaded operator is an example of polymorphism.



```c++

friend ostream& operator<<(ostream& os, const MyVector& rhs) {
        Node* temp = rhs.head;  // temp pointer copies head

        os << "[";
        while (temp) {  // this loops until temp is NULL
                        // same as `while(temp != NULL)`

            os << temp->data;  // print data from Node
            if (temp->next) {
                os << "->";
            }
            temp = temp->next;  // move to next Node
        }
        os << "]" << endl;
        return os;
    }



```