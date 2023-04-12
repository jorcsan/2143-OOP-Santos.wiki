Encapsulation is a way to restrict the direct access to some components of an object, so users cannot access state values for all of the variables of a particular object. Encapsulation can be used to hide both data members and data functions or methods associated with an instantiated class or object.



![image](https://user-images.githubusercontent.com/123038198/231515798-e9386f4d-a4d5-4a83-a445-0537b01be87d.png)


Example:

```c++

class Point{
private:
  int x;
  int y;
public:
  Point();
  Point(int,int);
  Move(int,int);
  Jump(int,int);
};

```
