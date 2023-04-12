When we put the friend keyword in front of a class or function inside the class. This gives it access to the classes private members.
Has the same authority as a public function.




Example: 
   In the code below kid is made a friend and can now get access to alcohol.

```c++

#include <iostream>

using namespace std;
class kid;

class Dad{
  private:
        string alcohol;
        friend class kid;
  protected:
  public:
    Dad(){
      alcohol = "beer";
    }

};

class kid{
  private:  
    string kidalc;


  protected:
  public:
    kid(Dad &d){
      kidalc = d.alcohol;
    }

    void print(){
      cout << kidalc;
    }
};

int main() {
  Dad d;
  kid k(d);
  k.print();
}

```